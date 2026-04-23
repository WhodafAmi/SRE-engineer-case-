# Частина 4. Практика (Обрано Варіант A — Review)

## 0) Вхідні дані

Проаналізовано Docker Compose з сервісами:
- nginx
- php-fpm
- mysql
- pterodactyl/panel
- game1
- game2

Ключові симптоми ризику з прикладу:
- масове використання образів latest;
- секрети в open text;
- APP_DEBUG=true у production;
- privileged=true для game контейнерів;
- немає resource limits, healthchecks, лог-політики, сегментації мереж.

---

## 1) Findings (що не так)

## 1.1 Critical (виправити негайно)

1. Секрети в compose (MYSQL_ROOT_PASSWORD: rootpass)
- Ризик: компрометація БД при витоку репозиторію/backup/скріншоту.
- Наслідок: повний доступ до billing/web даних.
- Рішення: Docker secrets або env_file поза Git, ротація паролів, мінімальні DB users.

2. APP_DEBUG=true у production
- Ризик: витік stack traces, env, внутрішніх шляхів, можливий leak токенів.
- Наслідок: зниження security posture, спрощення exploitation.
- Рішення: APP_DEBUG=false; окремий лог-канал для debug тільки в staging.

3. privileged=true для game1/game2
- Ризик: контейнер майже як root на хості, підвищення шансів container escape.
- Наслідок: компрометація Docker host і сусідніх контейнерів.
- Рішення: прибрати privileged, додати cap_drop: [ALL], точкові cap_add тільки при необхідності.

4. mysql:latest і nginx:latest
- Ризик: неконтрольований drift версій, раптові breaking changes після restart/pull.
- Наслідок: інциденти після апдейтів без change window.
- Рішення: pin версій (наприклад mysql:8.0.39, nginx:1.27.1-alpine), оновлення тільки через керований rollout.

---

## 1.2 High (високий пріоритет)

5. Немає healthcheck у сервісів
- Ризик: оркестратор не знає, що сервіс деградував; restart policy не допомагає.
- Наслідок: довший MTTD, каскадні помилки.
- Рішення: healthcheck для nginx, php-fpm, mysql, panel.

6. Немає resource limits
- Ризик: noisy neighbor, OOM kill, iowait spikes, деградація всього хоста.
- Наслідок: одночасні рестарти контейнерів, lag для клієнтів.
- Рішення: mem_limit, cpus, pids_limit, ulimits.

7. Немає лог-стратегії
- Ризик: втрата діагностики або переповнення диска логами.
- Наслідок: інцидент без форензики або disk-full outage.
- Рішення: централізований GELF/syslog + max-size/max-file fallback.

8. Відсутня мережева сегментація в compose
- Ризик: зайва lateral movement між сервісами.
- Наслідок: compromise одного контейнера шириться далі.
- Рішення: окремі мережі edge/app/data, MySQL тільки у data network.

---

## 1.3 Medium (планово виправити)

9. Немає non-root user політики
- Ризик: більший blast radius при RCE в контейнері.
- Рішення: user: 1000:1000 де можливо, read_only: true, tmpfs для тимчасових файлів.

10. Немає restart backoff логіки / anti-thrash
- Ризик: restart storm при аварії залежностей.
- Рішення: додати залежності через healthcheck + перевірити політику restart та readiness.

11. Публічні порти без мінімізації exposure
- Ризик: непотрібна поверхня атаки.
- Рішення: зовні відкривати лише 80/443 на reverse proxy; внутрішні сервіси без прямого publish.

12. Відсутній контроль supply chain
- Ризик: вразливі образи або неочікувані зміни.
- Рішення: image scanning (Trivy), SBOM, підписані образи.

---

## 2) Пріоритизація виправлень

## Фаза 0 (сьогодні, 2-4 години)
1. Вимкнути debug у panel/WHMCS/PHP додатках.
2. Прибрати privileged=true з game контейнерів.
3. Зафіксувати теги образів (прибрати latest).
4. Прибрати plaintext secrets з compose, замінити на secrets/env_file.

## Фаза 1 (1-2 дні)
1. Додати resource limits для всіх сервісів.
2. Додати healthchecks + залежності за готовністю.
3. Впровадити ротацію логів + централізований експорт в Graylog.
4. Розбити мережі (edge/app/data), закрити зайві порти.

## Фаза 2 (1-2 тижні)
1. Trivy scanning у CI.
2. Rollout стандарт і preflight чеклист.
3. Runbooks для: restart loop, OOM, DB saturation, high iowait.
4. Chaos-lite drills на staging.

---

## 3) Покращений еталонний compose

Реалізація збережена в окремому файлі: docker-compose.secure.example.yml.

Що саме покращено у версії:
- pinned image versions;
- відключений debug у production;
- secrets через files;
- healthchecks;
- базові resource limits;
- logging policy;
- мережі edge/app/data;
- least privilege налаштування для game сервісів.

---

## 4) Мінімальний rollout-план без простою

1. Підготувати secrets і новий compose на staging, прогнати docker compose config.
2. Прогнати smoke tests:
- nginx 200/301;
- php-fpm readiness;
- mysql connect + simple query;
- panel login.
3. Прод rollout:
- спочатку logging та healthchecks;
- потім limits на не-критичних сервісах;
- потім core сервіси (mysql/panel) у maintenance window.
4. Моніторити 30-60 хв:
- container restarts;
- iowait;
- mysql connections/latency;
- 5xx rate на nginx.
5. При деградації вище порогу одразу rollback до попереднього compose commit.

---

## 5) Risk Register (коротко)

- Найбільший бізнес-ризик: mysql + billing compromise через слабке secret management.
- Найбільший технічний ризик: host compromise через privileged game containers.
- Найбільший операційний ризик: latest tags + відсутність стандарту rollout.

---

## 6) Висновок

Поточний compose підходить для dev/demo, але не для production ігрового хостингу.

Критичний шлях hardening:
1. Security (secrets, debug off, no privileged)
2. Reliability (healthchecks, limits, logging)
3. Operability (version pinning, rollout standard, runbooks)

Ці кроки суттєво зменшують імовірність інцидентів типу: restart storm, OOM cascade, compromise host, непередбачувані падіння після pull.
