# Тестове завдання Senior SRE / Infrastructure SRE

## Що входить у пакет

- Частина 1: system design і production architecture
- Частина 2: incident response і troubleshooting
- Частина 3: командна робота та операційна модель
- Частина 4 (обрана практична): Review Docker Compose з пріоритетами та hardening
- Частина 5: reliability thinking
- Додаток: покращений еталонний Docker Compose

Файли:
- part1_system_design.md
- part2_incident_response.md
- part3_team_operations.md
- part4_practice_variant_a_review.md
- part5_reliability_thinking.md
- docker-compose.secure.example.yml

---

## Як запускати / перевіряти практичну частину

Обраний практичний варіант: A (Review).

Для технічної валідації покращеної конфігурації з docker-compose.secure.example.yml:

1. Підготувати секрети:
- створити директорію ./secrets
- створити файли:
  - ./secrets/mysql_root_password.txt
  - ./secrets/mysql_app_password.txt

2. Перевірити синтаксис compose:
- docker compose -f docker-compose.secure.example.yml config

3. Підняти стенд локально (опційно):
- docker compose -f docker-compose.secure.example.yml up -d

4. Перевірити статус:
- docker compose -f docker-compose.secure.example.yml ps
- docker compose -f docker-compose.secure.example.yml logs --tail=100

5. Зупинити стенд:
- docker compose -f docker-compose.secure.example.yml down

Примітка: це приклад production-oriented шаблону. Для реального продакшену потрібна адаптація під мережу, сховище і політики доступу компанії.

---

## Припущення

1. Є окремий management доступ (VPN/bastion) і сегментація VLAN.
2. Compose використовується для частини сервісів, а не для всього стеку.
3. MySQL у прикладі залишено контейнеризованим як шаблон, але для критичного billing продакшену рекомендовано виділений MySQL хост/VM з реплікацією.
4. Центральний моніторинг/логування вже існує або планується (Zabbix, Prometheus, Graylog).
5. Є Git-процес і базовий peer review для змін інфраструктури.

---

## Що ще покращити (next steps)

1. Додати CI перевірки:
- lint compose;
- image scan (Trivy);
- policy checks (без latest, без privileged, без plaintext secrets).

2. Додати staging профіль:
- staging compose з synthetic load тестами перед production rollout.

3. Додати baseline runbooks:
- restart loop;
- OOM;
- MySQL saturation;
- high iowait;
- network packet loss.

4. Перевести секрети на Vault/External Secret Store.

5. Описати офіційний rollout стандарт:
- change risk;
- rollback plan;
- post-deploy monitoring критерії.

---

## Примітка про practical scope

У цьому сабміті як обов'язкова практична частина надано Варіант A (детальний review).
Файл docker-compose.secure.example.yml додано як приклад реалізації запропонованих покращень для швидкої перевірки і подальшої адаптації.
