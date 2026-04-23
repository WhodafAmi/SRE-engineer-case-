# Частина 2. Incident Response / Troubleshooting

> **Контекст:** п'ятниця, вечір. Промо-акція активна. Зміни у Docker та routing були протягом дня.  
> **Роль:** Primary On-Call Senior SRE  
> **Принцип:** спочатку стабілізувати, потім розслідувати

---

## Перші 15 хвилин — "Triage Phase"

> Мета: зрозуміти масштаб, не заглиблюватися в деталі. Широкий погляд → вузька фокусировка.

### T+0:00 — Отримав алерт / скаргу

**Негайні дії (перші 2 хвилини):**

```
1. Відкрити Zabbix Dashboard → вкладка "Problems" → сортування по severity
2. Відкрити Grafana → dashboard "Infrastructure Overview" → останні 30 хвилин
3. Відкрити Graylog → stream "all-errors" → фільтр: last 15 min, level >= ERROR
4. Перевірити Slack/Telegram on-call → чи є ще хтось онлайн?
5. Оголосити себе як incident commander: "@team Я беру інцидент, не робіть нічого без координації"
```

**Перша оцінка масштабу (Blast Radius Assessment):**

| Питання | Джерело відповіді | Що шукати |
|---|---|---|
| Скільки клієнтів постраждало? | WHMCS ticket queue + Zabbix host count in PROBLEM | Кількість, тип (VPS / game server) |
| Які зони постраждали? | Zabbix map + Prometheus `up` metric | Один rack/VLAN чи всі? |
| Чи живий billing (WHMCS)? | Blackbox exporter → `probe_success{job="whmcs"}` | 0 = критично, 1 = ok |
| Чи живий management plane? | Pterodactyl Panel HTTP check | Wings можуть жити без Panel |
| Чи є мережева проблема? | MikroTik traffic graph + BGP session status | Drop у throughput або BGP flap |
| Коли почалося? | Graylog перший ERROR spike + Zabbix "Problem since" | Корелювати з часом деплою |

---

### T+0:02 — Первинна класифікація проблеми

**Паралельно перевіряю 5 шарів (займає ~5 хвилин):**

#### Шар 1: NETWORK
```bash
# На bastion або edge сервері:
# BGP стан (якщо BIRD/FRR на Linux):
birdc show protocol all | grep -E "BGP|Established|Active|Idle"
# або MikroTik через API / SSH:
ssh admin@mikrotik /routing bgp peer print

# Packet loss до ключових хостів:
mtr --report --report-cycles 5 10.0.30.1   # management server
mtr --report --report-cycles 5 10.0.100.1  # game node

# Bandwidth на edge інтерфейсі (чи не saturated?):
# Zabbix: перевірити graph "Edge Interface bps" → пік = saturated uplink?
# MikroTik:
ssh admin@mikrotik /interface monitor-traffic ether1

# Перевірити чи є routing зміни:
# (нещодавно були "зміни routing" перед інцидентом!)
ssh admin@mikrotik /ip route print
ssh admin@mikrotik /log print where topics~"route"
```

**Червоний прапор:** якщо BGP session "Active" або "Idle" замість "Established" → мережевий інцидент P1, негайно піднімати ISP + rollback routing змін.

#### Шар 2: HOST (bare-metal / VM)
```bash
# SSH до найважливіших хостів (management server, game node):
# CPU load:
uptime
# iowait — ключовий симптом з умови:
iostat -x 1 3
# або швидше:
vmstat 1 5
# Колонка "wa" > 20% = I/O bottleneck

# Disk:
df -h          # чи не заповнений?
lsblk          # структура
iotop -ao -n3  # топ процесів по I/O (якщо встановлений)

# Memory / OOM:
free -h
dmesg | tail -50 | grep -i "oom\|killed\|memory"
grep -i "oom\|out of memory" /var/log/kern.log | tail -20
```

#### Шар 3: STORAGE
```bash
# Перевірити disk I/O latency (критично для MySQL та Elasticsearch):
iostat -x 1 5 | awk '/Device/{p=1} p'
# Якщо await > 100ms для data диску → проблема зберігання

# inode exhaustion (часто ігнорують):
df -i  # якщо Use% = 100% при df -h ок → закінчились inode

# Перевірити чи не заповнений /var/lib/docker:
du -sh /var/lib/docker
# Docker overlay2 може непомітно з'їсти весь диск:
docker system df
```

#### Шар 4: CONTAINER
```bash
# Які контейнери рестартують? (симптом з умови)
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.RestartCount}}"
# або конкретніше:
docker events --since="30m" --filter type=container --filter event=die

# Ресурси контейнерів в реальному часі:
docker stats --no-stream

# Лог контейнера що рестартує (перевірити EXIT code):
docker logs --tail 100 <container_name>
docker inspect <container_name> | jq '.[].State'
# ExitCode: 137 = OOM killed, 1 = application error, 139 = segfault
```

**Ключовий момент:** нещодавні "зміни Docker" → перевірити чи не змінились memory limits або volume mounts.

```bash
# Diff конфігурації (якщо використовується git для docker-compose):
cd /opt/docker-stacks
git log --oneline -10
git diff HEAD~1 HEAD -- docker-compose.yml
```

#### Шар 5: APPLICATION
```bash
# MySQL — живий і відповідає?
mysql -u monitor -p -e "SELECT 1; SHOW GLOBAL STATUS LIKE 'Threads_connected';"
mysql -u monitor -p -e "SHOW SLAVE STATUS\G" 2>/dev/null | grep -E "Running|Behind"

# Перевірити slow query log (чи не забитий запитами?):
mysql -u monitor -p -e "SHOW GLOBAL STATUS LIKE 'Slow_queries';"
# Якщо count різко зріс за 15 хв → slow query проблема

# WHMCS PHP-FPM:
systemctl status php8.2-fpm
# або в контейнері:
docker exec whmcs php-fpm8.2 -t
```

---

### T+0:07 — Попередній вердикт та Blast Radius

**Після 7 хвилин маю відповіді на ключові питання і можу сформулювати:**

```
INCIDENT SNAPSHOT (T+7min):
=============================
Масштаб: [N] клієнтів на [X] нодах
Зачеплені зони: VLAN 100 (game) + частково VLAN 20 (web)
WHMCS: [живий/недоступний]
BGP: [Established/Flapping]
Первинна гіпотеза: [network saturation / iowait / OOM / routing]
Зміна що тригернула: [Docker config change / routing change / traffic spike]
```

---

### T+0:07 — Швидкі Mitigation кроки (не чекаючи повного RCA)

> **Правило:** якщо не впевнений у причині — rollback останніх змін. Це завжди перший крок.

```bash
# 1. Якщо були зміни Docker — негайний rollback:
cd /opt/docker-stacks
git stash  # або git checkout HEAD~1 -- docker-compose.yml
docker compose up -d --no-deps <service>

# 2. Якщо були зміни routing — rollback на MikroTik:
ssh admin@mikrotik /system backup load name=pre-change-backup.backup
# або відновити конкретний маршрут:
ssh admin@mikrotik /ip route add dst-address=0.0.0.0/0 gateway=<old-gw>

# 3. Якщо uplink saturated (DDoS або промо traffic spike):
# Активувати rate limiting per customer:
ssh admin@mikrotik "/queue simple set [find name~'customer'] max-limit=100M/100M"
# або тимчасово обмежити промо трафік

# 4. Якщо disk майже повний:
# Швидко звільнити місце:
docker system prune -f --volumes  # ОБЕРЕЖНО: перевірити що прибираємо
journalctl --vacuum-size=500M     # обрізати старі логи
# Зупинити logrotate якщо не налаштований

# 5. Якщо OOM killer активний:
# Знайти процес що жере пам'ять:
ps aux --sort=-%mem | head -10
# Якщо це конкретний контейнер → поставити memory limit або рестартувати
docker update --memory="2g" --memory-swap="2g" <container>
```

---

## Пріоритизація — що стабілізувати першочергово

> Підхід: **Impact × Blast Radius × Reversibility**

### Порядок пріоритетів:

```
P0 ──► МЕРЕЖЕВА ЗВ'ЯЗНІСТЬ (якщо BGP/routing broken)
        ↓
P1 ──► WHMCS / BILLING
        Обґрунтування: фінансові транзакції, SLA violation, репутація
        Ціна простою: прямий revenue loss
        ↓
P1 ──► ІГРОВІ НОДИ (масовий customer impact)
        Обґрунтування: основний продукт, найбільше скарг
        Митигація: спочатку стабілізувати, потім розслідувати
        ↓
P2 ──► VPS ПЛАТФОРМА
        Обґрунтування: менша кількість клієнтів ніж game servers (типово)
        але важлива для B2B сегменту
        ↓
P2 ──► MONITORING (Zabbix/Prometheus)
        Обґрунтування: якщо сліпий — не можу лікувати
        але тимчасово можна обійтися прямими командами
        ↓
P3 ──► ВНУТРІШНІ СЕРВІСИ (WordPress, статичний сайт)
        Можна тимчасово покласти на maintenance page
```

**Тактика "degraded mode":**
- WordPress → увімкнути Cloudflare "I'm Under Attack" mode (JS challenge) або поставити статичну сторінку
- Pterodactyl Panel → Wings продовжують роботу, Panel можна тимчасово відключити
- Graylog → якщо жере ресурси під час інциденту → тимчасово зупинити, логи буферизуються у Filebeat

---

## Технічне розслідування

> Починається після первинної стабілізації або паралельно якщо є допоміжний інженер.

### Zabbix — що дивитися

```
1. Problems screen → сортувати по "Problem since" → знайти перший алерт
   → це дає timestamp початку інциденту

2. Host → Latest data → порівняти baseline:
   - CPU iowait: норма < 5%, тривога > 20%, критично > 50%
   - Network throughput: чи є різкий стрибок о N:NN (час промо?)
   - Disk write latency: норма < 10ms, погано > 100ms

3. Graphs → накласти графіки кількох хостів:
   - Якщо проблема тільки на одному хості → host-specific issue
   - Якщо на всіх одночасно → network або shared storage

4. Перевірити чи є alerts типу "ICMP Unreachable" на game nodes
   → packet loss підтверджується на рівні monitoring
```

---

### Prometheus / VictoriaMetrics — що дивитися

**Grafana queries для швидкої діагностики:**

```promql
# 1. Які хости деградували? (node_exporter)
topk(10, rate(node_cpu_seconds_total{mode="iowait"}[5m])) * 100
# Хости з найвищим iowait → кандидати на storage проблему

# 2. Чи є OOM kills?
increase(node_vmstat_oom_kill[30m]) > 0
# Якщо так → на яких хостах?

# 3. Рестарти контейнерів (cAdvisor):
increase(container_oom_events_total[30m]) > 0
# або через Docker:
rate(engine_daemon_container_actions_seconds_count{action="die"}[5m])

# 4. MySQL throughput зміни:
rate(mysql_global_status_queries[5m])
# Різкий ріст = query storm; різкий падіть = MySQL недоступний

# 5. MySQL replication lag:
mysql_slave_status_seconds_behind_master
# > 0 = lag, > 30 = проблема, > 300 = критично

# 6. Disk saturation:
rate(node_disk_io_time_seconds_total[5m])
# > 0.8 (80%) = диск saturated

# 7. Network saturation на edge:
rate(node_network_transmit_bytes_total{device="eth0"}[1m]) * 8
# порівняти з максимальним bandwidth інтерфейсу (наприклад, 10Gbps)

# 8. Blackbox: які сервіси недоступні?
probe_success == 0
```

**Корисний підхід — USE Method (Utilization, Saturation, Errors):**
```
Для кожного ресурсу (CPU, disk, network, memory):
  U = наскільки зайнятий (%)
  S = чи є черга / throttling
  E = чи є помилки
```

---

### Graylog — що дивитися

```
1. Streams → "All messages" → time range: -30min до зараз
   Filters:
   - level: >= ERROR
   - Сортування: timestamp

2. Швидкий пошук паттернів:
   Пошук: "Out of memory" OR "OOM" OR "killed process"
   → якщо знайдено → OOM killer активний, знайти який процес

3. Пошук Docker специфічних помилок:
   Пошук: "container" AND ("restart" OR "failed" OR "exited")
   → кореляція з симптомом "рестарти контейнерів"

4. MySQL помилки:
   Пошук: source:"mysql*" AND (level:error OR "too many connections" OR "deadlock")

5. Nginx/PHP помилки:
   Пошук: source:"nginx*" AND (status:502 OR status:503 OR status:504)
   → 502/504 = upstream (PHP-FPM або app) недоступний
   → 503 = rate limit або maintenance

6. Routing зміни (MikroTik syslog):
   Пошук: source:"mikrotik*" AND ("route" OR "bgp" OR "ospf")
   → знайти момент зміни routing відповідно до timestamp інциденту

7. Visualization → Quick Values по "source" → який хост генерує найбільше errors?
   → концентрація errors на одному хості = localized problem
```

**Важливий прийом:** побудувати **timeline в Graylog**:
```
Гістограма помилок за останню годину → знайти "перший spike"
Корелювати з:
  - часом деплою Docker змін
  - часом routing змін
  - часом початку промо (ріст трафіку)
```

---

### Linux команди — детальна діагностика

#### CPU та iowait:
```bash
# Детальний стан CPU:
mpstat -P ALL 1 5
# Колонки: %user, %sys, %iowait, %idle
# iowait > 30% → disk I/O блокує CPU

# Що генерує I/O:
pidstat -d 1 5    # I/O per process
iotop -ao         # інтерактивно, тільки активні

# Чи є runqueue (CPU contention):
vmstat 1 5
# Колонка "r" > кількість CPU = CPU saturation (noisy neighbor?)
```

#### Disk:
```bash
# Детальна статистика дисків:
iostat -x 1 5
# Ключові колонки:
# %util > 80% = disk saturated
# await > 50ms = high latency (для HDD норма 5-20ms, SSD < 1ms)
# svctm (якщо є) — service time per I/O

# Перевірити чи немає disk errors:
smartctl -a /dev/sda | grep -E "Reallocated|Pending|Uncorrectable|FAILED"
# Якщо є pending sectors → диск деградує, ТЕРМІНОВО!

# dmesg для disk errors:
dmesg | grep -E "I/O error|ata[0-9]|blk_update_request|EXT4-fs error"
```

#### Memory / OOM:
```bash
# Детальне використання пам'яті:
free -h
cat /proc/meminfo | grep -E "MemTotal|MemFree|MemAvailable|Cached|SwapUsed"

# Хто з'їв пам'ять:
ps aux --sort=-%rss | head -15

# OOM events:
dmesg -T | grep -i "oom\|out of memory\|killed process"
# Показує: який процес killed, скільки пам'яті хотів, скільки було доступно
# Приклад: "Out of memory: Kill process 12345 (mysqld) score 823 or sacrifice child"

# Swap активність (якщо є swap):
vmstat 1 5
# Колонки si (swap in) та so (swap out) > 0 = система активно свопить → проблема
```

#### Network:
```bash
# Статистика інтерфейсів:
ip -s link show eth0
# RX/TX errors, drops → якщо є drops = buffer overflow або hardware issue

# Поточний трафік:
iftop -i eth0 -n    # інтерактивно по з'єднаннях
nload eth0          # загальний throughput

# Активні з'єднання (чи немає connection flood?):
ss -s              # summary: кількість ESTABLISHED, TIME_WAIT, etc.
ss -tn state established | wc -l   # кількість TCP з'єднань
# Якщо > 10000 TIME_WAIT → можлива проблема з connection exhaustion

# Packet loss (локально):
ping -c 100 -i 0.1 <gateway> | tail -2

# Перевірити conntrack table (якщо iptables/nftables):
cat /proc/net/nf_conntrack | wc -l
sysctl net.netfilter.nf_conntrack_max
# Якщо близько до max → connection table full = нові з'єднання дропаються!
```

#### Docker:
```bash
# Загальний стан:
docker system df          # скільки місця займають images/containers/volumes
docker ps -a              # всі контейнери, включно зі зупиненими

# Деталі рестартів:
docker ps --format "{{.Names}} {{.Status}} {{.RestartCount}}" | sort -k3 -rn

# Inspect контейнера що рестартує:
docker inspect <name> --format '
Name: {{.Name}}
Status: {{.State.Status}}
ExitCode: {{.State.ExitCode}}
OOMKilled: {{.State.OOMKilled}}
StartedAt: {{.State.StartedAt}}
FinishedAt: {{.State.FinishedAt}}'

# Якщо OOMKilled: true → збільшити memory limit або знайти memory leak

# Логи з timestamps (останні 200 рядків):
docker logs --tail 200 --timestamps <container>

# Чи немає проблем з overlay2 (disk):
du -sh /var/lib/docker/overlay2/*/ | sort -rh | head -10
# Якщо один шар займає > 10GB → можливо log flooding в контейнері
```

#### MySQL:
```bash
# Підключення та базові метрики:
mysql -u root -p -e "
  SHOW GLOBAL STATUS LIKE 'Threads_connected';
  SHOW GLOBAL STATUS LIKE 'Threads_running';
  SHOW GLOBAL STATUS LIKE 'Max_used_connections';
  SHOW GLOBAL STATUS LIKE 'Connection_errors_max_connections';
"
# Threads_running >> кількість CPU = CPU contention в MySQL

# Поточні запити (хто що робить):
mysql -u root -p -e "SHOW FULL PROCESSLIST;" | grep -v Sleep | head -30
# Шукати: State = "Waiting for lock", "Copying to tmp table", "Sorting result"
# Тривалі запити > 30 сек = проблема

# InnoDB стан (детально):
mysql -u root -p -e "SHOW ENGINE INNODB STATUS\G" | grep -A5 -E "TRANSACTIONS|BUFFER POOL|ROW OPERATIONS|SEMAPHORES"
# Шукати: "LOCK WAIT", mutex waits, row lock waits

# Replication:
mysql -u root -p -e "SHOW SLAVE STATUS\G" | grep -E "Running|Behind|Error"

# Slow queries за останні 10 хвилин:
mysql -u root -p -e "
  SELECT query_time, lock_time, rows_examined, sql_text
  FROM mysql.slow_log
  WHERE start_time > NOW() - INTERVAL 10 MINUTE
  ORDER BY query_time DESC LIMIT 10;"
```

#### Routing / BGP:
```bash
# Перевірити таблицю маршрутизації на Linux хостах:
ip route show table main
ip route show table all | grep -v "local\|broadcast" | head -30

# Traceroute до зовнішнього IP:
traceroute -n 8.8.8.8

# Якщо BIRD/FRR BGP на Linux:
# BIRD:
birdc show protocol all
birdc show route count
birdc show bfd sessions

# FRR:
vtysh -c "show bgp summary"
vtysh -c "show ip route bgp"
vtysh -c "show ip bgp neighbors <peer_ip> received-routes"

# MikroTik через SSH:
ssh admin@mikrotik "/routing bgp peer print detail"
ssh admin@mikrotik "/routing bgp advertisements print peer=upstream1"
ssh admin@mikrotik "/log print where topics~\"bgp\" and time>today"
```

#### Noisy Neighbor:
```bash
# Знайти "шумного сусіда" — процес або контейнер що монополізує ресурси:

# CPU:
ps aux --sort=-%cpu | head -15
# або per-cgroup (Docker):
cat /sys/fs/cgroup/cpu/docker/<container_id>/cpu.stat
# throttled_time > 0 → контейнер CPU throttled (limit занадто низький або steal)

# Disk I/O per cgroup:
# Знайти cgroup ID контейнера:
CGID=$(docker inspect --format '{{.Id}}' <container>)
cat /sys/fs/cgroup/blkio/docker/${CGID}/blkio.throttle.io_service_bytes

# Мережа (який хост генерує найбільше трафіку):
# На MikroTik:
ssh admin@mikrotik "/ip accounting snapshot take; /ip accounting snapshot print"
# або
ssh admin@mikrotik "/queue simple print stats"
# Знайти customer queue з аномально високим використанням

# Ядерний варіант — ізолювати noisy tenant:
# 1. Знайти container/VM
# 2. Застосувати жорсткий CPU/bandwidth limit:
docker update --cpus="0.5" <container>           # обмежити CPU
tc qdisc add dev eth0 root tbf rate 50mbit burst 10mb latency 50ms  # bandwidth limit
```

---

## Mitigation — варіанти дій

> **Важливо:** кожну дію логувати в incident channel з timestamp та поясненням.

### 1. Rollback останніх змін

```bash
# Docker зміни (якщо використовується git workflow):
cd /opt/services
git log --oneline -5  # переглянути що змінилось
git stash             # або:
git checkout <previous-commit> -- docker-compose.yml
docker compose up -d --no-deps --force-recreate <service>

# Якщо немає git — відновити з backup конфіга:
cp /backup/docker-compose.yml.pre-change /opt/services/docker-compose.yml
docker compose up -d
```

**Коли робити rollback:**
- Симптоми почалися після деплою (кореляція по часу)
- Не розумієш чому — rollback і досліджуй потім
- Rollback завжди швидший за hotfix під час інциденту

---

### 2. Міграція контейнерів / ізоляція проблемних нод

```bash
# Якщо одна Proxmox нода деградує → мігрувати VM на здорову ноду:
# Live migration (shared storage required):
qm migrate <vmid> <target-node> --online 1

# Якщо конкретна game node перевантажена → перемістити ігрові сервери:
# Через Pterodactyl API:
curl -X POST "https://panel/api/application/servers/<server_id>/transfer" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"to_node": <healthy_node_id>}'

# Або позначити ноду як недоступну для нових allocations:
# Pterodactyl Admin → Node → "Maintenance Mode" → ON
# (нові сервери не виділяються, існуючі продовжують роботу)
```

---

### 3. Відключення noisy tenants

```bash
# Знайти top CPU/Network споживачів:
# Game node:
docker stats --no-stream --format "{{.Name}}\t{{.CPUPerc}}\t{{.NetIO}}" | sort -k2 -rn

# Якщо конкретний клієнт генерує DDoS або flood:
# 1. Suspend сервер через Pterodactyl API:
curl -X POST "https://panel/api/application/servers/<id>/suspend" \
  -H "Authorization: Bearer <token>"

# 2. Заблокувати на MikroTik:
ssh admin@mikrotik "/ip firewall address-list add address=<client_ip> list=blocked comment='incident-<date>'"

# 3. Повідомити клієнта (через WHMCS або email):
# Template: "Ваш сервер тимчасово призупинено у зв'язку з надмірним навантаженням на інфраструктуру. Зверніться в support."
```

---

### 4. Rate limiting

```bash
# Nginx — обмежити запити до WHMCS під час навантаження:
# /etc/nginx/conf.d/whmcs.conf:
limit_req_zone $binary_remote_addr zone=whmcs_login:10m rate=5r/m;
location /index.php {
    limit_req zone=whmcs_login burst=10 nodelay;
}
nginx -t && nginx -s reload

# MikroTik — тимчасово знизитиліміт для всіх customer:
ssh admin@mikrotik "/queue simple set [find] max-limit=50M/50M"
# Після стабілізації повернути нормальні ліміти

# Cloudflare (якщо використовується) — увімкнути "Under Attack Mode":
# Cloudflare Dashboard → Security → Settings → Security Level → "I'm Under Attack"
```

---

### 5. Degraded mode — вимкнення другорядних сервісів

```bash
# Порядок вимкнення "неважливих" під час інциденту:

# 1. WordPress / публічний сайт → static maintenance page:
docker compose -f /opt/wordpress/docker-compose.yml stop wordpress
# Nginx fallback:
# location / { return 503 "Scheduled maintenance"; }

# 2. Graylog → якщо жере RAM під час інциденту (ES indexing storm):
docker compose -f /opt/graylog/docker-compose.yml stop graylog
# Filebeat продовжить буферизувати логи локально до 50GB (конфіг залежить від disk)

# 3. Heavy Prometheus scrapers → збільшити scrape interval або зупинити:
# Prometheus --storage.tsdb.retention.size=5GB → звільнити диск
# Або тимчасово: curl -X POST http://prometheus:9090/-/reload після зміни config

# 4. Фонові WHMCS cron jobs → призупинити:
docker exec whmcs php -r "
  \$pdo = new PDO('mysql:host=mysql;dbname=whmcs', 'user', 'pass');
  \$pdo->exec(\"UPDATE tblconfiguration SET value='1' WHERE setting='MaintainenceMode'\");
"
# Показує клієнтам "Maintenance" при вході, але API продовжує працювати
```

---

### 6. Балансування трафіку

```bash
# Якщо один Nginx/proxy перевантажений:
# Перемістити частину трафіку на другий екземпляр через DNS:
# (швидкий варіант — змінити TTL заздалегідь!)

# Якщо є два WHMCS nodes:
# ProxySQL: змінити weights:
mysql -h proxysql -P 6032 -u admin -p -e "
  UPDATE mysql_servers SET weight=1000 WHERE hostname='whmcs-1';
  UPDATE mysql_servers SET weight=100 WHERE hostname='whmcs-2';
  LOAD MYSQL SERVERS TO RUNTIME;
"

# MikroTik ECMP — якщо один uplink деградує:
ssh admin@mikrotik "/ip route set [find gateway=<bad-gw>] disabled=yes"
# Весь трафік через другий uplink
```

---

### 7. Ізоляція проблем

```bash
# Принцип: звузити проблему до мінімального відтворюваного кейсу

# Ізоляція мережі:
# Перевірити чи проблема тільки на одному VLAN:
ping -c 10 10.0.30.1   # internal
ping -c 10 10.0.100.1  # game VLAN
ping -c 10 8.8.8.8     # зовнішній

# Ізоляція storage:
# Запустити простий I/O тест щоб підтвердити проблему:
dd if=/dev/zero of=/tmp/test_io bs=1M count=1000 oflag=dsync 2>&1 | tail -1
# Норма: 300-500 MB/s (SSD), 80-120 MB/s (HDD)
# < 10 MB/s = storage деградує або перевантажений

# Ізоляція MySQL:
# Запустити простий query:
time mysql -u root -p -e "SELECT SLEEP(0);"
# > 1 сек = MySQL сам по собі повільний (lock, CPU, disk)
# < 0.1 сек = MySQL ok, проблема в застосунку або мережі до MySQL
```

---

## Комунікація під час інциденту

> **Правило:** communicate early, communicate often, communicate honestly.  
> Невизначеність краще за мовчання — клієнти пробачать інцидент, але не пробачать відсутність інформації.

---

### Internal Update (Slack / Teams / Telegram) — T+5min

```
🔴 [INCIDENT ACTIVE] P1 — Infrastructure degradation
Time: 21:47 UTC
Incident Commander: @your_name
Status: INVESTIGATING

Symptoms:
- Game server latency elevated
- Container restarts observed
- WHMCS response slow
- High iowait on [nodes]

Current hypothesis: [Docker config change / network saturation / storage issue]
Last change: Docker config update at 20:15 UTC

Actions taken:
- [ ] Assessing blast radius
- [ ] Checking BGP/routing status  
- [ ] Reviewing Docker changes

Next update: in 10 minutes or sooner if status changes.
War room: #incident-2026-04-23
```

---

### Update Support Team — T+10min

```
[INCIDENT UPDATE — Support Team]
Time: 21:57 UTC

Issue: Infrastructure performance degradation affecting game servers and WHMCS.

For L2 Support:
- Do NOT restart servers manually — coordinating from SRE side
- Inform clients: "We are aware of performance issues and actively working to resolve them. ETA: investigating."
- Collect client server IDs from tickets and share in #incident channel
- Priority queue: client reports of server not starting > latency > WHMCS slow

Do NOT:
- Promise specific ETA until we have root cause
- Tell clients "reboot fixed it" — this is a systemic issue
- Escalate to vendor until told to

Next update: 22:10 UTC
```

---

### Повідомлення клієнтам — T+15min

**Перше повідомлення (ранній stage, причина ще невідома):**

```
[STATUS PAGE / WHMCS Announcement]
23 April 2026 — 22:00 UTC

⚠️ Service Degradation — Game Servers & Control Panel

We are currently experiencing performance degradation affecting game servers 
and the control panel. Some customers may notice increased latency, 
connection issues, or delayed responses.

Our engineering team identified the issue and is actively working on resolution.

Affected services:
• Game servers — increased latency
• WHMCS control panel — slow response times
• VPS platform — packet loss (investigation ongoing)

What you should do:
• Do not restart your server manually at this time — it may extend recovery time
• If your server is not responding at all, please open a support ticket

We will provide an update within 30 minutes.
We apologize for the inconvenience.

— Infrastructure Team
```

**Друге повідомлення (після стабілізації):**

```
[STATUS PAGE UPDATE]
23 April 2026 — 22:45 UTC

✅ Issue Identified & Mitigated

Root cause: [Docker configuration change at 20:15 UTC caused memory pressure 
on management nodes, combined with increased traffic from promotional campaign.]

Actions taken:
• Docker configuration rolled back
• Memory limits adjusted
• Rate limiting applied to prevent recurrence

Current status:
• Game servers — RESTORED ✅
• WHMCS — RESTORED ✅  
• VPS platform — Monitoring for stability 🔄

All services are returning to normal. We will monitor closely for the next 2 hours.

A full postmortem will be published within 48 hours.

We sincerely apologize for the disruption to your services.

— Infrastructure Team
```

---

## Postmortem

> **Формат:** blameless postmortem — шукаємо системні причини, не винних людей.  
> **Дедлайн:** написати і розіслати всередині 48 годин після закриття інциденту.

---

```markdown
# Postmortem: Infrastructure Degradation — 2026-04-23

**Severity:** P1
**Duration:** 21:47 UTC → 22:43 UTC (56 хвилин)
**Incident Commander:** [Name]
**Participants:** [Name1, Name2, Name3]
**Status:** CLOSED / Action Items In Progress

---

## Impact

| Метрика | Значення |
|---|---|
| Тривалість деградації | 56 хвилин |
| Повний outage | ~12 хвилин (WHMCS недоступний) |
| Постраждало клієнтів | ~340 game server clients, ~85 VPS клієнтів |
| Підтверджені ticket'и | 47 |
| Revenue impact (estimate) | ~$XXX (SLA credits + potential churn) |
| Зони деградації | VLAN 100 (game), VLAN 20 (web/billing) |

---

## Timeline

| Час (UTC) | Подія |
|---|---|
| 20:15 | Деплой: оновлення Docker Compose конфігурації (memory limits знижені для WHMCS контейнера) |
| 20:30 | Початок промо-акції → зростання трафіку +180% від baseline |
| 21:35 | WHMCS контейнер починає swap (непомічено — алерт на swap не був налаштований) |
| 21:42 | OOM killer прибиває PHP-FPM workers у WHMCS контейнері |
| 21:44 | MySQL отримує connection spike від рестартуючих workers → "Too many connections" |
| 21:47 | Перша скарга клієнта в support. Zabbix alert: "WHMCS HTTP check FAIL" |
| 21:47 | On-call SRE отримує PagerDuty alert |
| 21:52 | Incident Commander визначений, war room відкрито |
| 21:58 | Виявлено кореляцію між Docker змінами та початком симптомів |
| 22:03 | Прийняте рішення: rollback Docker Compose до попередньої конфігурації |
| 22:08 | Rollback виконано, WHMCS контейнер перезапущено з попередніми memory limits |
| 22:15 | WHMCS повністю відновлено |
| 22:20 | MySQL connections нормалізовані |
| 22:30 | Game server latency повернулась до baseline (причина: MySQL connection storm → Pterodactyl Panel timeout cascades) |
| 22:43 | Всі сервіси стабільні, інцидент закрито |
| 22:45 | Публічний status update опублікований |

---

## Root Cause

**Primary root cause:**  
Деплой о 20:15 UTC змінив `memory: 512m` → `memory: 256m` у Docker Compose конфігурації WHMCS контейнера. При штатному навантаженні WHMCS потребує ~350-400MB RAM під навантаженням.

При старті промо-акції о 20:30 трафік зріс у 2.8 рази від baseline. WHMCS почав активно свопити, що спричинило:
1. **Cascade 1:** OOM killer вбиває PHP-FPM workers → WHMCS недоступний
2. **Cascade 2:** Рестарти PHP-FPM workers → кожен restart відкриває новий pool MySQL connections → "Too many connections" (ліміт 151 вичерпано)
3. **Cascade 3:** Pterodactyl Panel (PHP) також використовує MySQL → connection timeout → Wings втрачають синхронізацію зі статусом серверів → клієнти бачать "stuck" стан серверів

**Contributing root cause:**  
Routing зміни, зроблені того ж дня, не вплинули на інцидент безпосередньо, але збільшили latency між VLAN 20 та VLAN 30 на ~8ms через зміну маршруту між management та internal VLAN (субоптимальний next-hop). Це погіршило symptom severity.

---

## Contributing Factors

1. **Відсутність staging environment:** Зміна memory limit не тестувалась під навантаженням. Відсутній load test перед деплоєм.

2. **Відсутній алерт на swap usage:** Zabbix та Prometheus не мали алерту на `vm.memory.size[swapfree] < 10%` та `node_memory_SwapFree < threshold`. WHMCS 35 хвилин свопував до повного краху без жодного алерту.

3. **Одночасність змін:** Docker зміни та routing зміни в один день + запуск промо-акції в той же вечір — відсутній change freeze перед промо.

4. **MySQL `max_connections` не масштабувався:** Ліміт 151 встановлений давно, ніколи не переглядався з урахуванням зростання кількості сервісів.

5. **Відсутній circuit breaker для MySQL connections:** ProxySQL не був налаштований на `max_connections_per_frontend_user` — не обмежував connection storm.

6. **Затримка detection:** Перший алерт прийшов через 5 хвилин після початку OOM (HTTP check має `for: 2m` + polling interval 3 хв). Реальна деградація тривала 12+ хвилин до першого alert.

---

## Detection Gaps

| Gap | Наслідок | Рішення |
|---|---|---|
| Немає алерту на swap | 35 хв непоміченого swap | Додати alert: `node_memory_SwapFree < 10%` |
| Немає алерту на OOM kill | OOM виявлено тільки під час розслідування | `increase(node_vmstat_oom_kill[5m]) > 0` → P1 alert |
| HTTP check interval 3 хв | 3-6 хв detection delay | Зменшити до 30-60 сек для critical endpoints |
| Відсутній MySQL connection alert | Connection exhaustion непомічений | Alert: `Threads_connected / max_connections > 0.8` |
| Немає capacity alert перед промо | Трафік spike без попередження | Додати прогнозний alert (rate of change) |

---

## Що було зроблено добре ✅

- **Incident Commander призначений за 5 хвилин** — чіткий ownership від початку
- **Rollback рішення прийнято швидко** (T+16 хв) — не намагались hotfix під тиском
- **Комунікація з клієнтами** — status update через 15 хвилин після початку
- **War room** — всі рішення координувались в одному місці, no parallel actions
- **Логування дій** під час інциденту — дозволило швидко скласти timeline для postmortem
- **L2 Support** отримав чіткі інструкції і не робив самостійних дій

---

## Що було зроблено погано ❌

- **Change management:** дві зміни в один день + промо вечері без change freeze
- **Тест змін:** memory limit змінений без базового load test
- **Alerting gaps:** swap та OOM не покриті алертами
- **MySQL capacity planning:** ліміт не переглядався роками
- **Rollback план:** не був задокументований перед деплоєм (мав бути у PR)
- **Повільна ескалація:** L2 support отримав update через 10 хвилин, мав бути негайно

---

## Action Items

| # | Дія | Власник | Пріоритет | Дедлайн |
|---|---|---|---|---|
| AI-1 | Додати алерти: swap > 80%, OOM kill, MySQL connections > 80% | SRE Team | P1 | 2026-04-25 |
| AI-2 | Підвищити MySQL `max_connections` до 500 + налаштувати ProxySQL per-user limit | Senior SRE | P1 | 2026-04-24 |
| AI-3 | Запровадити Change Freeze protocol: за 2 год до промо/маркетингових подій заборонені будь-які зміни | Team Lead | P1 | 2026-04-30 |
| AI-4 | Написати deployment checklist: обов'язкові поля "rollback plan" та "load test result" | Senior SRE | P2 | 2026-04-30 |
| AI-5 | Знизити HTTP healthcheck interval для WHMCS до 30 сек | SRE | P2 | 2026-04-25 |
| AI-6 | Додати capacity dashboard: RAM utilization trend + projected exhaustion | SRE | P2 | 2026-05-07 |
| AI-7 | Провести runbook review: додати "swap і OOM" сценарій | SRE Team | P3 | 2026-05-07 |
| AI-8 | Розглянути staging environment для деплоїв критичних сервісів | Management | P3 | 2026-05-31 |

---

## Lessons Learned

> "Кожен інцидент — це інвестиція в надійність, якщо ми з нього вчимося."

1. **Зміни та події не повинні співпадати в часі** без явного дозволу та моніторингу
2. **Відсутність алерту = відсутність видимості** — якщо ресурс не моніториться, він обов'язково стане причиною інциденту
3. **Cascading failures починаються з малого** — 256MB memory limit призвів до P1 на всю платформу
4. **Rollback plan = частина деплою**, не afterthought

---
*Документ підготовлений: 2026-04-25*  
*Review: [Team Lead Name]*  
*Розповсюдження: вся команда + management*
```

---

*Продовження: Частина 3 — Командна робота та операційна модель*
