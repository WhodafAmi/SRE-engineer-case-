# Частина 5. Reliability / Operations Thinking

## 1) Чим ігровий хостинг відрізняється від класичного SaaS

1. Профіль навантаження більш bursty та непередбачуваний (івенти, оновлення гри, стрімери, промо).
2. Толерантність до latency нижча: навіть короткий jitter відчутний як лаг.
3. Значно вищий ризик DDoS і L3/L4 проблем у порівнянні з типовим B2B SaaS.
4. Більше noisy neighbor ефекту на shared нодах.
5. Операційно важливіша network hygiene (routing, shaping, filtering), ніж у багатьох SaaS.

---

## 2) Як швидко відрізнити network issue від host issue

1. Якщо одночасно деградує багато хостів у різних VLAN і є packet loss зовні/на edge: ймовірно network.
2. Якщо проблема локальна для 1-2 нод, з високим iowait/oom/restarts: ймовірно host/storage/container.
3. Якщо BGP flaps або saturate uplink: починати з мережі.
4. Якщо ping ок, але app latency висока: дивитися host/app шар.

Практичне правило:
- Спочатку перевірити доступність і packet loss.
- Потім CPU/iowait/memory.
- Потім сервіси і БД.

---

## 3) Найкритичніші метрики для такої платформи

1. Network:
- packet loss, drops, interface utilization, BGP session state, conntrack usage.
2. Host:
- CPU load, iowait, disk latency (await), memory available, OOM events.
3. Docker:
- restart count, OOMKilled, container CPU/mem throttle, disk usage у /var/lib/docker.
4. MySQL:
- connections/max_connections, replication lag, slow queries, lock waits.
5. Product-level:
- p95/p99 latency ігрових нод, 5xx rate на WHMCS/panel, login success rate.

---

## 4) Найчастіші технічні причини лагів в ігровому хостингу

1. Disk saturation (високий iowait) через логи, backup, noisy tenant.
2. CPU contention на shared ноді.
3. Network saturation або помилки shaping/routing.
4. OOM та restart loops контейнерів.
5. Погано оптимізовані DB запити (slow queries) для panel/billing.
6. DDoS або аномальний трафік окремих клієнтів.

---

## 5) Коли Docker ок, а коли краще не використовувати

Docker ок:
1. Для stateless web/panel сервісів.
2. Для ізоляції game workloads з чіткими limits.
3. Для швидкого rollback і стандартизованого деплою.

Краще не використовувати (або дуже обережно):
1. Для критичної MySQL без зрілих backup/restore і storage практик.
2. Для компонентів, що потребують глибокого доступу до ядра/мережі, де зростає ризик privileged режиму.
3. Де команда не має операційної зрілості для контейнерної безпеки і observability.

---

## 6) Must-have алерти

P1:
1. WHMCS/panel недоступний (blackbox down > 2 хв).
2. BGP peer down / масовий packet loss.
3. OOM kill на критичних вузлах.
4. Disk free < 5% або inode exhaustion.
5. MySQL недоступний або replication lag > 300 сек.

P2:
1. iowait > 20% 10+ хв.
2. Restart spike контейнерів.
3. MySQL connections > 80% ліміту.
4. Elasticsearch cluster not green 10+ хв.

P3:
1. Сертифікати expiring < 14 днів.
2. Повільне зростання використання диску/пам'яті.

---

## 7) Що таке production readiness для нового сервісу

Мінімальний бар'єр:
1. Healthcheck і метрики.
2. Централізовані логи.
3. Resource limits.
4. Security baseline (без root/privileged, secrets не в коді).
5. Backup/restore план (якщо є state).
6. Runbook і rollback план.
7. Відповідальний owner і on-call маршрут.

Якщо хоча б один пункт відсутній, сервіс не має йти в production.

---

## 8) Яку автоматизацію робити першою

1. Автоматизувати базовий hardening і users/SSH keys (Ansible).
2. Автоматизувати деплой compose через Git-backed pipeline.
3. Автоматизувати backup jobs + restore-tests.
4. Автоматизувати алертинг маршрутизацію і maintenance mute.

Не починати з "великої платформи". Починати з repetitive і ризикових ручних операцій.

---

## 9) Як боротися з alert fatigue

1. Кожен алерт має бути actionable.
2. Використовувати for-умови для відсіву transient spikes.
3. Inhibit rules (NodeDown пригнічує похідні алерти).
4. Розділити severity і канали сповіщень.
5. Щотижневий alert review: що було шумом, що пропустили.

Ціль: менше алертів, але вища якість реакції.

---

## 10) Що робить postmortem хорошим

1. Blameless підхід.
2. Чіткий impact (хто і скільки постраждав).
3. Точний timeline з рішеннями.
4. Root cause плюс contributing factors.
5. Detection gaps.
6. Конкретні action items з owner і deadline.

Поганий postmortem закінчується фразою "виправили і рухаємось далі" без системних дій.

---

## 11) У чому реальна користь моніторингу

1. Швидше виявляти інциденти (менший MTTD).
2. Швидше локалізувати причину (менший MTTR).
3. Прогнозувати виснаження ресурсів до аварії.
4. Давати об'єктивні дані для change-risk рішень.
5. Мати матеріал для postmortem і системних покращень.

Моніторинг без дій це шум. Моніторинг, прив'язаний до runbooks і рішень, це reliability engine.

---

## 12) Баланс швидкого фіксу і правильного рішення

Під час інциденту:
1. Спочатку швидка стабілізація (rollback, isolation, degraded mode).
2. Потім глибоке виправлення причини.

Після інциденту:
1. Тимчасовий fix має бути або прибраний, або формалізований.
2. Усі технічні борги з інциденту переходять у action items з дедлайнами.

Senior підхід:
- Не робити permanent архітектуру під тиском інциденту.
- Але і не залишати тимчасовий workaround назавжди.

---

## Короткий висновок

Reliability у хостингу ігор це баланс трьох речей:
1. Сильна мережа (BGP, фільтрація, сегментація).
2. Передбачувана експлуатація (standards, runbooks, change discipline).
3. Жива observability (метрики, логи, алерти, що ведуть до дій).

Саме це перетворює реактивну команду в проактивну SRE-модель.
