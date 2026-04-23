# Тестове завдання: Senior SRE / Infrastructure SRE
## Частина 1. System Design / Production Architecture

> **Автор відповіді:** Senior SRE Engineer  
> **Дата:** 23 квітня 2026  
> **Контекст:** bare-metal ігровий хостинг, власна інфраструктура

---

## 1. Архітектура та сегментація

### Принцип розподілу ролей

Основна ідея — **functional isolation**: кожна группа сервісів живе на окремому шарі та не має прямого доступу до інших шарів без явного маршруту. Це зменшує blast radius при інциденті та спрощує troubleshooting.

#### Мінімальна рольова модель bare-metal серверів

| Роль | Кількість | Що розгортається |
|---|---|---|
| **Edge / BGP роутери** | 2 (HA pair) | MikroTik або Linux + BIRD2/FRR, BGP uplink, DDoS scrubbing |
| **Proxmox cluster nodes** | 3–5 | Proxmox VE у кластері, VM для ігрових нод, VirtFusion VPS |
| **Game nodes (bare-metal або Proxmox VM)** | N | Pterodactyl Wings, ігрові сервери клієнтів |
| **Management / Control Plane** | 1–2 | Pterodactyl Panel, VirtFusion, WHMCS, WordPress, MySQL master |
| **Monitoring / Observability** | 1–2 | Zabbix, Prometheus, VictoriaMetrics, Graylog, Elasticsearch |
| **Backup / Storage** | 1 | Restic/BorgBackup target, NFS/S3-compatible (MinIO) |

> **Правило:** ніколи не мікшувати customer workload та management plane на одній фізичній машині. Компрометація або перевантаження ігрової ноди не повинні торкатися білінгу або панелі керування.

---

### Що контейнеризувати, а що ні

#### Контейнеризувати (Docker):
- **WordPress** — stateless web tier, легко масштабується, БД окремо
- **WHMCS** — PHP-застосунок, ізольований контейнер + volume для `/storage`
- **Graylog** — офіційний Docker Compose stack (Graylog + MongoDB + Elasticsearch)
- **Prometheus + Alertmanager + Grafana** — стандартний compose stack
- **VictoriaMetrics** — single-binary або cluster mode у Docker
- **Pterodactyl Panel** — PHP/Laravel, добре контейнеризується
- **Допоміжні сервіси:** Redis, queue workers, cron-jobs

#### НЕ контейнеризувати:
- **MySQL (production)** — bare-metal або VM для максимальної I/O продуктивності та надійного управління даними; контейнерний MySQL у production для критичних даних = ризик втрати даних при неправильному volume management
- **Zabbix Server + DB** — через складність persistent state та performance вимоги агентів
- **Pterodactyl Wings (daemon)** — він має прямий доступ до Docker socket на game node, запускати його в контейнері контрпродуктивно
- **Proxmox** — гіпервізор, не контейнеризується за визначенням
- **VirtFusion** — VPS-оркестратор із глибокою інтеграцією в ОС

---

### Сегментація за VLAN / мережевими зонами

```
┌─────────────────────────────────────────────────────────────────┐
│                        INTERNET / UPSTREAMS                     │
└──────────────────────────┬──────────────────────────────────────┘
                           │ BGP
              ┌────────────▼────────────┐
              │   EDGE LAYER (MikroTik) │  VLAN 10 (transit)
              │   BGP + ACL + Rate Limit│
              └──┬──────────┬───────────┘
                 │          │
    ┌────────────▼──┐  ┌────▼──────────────┐
    │  CUSTOMER DMZ │  │   PUBLIC WEB DMZ  │
    │  VLAN 100     │  │   VLAN 20         │
    │  Game servers │  │   WordPress/WHMCS │
    │  Pterodactyl  │  │   Nginx reverse   │
    │  Wings        │  │   proxy           │
    └───────────────┘  └───────────────────┘
                 │                │
    ┌────────────▼────────────────▼──────────┐
    │         INTERNAL SERVICES              │
    │         VLAN 30                        │
    │  MySQL, Redis, internal APIs           │
    │  Pterodactyl Panel, VirtFusion         │
    │  WHMCS backend                         │
    └────────────────────┬───────────────────┘
                         │
    ┌────────────────────▼───────────────────┐
    │         MANAGEMENT PLANE               │
    │         VLAN 40 (management-only)      │
    │  Proxmox web UI, IPMI/iDRAC/iLO        │
    │  SSH jump host, VPN endpoint           │
    └────────────────────┬───────────────────┘
                         │
    ┌────────────────────▼───────────────────┐
    │         OBSERVABILITY PLANE            │
    │         VLAN 50                        │
    │  Zabbix, Prometheus, VictoriaMetrics   │
    │  Graylog, Elasticsearch                │
    └────────────────────────────────────────┘
```

**Принципи трафіку:**
- **Customer → Internet:** дозволено через edge, rate-limited
- **Customer → Internal Services:** заборонено (через firewall rules на MikroTik)
- **Internal → Management:** тільки з авторизованих IP (bastion/VPN)
- **Observability → всі зони:** read-only scrape/pull, агенти — push через encrypted channel
- **Admin трафік (SSH, web UIs):** виключно через VPN або bastion host у VLAN 40

---

## 2. Надійність і відмовостійкість

### Single Points of Failure (SPOF) та мітигація

#### MySQL — критичний SPOF
**Ризик:** падіння MySQL = недоступний WHMCS (білінг), WordPress, Pterodactyl  
**Рішення:**
- **MySQL master-replica** (1 master + 1+ replica) з напівсинхронною реплікацією (`rpl_semi_sync_master_enabled=ON`)
- **Автоматичний failover:** Orchestrator (GitHub) або ProxySQL + Keepalived virtual IP
- **ProxySQL** як connection pooler та router: читання → replica, запис → master
- **Backup:** щоденний `mysqldump` + `xtrabackup` (hot backup без блокування) до окремого сервера
- **Point-in-time recovery:** binlog replication зберігати мінімум 7 днів

```
App → ProxySQL (VIP) → [MySQL Master] ←→ [MySQL Replica]
                                ↓ binlog
                         [Backup storage]
```

#### WHMCS — білінговий SPOF
**Ризик:** недоступний WHMCS = клієнти не можуть платити, замовляти послуги  
**Рішення:**
- WHMCS у Docker за Nginx reverse proxy
- Shared filesystem для `/storage` та `/downloads` через NFS або bind mount з репліцированого volume
- **Два екземпляри WHMCS** за load balancer (WHMCS підтримує multi-instance за умови shared session storage через Redis)
- Session storage → Redis (окремий, теж з replica)
- Усі cron tasks → один primary node (через Redis lock або `cron_lock` механізм WHMCS)

#### Pterodactyl Panel — управління ігровими серверами
**Ризик:** падіння panel = адміни не можуть керувати серверами, але **Wings продовжують працювати автономно**  
**Рішення:**
- Pterodactyl Wings **не залежить** від Panel у runtime — ігрові сервери продовжують роботу
- Panel у Docker + MySQL backend (вже covered вище)
- Резервна копія конфігурації Panel (`/var/www/pterodactyl`) у backup storage
- **SLA-ризик:** якщо Panel недоступна > 15 хвилин → відкривати інцидент P2

#### Proxmox Cluster
**Ризик:** split-brain або втрата кворуму = VM freeze або недоступні для управління  
**Рішення:**
- Мінімум **3 ноди** у кластері (Corosync quorum = 2/3)
- Якщо фізично тільки 2 ноди — додати **QDevice** (окремий легкий сервер для tiebreaking)
- Proxmox HA Manager: визначити критичні VM як HA-ресурси (`ha-manager add vm:ID`)
- Shared storage для VM (Ceph на самих нодах або зовнішній NFS/iSCSI) для live migration
- IPMI/iDRAC доступ до кожної ноди для out-of-band recovery

#### Zabbix
**Ризик:** втрата моніторингу при падінні Zabbix Server  
**Рішення:**
- Zabbix Server у HA-режимі (Zabbix 6.0+ підтримує native HA: активний + пасивний вузол)
- Або: два Zabbix Proxy (distributed monitoring), де кожен proxy незалежно збирає метрики та буферизує до 72 годин
- Zabbix DB (MySQL/PostgreSQL) — теж під реплікацією

#### Prometheus / VictoriaMetrics
**Ризик:** втрата метрик = сліпота під час інциденту  
**Рішення:**
- **VictoriaMetrics cluster mode** (vminsert + vmselect + vmstorage) або VictoriaMetrics Single із remote_write replication
- Prometheus у **federation mode** або як short-term collector → remote_write → VictoriaMetrics (long-term storage)
- Alertmanager у HA: 2+ екземпляри з `--cluster.peer` (gossip deduplication)
- Метрики зберігати мінімум **90 днів** у VictoriaMetrics

#### Graylog / Elasticsearch
**Ризик:** втрата логів = неможливість postmortem аналізу  
**Рішення:**
- Elasticsearch cluster: **мінімум 3 ноди** (1 dedicated master + 2 data/ingest) або 3 ноди з mixed roles
- Graylog: 2+ ноди за Nginx, shared MongoDB replica set (3 ноди) для конфігурації
- **Index replication:** `number_of_replicas: 1` для всіх індексів
- Log pipeline: агент → **Filebeat/Logstash buffer** → Graylog (буферизація при недоступності Graylog)

---

### Backup / Restore стратегія

#### Що бекапити та як:

| Об'єкт | Інструмент | Частота | Retention | Зберігання |
|---|---|---|---|---|
| MySQL | xtrabackup (full) + binlog | Full: щодня, incremental: щогодини | 30 днів | Окремий backup server + S3/MinIO |
| Конфіги Pterodactyl | rsync / tar | Щодня | 14 днів | Backup server |
| Proxmox VM snapshots | vzdump | Щодня (off-peak) | 7 днів | Proxmox backup storage / PBS |
| WHMCS files + DB | tar + mysqldump | Щодня | 30 днів | Backup server |
| WordPress files + DB | tar + mysqldump | Щодня | 30 днів | Backup server |
| Elasticsearch indices | Snapshot API → MinIO | Щодня | 60 днів | MinIO S3-compatible |
| Системні конфіги (/etc) | etckeeper + git | При кожній зміні | Git history | Internal Git (Gitea) |
| Prometheus/VM data | VM snapshot або vmbackup | Щотижня | 14 днів | Backup server |

#### Proxmox Backup Server (PBS)
- Розгорнути PBS на окремій машині (або окремій VM/CT на backup-сервері)
- PBS підтримує дедуплікацію, шифрування та incrementalbackup VM/CT
- Мета: RTO < 30 хв для відновлення VM, RPO < 1 година для даних

#### Перевірка відновлення (restore testing):
- **Щотижня:** автоматичний тест відновлення MySQL backup у staging середовище (`mysql-restore-test` скрипт)
- **Щомісяця:** повне відновлення однієї Proxmox VM з backup до тестової ноди
- **Щокварталу:** drill — симуляція повного падіння management сервера, відновлення за runbook
- Усі тести документуються (час відновлення, статус, виявлені проблеми) у внутрішній вікі
- **Правило:** backup, який не тестувався — не є backup

---

### Fast recovery після падіння ноди

#### Proxmox HA failover:
1. Corosync виявляє недоступність ноди (timeout ~30 сек)
2. HA Manager ініціює fence операцію (IPMI/iDRAC power reset або STONITH)
3. VM мігрують на доступні ноди (якщо shared storage — live migration без cold boot)
4. Час recovery: **2–5 хвилин** (залежить від fence timeout та міграції)

#### Game node failover (Wings):
- Wings не підтримують нативний failover — клієнт прив'язаний до конкретної ноди
- Рішення: при падінні ноди → **автоматичне перепризначення** через Pterodactyl API скрипт, що:
  1. Виявляє недоступну ноду (Zabbix alert → webhook)
  2. Переміщує сервери на резервну ноду (`/api/application/servers/{id}/transfer`)
  3. Нотифікує клієнтів через WHMCS (email template)
- RPO для ігрових серверів: втрата стану з моменту останнього snapshot (типово — accept)

#### Maintenance без простоїв:
- **Proxmox ноди:** `qm migrate` (live migration VM) перед `apt upgrade` + `reboot`
- **Game nodes:** дрейнування через Wings API (відключення від allocation), ребут, повернення в allocation
- **MySQL:** rolling restart через ProxySQL (`OFFLINE_SOFT` на ноді → replica promotion → ребут master)
- **Nginx/Web tier:** rolling redeploy через Docker (`docker compose up --no-deps --build web`)
- **Правило:** maintenance window = за графіком + повідомлення клієнтів за 24 год в WHMCS announcements

---

## 3. Мережа

### BGP архітектура

**Цілі використання BGP:**
1. **Multi-homing** — підключення до двох і більше upstream провайдерів (AS diversity) для відмовостійкості
2. **IP Anycast** — анонсування одного префіксу з кількох точок присутності (якщо є)
3. **Traffic engineering** — керування вхідним/вихідним трафіком через BGP communities та AS-path prepending
4. **DDoS mitigation** — blackhole routing (BGP RTBH: Remote Triggered Black Hole)

**Типова схема BGP:**
```
[Upstream ISP-1 AS64501] ─── eBGP ─── [Edge-1 MikroTik]
[Upstream ISP-2 AS64502] ─── eBGP ─── [Edge-2 MikroTik]
                                  iBGP між Edge-1 та Edge-2
```

**ECMP (Equal-Cost Multi-Path):** вихідний трафік розподілений між двома uplink'ами  
**Failover:** при падінні одного uplink → BGP session down → трафік автоматично через другий  
**RTBH:** при DDoS на конкретний IP → анонсувати `/32` з community `blackhole` до upstreams → трафік дропається на стороні ISP

---

### Роль MikroTik

MikroTik виступає як **Edge Router + Firewall + BGP Speaker:**

- **BGP peering** з upstreams (RouterOS BGP або BIRD на окремій Linux машині за MikroTik)
- **Firewall chains:** input (захист самого роутера), forward (транзитний трафік)
- **Address Lists:** динамічні списки заблокованих IP (DDoS sources, abusers)
- **RAW rules** (pre-connection-tracking): drop malformed packets, TCP flags attack mitigation — на рівні RAW для максимальної продуктивності без state tracking overhead
- **Rate limiting:** `/queue tree` або `/queue simple` з burst-aware shaping для customer трафіку
- **VLAN trunk:** до core switch — тегований трафік по VLAN ID до кожного сервера
- **OSPF/static:** внутрішня маршрутизація між VLAN

> **Важливо:** MikroTik має бути у HA парі. RouterOS не підтримує нативний VRRP failover без VRRP/BFD конфігурації — використовувати VRRP для gateway IP кожного VLAN.

---

### Сегментація мережі (деталі)

| VLAN | Підмережа | Призначення | Firewall політика |
|---|---|---|---|
| VLAN 10 | 10.0.10.0/30 | BGP transit до upstream | Тільки BGP (TCP 179) + ICMP |
| VLAN 20 | 10.0.20.0/24 | Public web DMZ (WordPress, WHMCS frontend, Nginx) | Дозволено: 80, 443 з Internet; до VLAN 30 тільки DB порти |
| VLAN 100 | 10.0.100.0/22 | Customer game servers | Дозволено: game ports до Internet; заборонено: доступ до VLAN 20/30/40/50 |
| VLAN 30 | 10.0.30.0/24 | Internal services (MySQL, Redis, Pterodactyl Panel, VirtFusion) | Доступ тільки з VLAN 20 та VLAN 40 |
| VLAN 40 | 10.0.40.0/28 | Management (Proxmox UI, IPMI, SSH bastion, VPN) | Доступ виключно через VPN або bastion |
| VLAN 50 | 10.0.50.0/24 | Observability (Zabbix, Prometheus, Graylog) | Pull доступ до всіх VLAN; push тільки на визначені порти |

**Firewall default policy:**
- Default deny між VLAN (whitelist approach)
- Дозволяти тільки задокументовані потоки
- Логувати дропнуті пакети між VLAN (Graylog)

---

### Захист management доступу

- **VPN:** WireGuard або OpenVPN на окремій VM у VLAN 40. Тільки VPN-клієнти мають доступ до VLAN 40
- **Bastion Host:** окремий Linux сервер у VLAN 40 з мінімальним footprint (тільки SSH). Усі адміни спочатку SSH до bastion, потім — до цільових серверів
- **SSH hardening на bastion:**
  - `PasswordAuthentication no`
  - `PermitRootLogin no`
  - `AllowUsers` whitelist
  - Fail2Ban або `sshguard`
  - Port knocking або нестандартний порт як додатковий шар
- **2FA:** TOTP (Google Authenticator / `libpam-google-authenticator`) для SSH до bastion
- **IPMI/iDRAC/iLO:** доступні **тільки** з VLAN 40, ні в якому разі не з Internet

---

### DDoS / Rate limiting / Filtering

#### Шари захисту (defense-in-depth):

**Шар 1 — Upstream ISP:**
- Активувати BGP Blackhole Community (RTBH) для цільового IP при об'ємних атаках (> 1 Gbps)
- Деякі ISP надають scrubbing center — перенаправлення трафіку через cleaning service

**Шар 2 — MikroTik Edge:**
```
# RAW rules (до connection tracking):
/ip firewall raw add chain=prerouting protocol=tcp tcp-flags=syn,rst action=drop
/ip firewall raw add chain=prerouting protocol=tcp tcp-flags=!fin,!syn,!rst,!psh,!ack,!urg action=drop
# SYN flood: limit new connections
/ip firewall filter add chain=input protocol=tcp tcp-flags=syn \
  connection-state=new limit=1000,5000:packet action=accept
/ip firewall filter add chain=input protocol=tcp tcp-flags=syn \
  connection-state=new action=drop
```
- Connection rate limiting per source IP
- Address list auto-ban: якщо IP перевищує threshold → `add-src-to-address-list` → drop

**Шар 3 — Application рівень:**
- Nginx: `limit_req_zone` та `limit_conn_zone` для HTTP flood
- WHMCS: captcha, rate limiting на login endpoints
- Ігрові сервери: game-specific anti-DDoS фільтри (наприклад, для Minecraft — custom proxy типу Velocity/BungeeCord з анти-флод логікою)

**Шар 4 — Моніторинг та автореакція:**
- Zabbix/Prometheus alert на різкий ріст трафіку на інтерфейсі (> 2σ від baseline за 5 хвилин)
- Alert → автоматичний webhook → скрипт додає IP у MikroTik address list

---

### Мінімізація blast radius у мережі

- **Ізоляція VLAN:** атака на game node не поширюється на management або billing
- **Rate limiting per customer:** кожен ігровий сервер в окремій черзі (`/queue simple`) — один клієнт не може вичерпати весь bandwidth
- **Prefix filtering:** BGP prefix-lists для запобігання витоку маршрутів
- **Private AS:** внутрішній BGP використовує private ASN (64512-65534)
- **Firewall stateful tracking:** дозволяти тільки established/related для inbound

---

### Troubleshooting мережі (покроковий підхід)

#### Сценарій: клієнт повідомляє про недоступність ігрового сервера

```
1. ПЕРЕВІРКА ЗОВНІШНЬОГО РІВНЯ
   └─ ping/traceroute до IP сервера
   └─ MTR (mtr --report) — виявлення де packet loss
   └─ BGP: перевірити чи анонсується префікс (looking glass ISP)

2. ПЕРЕВІРКА EDGE
   └─ MikroTik: /ip firewall connection print where dst-address=<IP>
   └─ MikroTik: /interface monitor-traffic
   └─ Перевірити address lists (чи не заблоковано IP клієнта?)
   └─ Перевірити queue stats (чи не throttled?)

3. ПЕРЕВІРКА HOST
   └─ SSH до хоста (через bastion/VPN)
   └─ netstat/ss -tlnp — чи слухає сервіс?
   └─ systemctl status / docker ps
   └─ dmesg / journalctl -xe — kernel/system errors
   └─ iptables -L -n -v — локальний firewall

4. ПЕРЕВІРКА APPLICATION
   └─ Логи застосунку в Graylog (фільтр: host + service + timerange)
   └─ Prometheus/VM: CPU/memory/disk spike в момент інциденту?
   └─ Pterodactyl Wings logs: /var/log/pterodactyl/wings.log

5. КОРЕЛЯЦІЯ
   └─ Чи є інші сервери на тій же фізичній ноді з проблемою?
   └─ Чи збігається час з деплоєм або зміною конфігурації?
   └─ Перевірити Zabbix events за останні 2 години
```

---

## 4. Observability

### Zabbix — що моніторити

Zabbix оптимально підходить для **infrastructure-level моніторингу** з активними агентами:

**Системні метрики (Linux):**
- CPU: `system.cpu.util[,user]`, `system.cpu.util[,iowait]`, `system.cpu.load[percpu,avg5]`
- Memory: `vm.memory.size[available]`, `vm.memory.size[pused]`
- Disk I/O: `vfs.dev.read/write[,ops]`, `vfs.dev.util`
- Disk space: `vfs.fs.size[/,pused]` для всіх монтованих FS
- Network: `net.if.in/out[eth0,bytes]`, `net.if.errors`
- Swap: `system.swap.size[,used]` — ненульовий swap = alarm
- Processes: `proc.num[nginx]`, `proc.num[mysqld]` — service alive check
- Zombie processes: `proc.num[,,zombie]`
- Open files: `kernel.maxfiles` vs current

**Proxmox:**
- Через Zabbix template або custom script: CPU/RAM/disk кожної VM
- Cluster status: `pvecm status` → парсинг quorum
- Storage доступність: `pvesm status`
- VM ha-status (HA manager state)

**MySQL:**
- Connections: `Threads_connected`, `Max_used_connections`
- Replication lag: `Seconds_Behind_Master` → alert якщо > 30 сек
- Slow queries: `Slow_queries` counter delta
- InnoDB: `Innodb_buffer_pool_reads`, `Innodb_row_lock_waits`
- Table locks: `Table_locks_waited`
- `Com_select/insert/update/delete` — traffic baseline

**Pterodactyl Wings:**
- Process alive: `proc.num[wings]`
- Docker daemon: `proc.num[dockerd]`
- Wings API HTTP healthcheck: `web.page.get[http://localhost:8080/api/system]`

**VPS (VirtFusion):**
- Доступність API: HTTP check
- Загальний стан нод через API (custom script → Zabbix external check)

**WHMCS:**
- HTTP healthcheck: `web.page.get[https://billing.example.com/index.php]`
- PHP-FPM: active processes, queue
- Cron execution: custom item — timestamp останнього успішного cron run

**Агенти:**
- Zabbix Agent 2 (Go-based, краща продуктивність та більше built-in plugins)
- Пасивні + активні перевірки (активні — агент сам відправляє → менше навантаження на Server)

---

### Prometheus — що збирати

Prometheus оптимальний для **high-cardinality time-series** та **pull-based scraping:**

**Exporters та їх endpoints:**

| Exporter | Port | Що збирає |
|---|---|---|
| `node_exporter` | 9100 | Детальні Linux метрики (FS, net, CPU, memory, systemd units) |
| `mysqld_exporter` | 9104 | MySQL/MariaDB: queries/sec, replication, InnoDB |
| `cadvisor` | 8080 | Docker container metrics (CPU/mem/net/IO per container) |
| `blackbox_exporter` | 9115 | HTTP/HTTPS/TCP probe (external/internal healthchecks) |
| `nginx_exporter` | 9113 | Nginx connections, requests/sec |
| `redis_exporter` | 9121 | Redis: memory, hit rate, commands/sec |
| `elasticsearch_exporter` | 9114 | ES cluster health, indices, JVM heap |
| `zabbix_exporter` | - | Якщо потрібно cross-use (рідко) |
| Custom game exporter | 9xxx | Парсинг `/status` або RCON endpoints ігрових серверів |

**Prometheus scrape config (фрагмент):**
```yaml
scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['10.0.30.1:9100', '10.0.100.1:9100']
    scrape_interval: 15s
    
  - job_name: 'blackbox-http'
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - https://billing.example.com
          - https://panel.example.com
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - target_label: __address__
        replacement: blackbox-exporter:9115
```

---

### VictoriaMetrics — як використовувати

**Роль:** довготривале зберігання метрик (long-term storage) + замінник Prometheus для high-load середовищ

**Архітектура:**
- `vminsert` приймає remote_write від Prometheus та інших джерел
- `vmstorage` зберігає дані (data nodes, можна масштабувати горизонтально)
- `vmselect` відповідає на MetricsQL/PromQL запити (з Grafana)
- `vmalert` — alerting engine, що читає з vmselect та відправляє до Alertmanager

**Конфігурація Prometheus remote_write:**
```yaml
remote_write:
  - url: http://vminsert:8480/insert/0/prometheus/
    queue_config:
      capacity: 10000
      max_samples_per_send: 5000
```

**Переваги VictoriaMetrics в даному контексті:**
- Compression ratio ~7x краще ніж Prometheus TSDB → менше диску
- Підтримує MetricsQL — розширена мова запитів (функції `rate()` без проблем при gaps)
- `vmbackup`/`vmrestore` для hot backup сховища
- Retention на рівні storage node: зберігати 1 рік метрик для capacity planning

---

### Graylog / Elasticsearch — які логи відправляти

**Категорії логів та джерела:**

| Тип логу | Джерело | Важливість |
|---|---|---|
| SSH auth logs | `/var/log/auth.log` всіх серверів | Критична (security) |
| Nginx access/error | Nginx containers | Висока |
| WHMCS application logs | `/var/www/whmcs/storage/logs/` | Висока |
| PHP-FPM errors | Docker logs | Висока |
| MySQL slow query log | MySQL server | Висока |
| MySQL error log | MySQL server | Критична |
| Pterodactyl Wings logs | `journalctl -u wings` | Висока |
| Docker daemon events | `journald` | Середня |
| Proxmox task logs | `/var/log/pve/tasks/` | Середня |
| Kernel messages (OOM, panic) | `dmesg` + `kern.log` | Критична |
| MikroTik syslog | MikroTik remote syslog | Висока |
| Game server stdout/stderr | via Wings → Filebeat | Середня |
| VirtFusion logs | Application logs | Середня |
| Graylog GELF | Прямий GELF від Docker containers | Висока |

**Log pipeline:**
```
[Servers] → Filebeat → [Logstash buffer/parse] → [Graylog GELF input]
[Docker containers] → Docker GELF log driver → [Graylog GELF input]
[MikroTik] → Syslog UDP → [Graylog Syslog input]
                                    ↓
                             [Graylog processing]
                             (pipelines + extractors)
                                    ↓
                          [Elasticsearch index]
```

---

### Обов'язкові алерти та зниження alert noise

#### Принципи корисних алертів:
1. **Кожен alert = actionable** — якщо отримав alert → є конкретна дія
2. **Alert на симптом, не на причину** — "WHMCS недоступний" > "nginx CPU 80%"
3. **Severity рівні:** P1 (критичний, pageable), P2 (деградація, розслідувати), P3 (попередження, review наступного дня)
4. **Dead Man's Switch:** alert якщо scrape/heartbeat від агента відсутній > 5 хвилин

#### Корисні алерти (not noisy):

```yaml
# P1 - негайна реакція
- alert: ServiceDown
  expr: up{job=~"blackbox.*"} == 0
  for: 2m  # НЕ 0 секунд — дати час на transient

- alert: MySQLReplicationLag
  expr: mysql_slave_status_seconds_behind_master > 60
  for: 5m

- alert: DiskSpaceCritical
  expr: (node_filesystem_avail_bytes / node_filesystem_size_bytes) < 0.05
  for: 5m

- alert: OOMKillDetected
  expr: increase(node_vmstat_oom_kill[5m]) > 0

- alert: ProxmoxNodeDown
  expr: up{job="proxmox"} == 0
  for: 3m

# P2 - розслідувати протягом 30 хв
- alert: HighCPULoad
  expr: node_load1 / count by(instance)(node_cpu_seconds_total{mode="idle"}) > 0.8
  for: 15m  # довгий for: щоб не спрацьовувати на burst

- alert: MySQLSlowQueriesSpike
  expr: rate(mysql_global_status_slow_queries[5m]) > 1

- alert: ElasticsearchClusterNotGreen
  expr: elasticsearch_cluster_health_status{color="green"} == 0
  for: 10m
```

**Зниження noise:**
- `for: Xm` — не надсилати alert якщо умова < X хвилин (фільтрація transient spikes)
- **Inhibit rules** в Alertmanager: якщо `NodeDown` активний → пригнічити всі інші алерти з цього хоста
- **Routing** в Alertmanager: P1 → PagerDuty/дзвінок, P2 → Slack, P3 → email daily digest
- **Maintenance windows** у Zabbix та Alertmanager перед деплоями
- **Alert deduplication**: Alertmanager групує по `alertname + instance`

---

### Runbooks для on-call

Кожен алерт P1/P2 має відповідний runbook у внутрішній вікі (Confluence/Outline/Notion). Структура runbook:

```markdown
## Alert: MySQLReplicationLag

### Опис
MySQL replica відстає від master > 60 секунд.

### Impact
Читання з replica повертають застарілі дані.
Якщо lag > 300 сек → P1 (ризик failover).

### Кроки діагностики
1. SSH → mysql-replica (через bastion)
2. mysql> SHOW SLAVE STATUS\G
   - Перевірити: Slave_IO_Running, Slave_SQL_Running
   - Якщо Slave_SQL_Running = No → помилка в binlog
3. Перевірити disk I/O на replica: iostat -x 1 5
4. Перевірити network між master та replica: mtr master-ip

### Кроки усунення
- Якщо тимчасовий lag (I/O spike): зачекати 10 хв, контролювати
- Якщо SQL thread зупинений: STOP SLAVE; SET GLOBAL SQL_SLAVE_SKIP_COUNTER=1; START SLAVE;
- Якщо критичний: переключити ProxySQL → master-only reads

### Ескалація
Якщо не вирішено за 30 хв → залучити Senior DBA / Lead SRE
```

---

## 5. Security Baseline

### Доступи інженерів

**Принцип мінімальних привілеїв (PoLP):**

| Роль | Доступи |
|---|---|
| L2 Support | Read-only Pterodactyl Panel, Zabbix перегляд, Graylog читання (без SSH) |
| Middle SRE | SSH до game nodes та monitoring servers (через bastion), обмежений sudo |
| Senior SRE | SSH до всіх серверів (через bastion + VPN), sudo на management servers |
| Team Lead / Admin | Повний доступ включно з IPMI, Proxmox root, MySQL root |

**SSH Key management:**
- Тільки ED25519 або RSA 4096 ключі (DSA/RSA 1024 заборонені)
- Кожен інженер має власний SSH ключ (не shared)
- Ключі зберігаються в централізованому SSH CA або `authorized_keys` управляється Ansible
- При звільненні інженера: негайне видалення ключів + ротація shared secrets

---

### Bastion / VPN / ACL

**WireGuard VPN:**
```ini
[Interface]
Address = 10.10.0.1/24
PrivateKey = <server_private>
ListenPort = 51820

[Peer] # Engineer-1
PublicKey = <eng1_public>
AllowedIPs = 10.10.0.2/32
```
- VPN endpoint в VLAN 40
- Split tunneling: тільки management суб'єктніт через VPN (не весь трафік)
- 2FA на VPN: WireGuard + TOTP через окремий auth step або через Authelia

**Bastion hardening:**
```bash
# /etc/ssh/sshd_config
PasswordAuthentication no
PermitRootLogin no
MaxAuthTries 3
AllowUsers sre-user1 sre-user2
Protocol 2
Ciphers aes256-gcm@openssh.com,chacha20-poly1305@openssh.com
MACs hmac-sha2-256,hmac-sha2-512
```

**MikroTik ACL:**
- Management ports (Winbox, SSH, WebFig) доступні **тільки** з VLAN 40 IP range
- `/ip service` — відключити всі невикористовувані (telnet, ftp, api-ssl якщо не потрібно)

---

### Управління секретами

- **HashiCorp Vault** (або Vault у dev mode → production mode з auto-unseal через cloud HSM/AWS KMS)
- Або мінімальна альтернатива: **Ansible Vault** для зберігання credentials у git repo
- **Ніколи:** паролі у plain text в конфігах, ENV variables без шифрування, hardcoded credentials у Docker Compose

**Практика:**
```yaml
# docker-compose.yml - НЕ робити так:
environment:
  MYSQL_PASSWORD: mysecretpassword  # ❌

# Правильно: 
env_file:
  - .env  # .env в .gitignore
# або secrets:
secrets:
  mysql_password:
    file: ./secrets/mysql_password.txt  # ✅
```

- **Ротація:** паролі MySQL, WHMCS API keys, Pterodactyl tokens — ротація кожні 90 днів або при зміні персоналу
- **Аудит Vault:** логи всіх доступів до секретів

---

### Linux Hardening

```bash
# Мінімальний чеклист (автоматизувати через Ansible role):

# 1. Оновлення та патчі
apt-get upgrade -y
apt-get install unattended-upgrades  # автоматичні security updates

# 2. Firewall (ufw або iptables/nftables)
ufw default deny incoming
ufw allow from 10.0.40.0/28 to any port 22  # SSH тільки з management VLAN
ufw enable

# 3. Fail2Ban
apt-get install fail2ban
# jail для sshd, nginx, mysqld

# 4. Sysctl hardening
net.ipv4.ip_forward = 0  # якщо не router
net.ipv4.conf.all.rp_filter = 1  # anti-spoofing
net.ipv4.tcp_syncookies = 1  # SYN flood protection
kernel.dmesg_restrict = 1
kernel.sysrq = 0

# 5. Відключити непотрібні сервіси
systemctl disable avahi-daemon bluetooth cups

# 6. Аудит
apt-get install auditd
# Правила: логувати sudo, su, chmod, passwd, useradd

# 7. CIS Benchmark
# Використовувати lynis для аудиту: lynis audit system
```

---

### Docker Security

```yaml
# docker-compose.yml best practices:

services:
  app:
    image: app:1.2.3  # Тегована версія, не :latest
    read_only: true    # Read-only filesystem
    user: "1000:1000"  # Non-root user
    cap_drop:
      - ALL            # Скинути всі capabilities
    cap_add:
      - NET_BIND_SERVICE  # Додати тільки потрібні
    security_opt:
      - no-new-privileges:true
    tmpfs:
      - /tmp           # Writeable tmp у tmpfs
    networks:
      - internal       # Ізольована мережа
```

**Docker daemon:**
- `/etc/docker/daemon.json`:
```json
{
  "live-restore": true,
  "log-driver": "gelf",
  "log-opts": { "gelf-address": "udp://graylog:12201" },
  "userns-remap": "default",
  "no-new-privileges": true,
  "icc": false
}
```
- `userns-remap`: контейнерний root → непривілейований хост-юзер
- `icc: false`: заборонити inter-container communication без explicit network

---

### Розмежування staff / customer

- **Customer** не має SSH доступу до хосту (тільки до свого ігрового сервера через Pterodactyl Console)
- **Pterodactyl Wings** запускає кожен ігровий сервер у **ізольованому Docker контейнері** з:
  - Обмеженим CPU/RAM (cgroups)
  - Ізольованою мережею (не бачить інших контейнерів)
  - Read-only системними директоріями
- Customer не може виконати `docker ps`, `docker exec` поза своїм контейнером
- Мережева ізоляція: customer servers у VLAN 100, не мають доступу до VLAN 30/40

---

### Аудит дій

- **Auditd** на всіх серверах: логувати sudo, su, useradd, passwd, chmod 777, write до `/etc`
- **SSH session logging:** `script` або `tlog` для запису SSH сесій адмінів до критичних серверів (WHMCS, MySQL)
- Всі auditd логи → Graylog (окремий stream "security-audit")
- **Proxmox:** task logs зберігають хто і коли запустив/зупинив VM
- **WHMCS Activity Log:** вбудований — логує всі admin дії (активувати)
- **Vault audit log:** всі доступи до секретів

---

## 6. Pragmatism / Cost Awareness

### Де НЕ ускладнювати

| Що | Простіше рішення | Обґрунтування |
|---|---|---|
| WordPress HA | Один добре налаштований контейнер + CDN (Cloudflare) | Статичний контент, CDN поглинає більшість навантаження |
| Prometheus clustering | Single Prometheus + remote_write → VictoriaMetrics | Single Prometheus достатній для < 1M series |
| Kubernetes | Docker Compose | Kubernetes = overhead без явної потреби у auto-scaling |
| Service Mesh (Istio) | Nginx reverse proxy | Надлишково для даного масштабу |
| Distributed tracing (Jaeger) | Структуровані логи в Graylog | Повний трейсинг — відкласти, покрити основні use cases логами |

### Де потрібен HA, а де ні

| Сервіс | HA потрібен | Обґрунтування |
|---|---|---|
| MySQL | **Так** | Критичний для billing та panel |
| Edge Router (MikroTik) | **Так** | Single point для всього трафіку |
| Proxmox Cluster | **Так** | Основна платформа для VM |
| VPN/Bastion | **Так** | Без нього немає management доступу |
| WHMCS | **Бажано** | Можна пережити 15 хв downtime |
| WordPress | **Ні** | CDN + fast restore достатньо |
| Graylog | **Ні** | Втрата логів на 30 хв — прийнятно |
| Prometheus | **Ні** | Gaps у метриках при рестарті — прийнятно |
| Alertmanager | **Так** | HA пара — дешево, alerts критичні |
| Pterodactyl Panel | **Ні** | Wings автономні; panel HA — ускладнення |

### При обмеженому бюджеті

**Що робити в першу чергу:**
1. MySQL master-replica (мінімальний cost: 1 додатковий сервер або VM)
2. VPN + Bastion (WireGuard безкоштовний, потрібна тільки VM)
3. Prometheus + VictoriaMetrics single-node (безкоштовний стек)
4. Proxmox 3 ноди мінімум або QDevice (QDevice = будь-який Raspberry Pi / стара VM)
5. Offsite backup: Backblaze B2 (~$6/TB/міс) або Hetzner Storage Box

**Що можна відкласти:**
- Vault (спочатку Ansible Vault + encrypted ENV)
- Graylog cluster (спочатку single-node Graylog)
- VictoriaMetrics cluster (спочатку single-node)
- PBS (Proxmox Backup Server) — спочатку vzdump до NFS
- Elasticsearch 3-node — спочатку single-node (ризик: при рестарті — gap у логах)
- Automated runbooks (спочатку manual runbooks у вікі)

**Cost-ефективний стек для старту:**
```
2x MikroTik (edge, HA pair)         ← пріоритет 1
3x bare-metal (Proxmox cluster)     ← пріоритет 1
1x management server (Docker host)  ← пріоритет 1
1x observability server             ← пріоритет 2
1x backup server + Backblaze B2     ← пріоритет 2
```

### Що відкласти до стабільного фінансування

- HashiCorp Vault Enterprise (залишити OSS або Ansible Vault)
- Kubernetes / Nomad
- Dedicated Elasticsearch cluster (3+ ноди)
- Zabbix HA + Proxy network
- Commercial DDoS mitigation (Arbor, Radware) — залишити RTBH + MikroTik
- Chaos Engineering / GameDays (Gremlin тощо)
- SLO dashboards та error budget tracking (відкласти до стабільної observability)

---

## Висновок по Частині 1

Запропонована архітектура базується на **pragmatic layered approach**: ізоляція через VLAN та зони відповідальності, захист критичних сервісів (MySQL, routing) через HA, observability через комбінацію Zabbix (infra) + Prometheus/VictoriaMetrics (metrics) + Graylog (logs), security через bastion + VPN + мінімальні привілеї.

Ключова філософія: **спочатку захистити критичний шлях** (billing → DB → edge routing), потім нарощувати складність де є чітке обґрунтування. У ігровому хостингу найважливіше — uptime game nodes та billing; всі архітектурні рішення мають слугувати цій меті.

---
*Продовження: Частина 2 — Incident Response / Troubleshooting*
