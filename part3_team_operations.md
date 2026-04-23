# Частина 3. Командна робота та операційна модель

> **Контекст команди:** 1 Senior SRE + 2 Strong Middle SRE + 1 Middle SRE + кілька L2 Support Engineers  
> **Філософія:** Senior — це не той, хто робить все сам. Це той, хто будує систему, де команда працює ефективно без нього.

---

## 1. Розподіл задач під час інциденту

> **Принцип:** чіткі ролі до інциденту → немає хаосу під час інциденту.  
> Якщо під час інциденту люди питають "що мені робити?" — це провал операційної моделі.

### Ролі під час інциденту

| Роль | Хто | Відповідальність |
|---|---|---|
| **Incident Commander (IC)** | Senior SRE | Координація, пріоритизація, комунікація, рішення |
| **Technical Lead** | Strong Middle SRE #1 | Технічне розслідування, виконання mitigation |
| **Comms / Scribe** | Strong Middle SRE #2 або Middle | Ведення timeline, оновлення статус-сторінки, комунікація з клієнтами |
| **Support Liaison** | L2 | Збір скарг, відповіді клієнтам, передача деталей IC |

**Чому Senior НЕ робить технічну роботу руками під час великих інцидентів:**
- Incident Commander, який одночасно діагностує, — це bottleneck
- IC тримає широкий погляд: він бачить всі симптоми одночасно, тоді як Technical Lead заглиблений в один шар
- IC приймає рішення (rollback? escalate? degrade?), не виконує команди

---

### Детальний розподіл дій (за хвилинами)

#### T+0 — Інцидент виявлено

```
Senior SRE (IC):
  ✓ Оголошує себе IC в incident channel
  ✓ Робить первинний blast radius assessment (2-3 хвилини)
  ✓ Викликає Strong Middle #1 (технічне) та Middle/Strong Middle #2 (comms)
  ✓ Визначає severity: P1 / P2
  ✓ Якщо P1 — будить L2 якщо не онлайн

Strong Middle SRE #1 (Technical Lead):
  ✓ Приєднується до war room
  ✓ Отримує первинну гіпотезу від IC
  ✓ Починає технічне розслідування по заданому вектору
  ✓ Не приймає рішень про зміни без погодження з IC

Strong Middle SRE #2 / Middle (Comms):
  ✓ Відкриває incident doc / thread
  ✓ Веде хронологію: фіксує кожну дію з timestamp
  ✓ Готує першу комунікацію для клієнтів (IC затверджує)
  ✓ Оновлює статус-сторінку

L2:
  ✓ Моніторить incoming tickets
  ✓ Збирає: список постраждалих server ID, характер скарг, географія
  ✓ Відповідає клієнтам за шаблоном (не вигадує)
  ✓ Репортує IC кожні 10 хвилин: "N нових тікетів, топ скарга: X"
  ✓ НЕ робить технічних дій (не рестартує, не змінює)
```

#### T+15 — Гіпотеза підтверджена

```
Senior SRE (IC):
  ✓ Приймає рішення: rollback / mitigation / escalation
  ✓ Ставить задачу Technical Lead: "Виконати rollback до версії X"
  ✓ Визначає паралельні треки якщо потрібно
  ✓ Якщо потрібна допомога поза компетенцією команди → ескалує до вендора

Strong Middle #1 (Technical Lead):
  ✓ Виконує погоджену дію
  ✓ Повідомляє IC про кожний крок: "Починаю rollback", "Rollback done, перевіряю"
  ✓ Якщо зміна не дала ефекту — повідомляє IC, не імпровізує

Middle / Strong Middle #2 (Comms):
  ✓ Оновлює клієнтський status update
  ✓ Надсилає update L2 з новою інформацією для відповідей
```

#### T+45 — Стабілізація

```
Senior SRE (IC):
  ✓ Оголошує "monitoring period" (30-60 хв після стабілізації)
  ✓ Призначає відповідального за спостереження (Strong Middle)
  ✓ Починає збір даних для postmortem
  ✓ Пише публічне "resolved" повідомлення

Strong Middle #1:
  ✓ Моніторить метрики протягом monitoring period
  ✓ Готує технічний summary для postmortem

Middle:
  ✓ Фіналізує timeline документ
  ✓ Публікує resolved update

L2:
  ✓ Надсилає follow-up клієнтам що скаржились
  ✓ Закриває/оновлює тікети
```

---

## 2. Ескалації

> **Принцип:** ескалація — це не ознака слабкості, а правильне рішення в правильний момент.  
> Погана практика: Middle сидить над проблемою 2 години і не ескалує. Правильна: ескалює через 20-30 хвилин якщо немає прогресу.

### Матриця ескалації

```
                    INCIDENT SEVERITY
                    
         P3 (low)        P2 (medium)       P1 (high)
         ─────────────────────────────────────────────
L2       Handle alone    Handle + notify   Notify immediately
         (known issues)  Middle SRE        + escalate to SRE
         
Middle   Handle alone    Handle + notify   Notify Senior immediately
SRE      (standard ops)  Senior if > 30m   if unknown or > 15m
         
Strong   Handle alone    Handle alone      Lead technical track
Middle   + document      + document        report to Senior IC
SRE                      
         
Senior   Available for   Available for     IC role
SRE      consultation    consultation      + executive decisions
```

### Що робить кожна роль при ескалації

#### L2 Support — перша лінія

**Вирішує самостійно:**
- Перезапуск ігрового сервера клієнта (якщо відомий тип проблеми)
- Стандартні WHMCS запити: поновлення, довідки
- Перевірка статусу через Zabbix (read-only)
- Відповіді за готовими шаблонами

**Ескалює до Middle SRE якщо:**
- Проблема повторюється > 2 рази за 1 годину на різних клієнтах
- Сервер не запускається після стандартного перезапуску
- Скарга на мережеві проблеми або packet loss (не типова для "сервер завис")
- > 5 клієнтів з однаковою скаргою за 15 хвилин
- Будь-яке що стосується billing або payments

**Що не робить ніколи:**
- Не лізе на сервери через SSH
- Не змінює конфігурації
- Не обіцяє часові рамки без погодження з SRE

---

#### Middle SRE

**Вирішує самостійно:**
- Рестарт сервісів за runbook (якщо runbook існує)
- Стандартна діагностика: перевірка логів, метрик
- Розгортання hotfix якщо є погоджена процедура
- Масштабування ресурсів в межах визначених лімітів

**Ескалює до Strong Middle або Senior якщо:**
- Проблема виходить за межі відомих runbooks
- Потенційний blast radius ширший ніж очікувалось
- Будь-яка зміна у production routing або BGP
- MySQL або Proxmox — будь-яка нестандартна ситуація
- Не має прогресу через 20-30 хвилин

**Ключове правило для Middle SRE:**
```
Якщо не впевнений — не роби.
Краще ескалювати і почути "це ок, продовжуй" 
ніж зробити і поглибити інцидент.
```

---

#### Strong Middle SRE

**Вирішує самостійно:**
- Більшість P2 інцидентів
- Складна діагностика (network, storage, kernel)
- Rollback змін у межах своїх систем
- Координація команди під час P2

**Ескалює до Senior якщо:**
- P1 інцидент або розширення P2 до P1
- Потрібне рішення що виходить за технічні межі (вплив на клієнтів, публічна комунікація)
- Вимагає зміни в BGP, MikroTik або core network
- Конфлікт між можливими рішеннями
- Ситуація поза попередніми runbooks і немає очевидного рішення

---

### Зменшення Bus Factor

> **Bus Factor = 1** означає: якщо одна людина потрапляє під автобус (або звільняється) — команда втрачає критичне знання.  
> Мета Senior: знизити bus factor нижче 2 по кожному критичному компоненту.

**Карта знань (Knowledge Map):**

| Компонент | Хто знає | Bus Factor | Дія |
|---|---|---|---|
| BGP + MikroTik конфіг | Тільки Senior | **1** 🔴 | Провести 2 сесії knowledge transfer для Strong Middle |
| MySQL replication + failover | Senior + Strong Middle #1 | **2** 🟡 | Залучити Strong Middle #2 |
| Proxmox cluster ops | Senior + Strong Middle #1 | **2** 🟡 | Написати runbook |
| Pterodactyl API | Strong Middle #1 | **1** 🔴 | Knowledge transfer + документація |
| WHMCS конфіг | Senior | **1** 🔴 | Написати runbook + залучити Middle |
| VirtFusion ops | Strong Middle #2 | **1** 🔴 | Cross-training |
| Graylog pipelines | Strong Middle #1 | **1** 🔴 | Документація + peer review |

**Заходи зниження bus factor:**

```
1. ДОКУМЕНТАЦІЯ (найефективніший метод)
   → Кожна ключова система має runbook у вікі
   → Runbook перевіряється іншим інженером (peer review)
   → Правило: якщо тільки ти знаєш як щось робити — ти повинен написати це до кінця тижня

2. PAIR OPERATIONS
   → Складні операції (BGP зміни, MySQL failover) виконуються у парі
   → Молодший бере keyboard, старший — oversight
   → Ефект: передача знань + зменшення помилок

3. ON-CALL ROTATION
   → Кожен Strong Middle і Middle бере on-call shift
   → Senior доступний як escalation path, не primary on-call
   → Після кожного on-call shift: 15-хвилинний debrief

4. ROTATION PO СИСТЕМАХ
   → Щомісяця: один інженер відповідає за конкретну підсистему
   → Мета: розподілити ownership, не сконцентрувати

5. INCIDENT REVIEWS
   → Після кожного P1/P2: team review (не тільки IC)
   → Всі учасники розказують свій погляд на інцидент
   → Виявляє gaps у знаннях РАНІШЕ ніж наступний інцидент
```

---

## 3. Перші 90 днів як Senior SRE

> **Підхід:** перший місяць — спостерігай і слухай більше, ніж змінюй.  
> Не приходь з готовими рішеннями. Спочатку зрозумій чому поточний стан такий як є.

### Загальна структура

```
Дні 1–30:  Observe & Assess
  → Зрозуміти поточний стан
  → Визначити critical gaps
  → Побудувати довіру в команді

Дні 31–60: Fix & Stabilize  
  → Закрити найгостріші проблеми
  → Запустити базові процеси
  → Перші deliverables

Дні 61–90: Improve & Delegate
  → Систематичні покращення
  → Знання передані команді
  → Roadmap на наступні 6 місяців
```

---

### 5–7 конкретних покращень

#### Покращення #1 — Alerting Audit (Дні 1-14)
**Проблема:** типова ситуація — або занадто багато алертів (noise → alert fatigue → ігнорування), або критичні gaps (swap, OOM — як у нашому інциденті).

**Дії:**
```
1. Зібрати всі існуючі алерти (Zabbix + Prometheus + будь-які інші)
2. Класифікувати кожен алерт:
   - "Актуально отримав і діяв" за останні 30 днів → залишити
   - "Отримав і проігнорував" → видалити або понизити severity
   - "Не отримував але мав би" → додати
3. Провести "alert review" з командою: що вони реально читають?
4. Результат: < 5 P1 алертів на тиждень у спокійний час
```

**Метрика успіху:** MTTD (Mean Time to Detect) P1 інцидентів < 5 хвилин.

---

#### Покращення #2 — Runbook Library (Дні 7-30)
**Проблема:** знання в головах конкретних людей → bus factor → chaos під час інциденту.

**Дії:**
```
Тиждень 1: Audit — які runbooks існують? (часто: жодних)
Тиждень 2: Визначити топ-10 найчастіших інцидентів/операцій
           (дивитись: Zabbix history, ticket queue, Graylog errors)
Тиждень 3-4: Написати runbooks для топ-10
             Формат: Alert description → Impact → Steps → Escalation

Обов'язкові runbooks (мінімум):
  ✓ MySQL replication lag / failure
  ✓ Disk space critical
  ✓ OOM / high memory
  ✓ Game node unreachable
  ✓ WHMCS down
  ✓ BGP session down
  ✓ Proxmox node unreachable
  ✓ High iowait
  ✓ Container restart loop
  ✓ SSL certificate expiry
```

**Формат runbook у вікі:**
```markdown
## Runbook: MySQL Replication Lag

**Алерт:** `MySQLReplicationLag > 60s`
**Severity:** P2 → P1 якщо > 300s
**On-call step:** L2 → ескалюй до Middle SRE

### Діагностика (5 хв)
1. `mysql -e "SHOW SLAVE STATUS\G"`
2. Перевірити: Slave_IO_Running, Slave_SQL_Running, Seconds_Behind_Master
3. Перевірити disk iowait на replica: `iostat -x 1 3`

### Виправлення
- Якщо Slave_SQL_Running=No та є SQL error → [крок...]
- Якщо тільки lag → [крок...]

### Ескалація
Якщо не вирішено за 20 хв → @senior-sre
```

---

#### Покращення #3 — On-Call Process (Дні 15-30)
**Проблема:** відсутній формалізований on-call → "Senior завжди на телефоні" → burnout.

**Дії:**
```
1. Визначити rotation schedule:
   - Primary on-call: Strong Middle або Middle (5-7 днів)
   - Secondary (escalation): Senior SRE
   - Правило: primary намагається вирішити; Secondary тільки якщо primary застряг > 20 хв

2. Налаштувати PagerDuty / OpsGenie / Alertmanager routing:
   - P1 → дзвінок primary on-call
   - P2 → Slack push notification
   - P3 → Slack message (не буди)

3. On-call handoff щотижня (15 хвилин):
   - "Що сталося цього тижня"
   - "На що звернути увагу"
   - "Що ще не вирішено"

4. On-call compensation:
   - Якщо > N дзвінків за зміну → post-mortem чому так багато
   - SRE не має витрачати > 2 год/тиждень на on-call incidents в середньому

5. Захист від burnout:
   - Після важкого on-call (P1 вночі) → comp day або пізній старт
   - Senior не може бути primary on-call > 2 тижні підряд
```

---

#### Покращення #4 — Change Management Process (Дні 20-45)
**Проблема:** зміни в production без контролю → інциденти як в частині 2.

**Дії:**
```
Запровадити легкий Change Process (не важкий ITIL-style):

РІВЕНЬ 1 — Standard Change (низький ризик):
  Приклади: оновлення пакету, restart сервісу, config tweak
  Процес: Pull Request → peer review → merge → deploy
  Час: без затримок

РІВЕНЬ 2 — Normal Change (середній ризик):
  Приклади: зміна memory limits, routing tweaks, нові сервіси
  Процес: PR + опис rollback plan + 1 reviewer approval
  Change Window: робочий день, не п'ятниця вечір
  Повідомлення команди: в Slack перед деплоєм

РІВЕНЬ 3 — Emergency Change (під час інциденту):
  Процес: IC approves verbally → execute → document після
  
CHANGE FREEZE правила:
  - За 2 год до/після маркетингових подій (промо, розсилки)
  - П'ятниця 17:00 → понеділок 10:00 (якщо не emergency)
  - Під час on-call handoff (не змінювати в час передачі)
```

---

#### Покращення #5 — Observability Gaps (Дні 30-60)
**Проблема:** типовий стан — Zabbix базово налаштований, Prometheus є але не всі exporters розгорнуті, Graylog приймає логи але немає структурованих alerts.

**Дії (пріоритизований список):**
```
Тиждень 5-6:
  ✓ Додати алерти на swap, OOM, disk inode, conntrack
  ✓ Розгорнути node_exporter на всіх хостах (якщо відсутній)
  ✓ Додати mysqld_exporter + MySQL dashboard у Grafana
  ✓ Blackbox exporter для всіх критичних endpoints
  ✓ Налаштувати Alertmanager: severity routing, inhibit rules

Тиждень 7-8:
  ✓ cAdvisor для Docker container metrics
  ✓ Graylog: створити Streams (security, errors, game-servers)
  ✓ Graylog: pipeline для парсингу Nginx access logs (extracted status code)
  ✓ Grafana: один "Incident Dashboard" з усіма критичними метриками

Тиждень 9-12:
  ✓ SLO визначення для топ-3 сервісів (WHMCS, game nodes, VPS)
  ✓ Error budget tracking
  ✓ Capacity planning dashboard (trend + projected exhaustion)
```

---

#### Покращення #6 — Infrastructure as Code (Дні 45-90)
**Проблема:** конфігурації змінені вручну → snowflake servers → "тільки Іван знає як це налаштовано".

**Підхід (прагматичний, не ідеальний):**
```
Крок 1 (Дні 45-60): Ansible для базового hardening
  → Роль: common (sysctl, fail2ban, unattended-upgrades, auditd)
  → Роль: users (SSH keys management)
  → Застосувати до всіх серверів
  → Результат: reproducible base OS configuration

Крок 2 (Дні 60-75): Git для Docker Compose конфігурацій
  → Перенести всі docker-compose.yml у Git repo
  → Правило: зміна конфігурації = commit, не ручне редагування на сервері
  → Простий deploy script: git pull && docker compose up -d

Крок 3 (Дні 75-90): Документування "як встановлено" для критичних систем
  → MySQL: ansible role або хоча б README з кроками
  → Proxmox: задокументувати cluster setup
  → MikroTik: export конфігурації у Git (/export compact)
```

**НЕ робити в перші 90 днів:**
- Переписувати все на Terraform/Pulumi — занадто великий scope
- Вводити Kubernetes — overhead без потреби
- Повна автоматизація — спочатку стабілізувати

---

#### Покращення #7 — Knowledge Sharing (Дні 1-90, безперервно)
**Проблема:** Senior є "oracle" — всі приходять з питаннями. Це bottleneck.

**Дії:**
```
1. WEEKLY SYNC (30 хвилин, щотижня):
   - "Що трапилось цього тижня" (incidents, changes)
   - "Що плануємо наступного тижня"
   - "Питання/блокери"
   - Ротація ведучого (не завжди Senior)

2. TECH TALKS (45 хвилин, раз на 2 тижні):
   - Один інженер показує щось команді
   - Теми: "Як я налагоджував X", "Новий інструмент Y", "Deep dive у MySQL replication"
   - Senior показує перший — знижує бар'єр

3. INCIDENT REVIEW (після кожного P1/P2):
   - 30 хвилин з усією командою
   - Фокус: що можемо покращити системно

4. ДОКУМЕНТАЦІЯ як НОРМА, не виняток:
   - "Вирішив проблему? Напиши як" — вимога, не прохання
   - PR review включає: "чи потрібен runbook для цієї зміни?"
   - Вікі — живий документ, не архів
```

---

## 4. Технічні стандарти

> **Мета:** зменшити cognitive overhead при вирішенні рутинних питань.  
> Стандарти — не бюрократія. Це задокументовані відповіді на "як ми це робимо тут".

---

### Operational Standards

#### Git Flow для інфраструктурних змін
```
main branch = production state
  ↑
feature/fix branch → PR → review → merge → deploy

Правила commits:
  ✓ Атомарні коміти (один commit = одна логічна зміна)
  ✓ Commit message формат:
    <type>(<scope>): <description>
    
    Приклади:
    fix(whmcs): increase memory limit to 512m
    feat(monitoring): add OOM kill alert
    chore(mikrotik): export current config backup
    
  ✓ НЕ комітити: паролі, API keys, приватні ключі
  ✓ .gitignore: .env файли, *.key, secrets/
```

#### Change Management Checklist (для PR/MR)
```markdown
## Pre-deployment checklist

**Зміна:**  [ опис ]
**Автор:**  [ ім'я ]
**Reviewer:** [ ім'я ]
**Дата/Час деплою:** [ ]

### Оцінка ризику
- [ ] Це Standard / Normal / Emergency change?
- [ ] Який blast radius якщо щось піде не так?
- [ ] Чи є change freeze зараз?

### Технічна готовність
- [ ] Зміна протестована в staging / локально?
- [ ] Rollback plan визначений і задокументований?
- [ ] Rollback протестований (хоча б подумки)?
- [ ] Чи потрібен maintenance window?

### Rollback plan
[ Конкретні команди/кроки для відкату, не "просто зробимо навпаки" ]

### Monitoring після деплою
- [ ] Які метрики перевірити після деплою?
- [ ] Скільки часу моніторимо після? (мінімум 15 хвилин)
- [ ] Хто моніторить?

### Комунікація
- [ ] Команда повідомлена в Slack?
- [ ] L2 Support повідомлений (якщо customer-facing)?
- [ ] Клієнти повідомлені (якщо потрібно)?
```

---

### Вимоги до rollout

#### Стандарти деплою

```
ЗАБОРОНЕНО:
  ✗ Деплой у п'ятницю після 15:00 (якщо не emergency)
  ✗ Деплой без peer review для Normal/Emergency changes
  ✗ Деплой під час on-call handoff
  ✗ Одночасний деплой більше ніж одного сервісу
  ✗ Деплой без rollback plan

ОБОВ'ЯЗКОВО:
  ✓ Один reviewer для будь-якого change у production
  ✓ Повідомлення в #deployments Slack channel: "Починаю деплой X"
  ✓ Моніторинг 15+ хвилин після деплою
  ✓ Підтвердження в channel: "Деплой X завершено, моніторю"
  ✓ Rollback якщо метрики деградують протягом 15 хвилин
```

#### Docker Compose стандарти
```yaml
# Обов'язкові поля для кожного сервісу:
services:
  example:
    image: example:1.2.3        # ✓ Пінована версія (не latest)
    restart: unless-stopped     # ✓ Явна restart policy
    mem_limit: 512m             # ✓ Memory limit (обов'язково!)
    mem_reservation: 256m       # ✓ Memory soft limit
    logging:                    # ✓ Централізоване логування
      driver: gelf
      options:
        gelf-address: "udp://graylog:12201"
        tag: "service-name"
    labels:                     # ✓ Метадані для troubleshooting
      - "team=sre"
      - "service=example"
      - "version=1.2.3"
    healthcheck:                # ✓ Healthcheck (обов'язково!)
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

#### Linux сервер стандарти (base image / Ansible role)
```yaml
# Базові вимоги до кожного нового сервера:
- name: Base server configuration
  tasks:
    # Обов'язкові пакети
    - apt: name={{ item }} state=present
      with_items:
        - fail2ban
        - auditd
        - unattended-upgrades
        - htop
        - iotop
        - net-tools
        - curl
        - jq
        - chrony       # NTP синхронізація (критично для логів та Graylog)

    # Обов'язкові налаштування
    - name: Disable root SSH
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^PermitRootLogin'
        line: 'PermitRootLogin no'

    - name: Disable password auth
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^PasswordAuthentication'
        line: 'PasswordAuthentication no'

    # Обов'язкові агенти
    - name: Install Zabbix Agent 2
      # ... task
    - name: Install node_exporter
      # ... task
    - name: Install Filebeat
      # ... task
```

---

### Вимоги до нових сервісів

> Будь-який новий сервіс перед виходом у production **ПОВИНЕН** мати:

```
CHECKLIST "Production Readiness" для нового сервісу:

OBSERVABILITY (обов'язково):
  ✓ Healthcheck endpoint (HTTP /health або аналог)
  ✓ Метрики доступні (Prometheus endpoint або Zabbix item)
  ✓ Логи йдуть у Graylog (через GELF або Filebeat)
  ✓ Базовий Grafana dashboard або Zabbix screen

RELIABILITY (обов'язково):
  ✓ Memory limit встановлений у Docker
  ✓ Restart policy визначена
  ✓ Backup strategy визначена (що, як часто, куди)
  ✓ Що станеться якщо сервіс впаде? (blast radius documented)

SECURITY (обов'язково):
  ✓ Не запускається від root (якщо Docker)
  ✓ Секрети через env_file або secrets (не hardcoded)
  ✓ Мережевий доступ мінімальний (тільки потрібні порти)
  ✓ Версія пінована (не :latest)

OPERATIONS (обов'язково):
  ✓ Runbook написаний (хоча б мінімальний)
  ✓ Rollback план визначений
  ✓ On-call знає про сервіс
  ✓ Документація: що робить, як запустити, як зупинити, де логи

БАЖАНО:
  ☐ Load test проведений
  ☐ Failure scenarios перевірені (що буде якщо MySQL недоступний?)
  ☐ Alert на аномальну поведінку
```

**Правило:** якщо сервіс не має healthcheck і не відправляє логи — він не йде в production. Без виключень.

---

### Knowledge Sharing стандарти

#### Документація

```
Структура вікі (Confluence / Outline / Notion):

/infrastructure
  /runbooks           ← Покроковий troubleshooting
  /architecture       ← System design, diagrams
  /services           ← Кожен сервіс: what, where, how
  /on-call            ← On-call guide, escalation paths
  /postmortems        ← Всі postmortems (публічні для команди)
  
/processes
  /change-management  ← Change process, freeze calendar
  /incident-response  ← Incident process, roles, templates
  /deployments        ← Deployment standards, checklists
  
/team
  /onboarding         ← Новий інженер за 1 тиждень знає де що
  /access             ← Хто має доступ до чого
  /contacts           ← Ескалаційні контакти, вендори
```

#### Definition of Done для задач SRE

```
Задача вважається завершеною коли:
  ✓ Зміна задеплоєна та стабільна (15+ хвилин моніторингу)
  ✓ Якщо нова функціональність — runbook написаний
  ✓ Якщо новий сервіс — Production Readiness checklist пройдений
  ✓ Якщо incident — postmortem написаний
  ✓ Якщо automation — документований і переданий команді
  ✓ Якщо змінилась архітектура — Architecture doc оновлений
```

#### Code/Config Review стандарти

```
Що reviewer перевіряє (не тільки "чи працює"):

1. CORRECTNESS: чи вирішує задачу?
2. SAFETY: чи є rollback plan? чи є blast radius?
3. OBSERVABILITY: чи є logging/metrics?
4. SECURITY: секрети? права доступу? мережа?
5. SIMPLICITY: чи не надто складно для задачі?
6. DOCUMENTATION: чи потрібен runbook/update?

Правило review:
  - Review < 24 год для Normal changes
  - Review < 1 год для Emergency changes
  - Якщо reviewer не відповідає > 4 год → ескалювати або знайти іншого
  - "LGTM" без коментарів — не прийнятно для Normal/Emergency changes
```

---

## Підсумок по Частині 3

Senior SRE в даному контексті — **force multiplier**: один Senior, який правильно організував команду, робить 4 людей ефективнішими, ніж 4 Senior'и, які працюють ізольовано.

Ключові принципи операційної моделі:
1. **Чіткі ролі** під час інциденту → без хаосу, без "а що мені робити?"
2. **Ескалація як норма**, не як визнання слабкості
3. **Bus factor зниження** через документацію + pair operations + rotation
4. **Процеси легкі** але обов'язкові — change checklist не займає > 10 хвилин, але рятує від п'ятничних інцидентів
5. **Перші 90 днів** — стабілізація і фундамент, не революція

---
*Продовження: Частина 4 — Практична частина*
