# Netology Zabbix — Развёртывание системы мониторинга

Репозиторий содержит отчёт по практическим заданиям модуля **«Мониторинг»** курса DevOps/SRE на платформе Netology.

**Цель:** развернуть Zabbix Server в Яндекс.Облаке и настроить мониторинг двух хостов через Zabbix Agent.

---

## 🛠 Технологии

- **Облако:** Yandex Cloud (Compute Cloud)
- **ОС:** Debian 11 (Bullseye)
- **БД:** PostgreSQL 13
- **Мониторинг:** Zabbix 6.0 LTS
- **Веб-сервер:** Apache 2
- **Агент:** Zabbix Agent 6.0

---

## 📋 Задание 1. Развёртывание Zabbix Server

### 1.1. Создание виртуальной машины

Создана прерываемая ВМ в Яндекс.Облаке с экономной конфигурацией:

| Параметр | Значение |
|---|---|
| Имя | `netology_test_server` |
| Зона | `ru-central1-a` |
| Платформа | Intel Ice Lake (standard-v3) |
| Прерываемая | ✅ Да |
| vCPU / RAM | 2 / 2 ГБ |
| Доля vCPU | 20% |
| Диск | HDD, 10 ГБ |
| ОС | Debian 11 |
| Публичный IP | `51.250.84.82` (добавлен через CLI) |

### 1.2. Добавление публичного IP

Поскольку при создании ВМ публичный IP не был назначен, он был добавлен через Yandex Cloud CLI:

~~~bash
yc compute instance add-one-to-one-nat \
  --id fhm2mnhe3e243fcadpgr \
  --network-interface-index 0 \
  --nat-ip-version ipv4
~~~

### 1.3. Подключение к виртуальной машине по SSH

Подключение к ВМ осуществлялось через **Yandex Cloud CLI** (`yc`) с использованием SSH-ключа `id_ed25519` и логина `test-netology`, заданного при создании машины.

#### Параметры подключения

| Параметр | Значение | Описание |
|---|---|---|
| `--id` | `fhm2mnhe3e243fcadpgr` | Уникальный идентификатор ВМ в Яндекс.Облаке |
| `--identity-file` | `~/.ssh/id_ed25519` | Путь к приватному SSH-ключу (алгоритм Ed25519) |
| `--login` | `test-netology` | Имя пользователя в ОС виртуальной машины |

#### Команда подключения

~~~bash
yc compute ssh \
  --id fhm2mnhe3e243fcadpgr \
  --identity-file ~/.ssh/id_ed25519 \
  --login test-netology
~~~

#### Результат подключения

~~~
Warning: Permanently added 'compute.fhm2mnhe3e243fcadpgr' (ED25519) to the list of known hosts.
Linux netology-test-server 5.10.0-46-amd64 #1 SMP Debian 5.10.262-1 (2026-07-31) x86_64

test-netology@netology-test-server:~$
~~~

> 💡 **Примечание:** для ВМ без публичного IP-адреса (например, `zabbix_agent_1`) подключение через `yc compute ssh` невозможно — CLI стучится во внутренний адрес и зависает. В таких случаях используется веб-терминал консоли или предварительное добавление публичного IP через `yc compute instance add-one-to-one-nat`.

### 1.4. Исправление репозиториев Debian 11

Debian 11 перешёл в архив, поэтому стандартные ссылки `security.debian.org` возвращают 404. Исправлено заменой на `archive.debian.org`:

~~~bash
sudo sed -i 's|http://security.debian.org/debian-security|http://archive.debian.org/debian-security|g' /etc/apt/sources.list
sudo sed -i 's|deb http://archive.debian.org/ bullseye-security|deb http://archive.debian.org/debian-security bullseye-security|g' /etc/apt/sources.list
echo 'Acquire::Check-Valid-Until "false";' | sudo tee /etc/apt/apt.conf.d/99no-check-valid-until
sudo apt update
~~~

### 1.5. Установка PostgreSQL 13

~~~bash
sudo apt install postgresql postgresql-contrib -y
sudo pg_ctlcluster 13 main start
sudo pg_isready
~~~

### 1.6. Установка Zabbix 6.0 LTS

> **Важно:** для Debian 11 пакеты `zabbix-server-pgsql` и `zabbix-frontend-php` версии 7.0 отсутствуют в официальном репозитории Zabbix. Использована версия **6.0 LTS**, которая официально поддерживает Debian 11 и поддерживается до февраля 2027 года.

~~~bash
wget https://repo.zabbix.com/zabbix/6.0/debian/pool/main/z/zabbix-release/zabbix-release_6.0-4+debian11_all.deb
sudo dpkg -i zabbix-release_6.0-4+debian11_all.deb
sudo apt update
sudo apt install zabbix-server-pgsql zabbix-frontend-php php7.4-pgsql zabbix-apache-conf zabbix-sql-scripts zabbix-agent -y
~~~

### 1.7. Настройка базы данных

~~~bash
sudo -u postgres createuser --pwprompt zabbix
sudo -u postgres createdb -O zabbix zabbix
sudo -u postgres psql -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;" zabbix
sudo -u postgres psql -c "GRANT ALL ON SCHEMA public TO zabbix;" zabbix
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix
~~~

### 1.8. Конфигурация Zabbix Server

В файле `/etc/zabbix/zabbix_server.conf` раскомментированы и заполнены строки:

~~~ini
DBUser=zabbix
DBPassword=test1
~~~

### 1.9. Запуск сервисов

~~~bash
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
~~~

### 1.10. Веб-установщик

Открыт в браузере по адресу `http://51.250.84.82/zabbix`. Пройдены все шаги мастера установки (Welcome → Check → DB connection → Settings → Summary → Install).

Данные для входа:
- **Username:** `Admin`
- **Password:** `zabbix`

### 📸 Скриншоты Задания 1

| № | Описание | Скриншот |
|---|---|---|
| 1 | Статус PostgreSQL (`pg_isready`) | ![pg_isready](screenshots/01_pg_isready.png) |
| 2 | Установка пакетов Zabbix | ![apt_install](screenshots/02_apt_install.png) |
| 3 | Конфиг `zabbix_server.conf` с паролем | ![zabbix_server_conf](screenshots/03_zabbix_server_conf.png) |
| 4 | Статус сервисов (zabbix-server, zabbix-agent, apache2) | ![services_status](screenshots/04_services_status.png) |
| 5 | Страница логина Zabbix | ![login_page](screenshots/05_login_page.png) |
| 6 | Дашборд Global view | ![dashboard](screenshots/06_dashboard.png) |

---

## 📋 Задание 2. Установка Zabbix Agent на два хоста

### 2.1. Первый хост — сам сервер

Агент `zabbix-agent` был установлен вместе с сервером в Задании 1. В веб-интерфейсе Zabbix автоматически создан хост **Zabbix server** с интерфейсом `127.0.0.1:10050` и шаблоном **Linux by Zabbix agent**.

### 2.2. Создание второй ВМ — `zabbix_agent_1`

Вторая прерываемая ВМ создана в той же зоне доступности:

| Параметр | Значение |
|---|---|
| Имя | `zabbix_agent_1` |
| Внутренний IP | `10.128.0.11` |
| Публичный IP | добавлен через CLI для SSH-доступа |
| ОС | Debian 11 |
| Прерываемая | ✅ Да |
| vCPU / RAM | 2 / 2 ГБ |
| Доля vCPU | 20% |
| Диск | HDD, 10 ГБ |

### 2.3. Исправление репозиториев Debian 11

Как и на первой ВМ, стандартные ссылки на `security.debian.org` возвращают 404. Исправлено заменой на `archive.debian.org`:

~~~bash
sudo sed -i 's|http://security.debian.org/debian-security|http://archive.debian.org/debian-security|g' /etc/apt/sources.list
sudo sed -i 's|deb http://archive.debian.org/ bullseye-security|deb http://archive.debian.org/debian-security bullseye-security|g' /etc/apt/sources.list
echo 'Acquire::Check-Valid-Until "false";' | sudo tee /etc/apt/apt.conf.d/99no-check-valid-until
sudo apt clean
sudo apt update
~~~

### 2.4. Установка Zabbix Agent 6.0 LTS

~~~bash
wget https://repo.zabbix.com/zabbix/6.0/debian/pool/main/z/zabbix-release/zabbix-release_6.0-4+debian11_all.deb
sudo dpkg -i zabbix-release_6.0-4+debian11_all.deb
sudo apt update
sudo apt install zabbix-agent -y
~~~

### 2.5. Конфигурация агента

В файле `/etc/zabbix/zabbix_agentd.conf` изменены три ключевых параметра:

~~~ini
Server=10.128.0.5
ServerActive=10.128.0.5
Hostname=zabbix_agent_1
~~~

Где `10.128.0.5` — внутренний IP Zabbix Server. Значение `Hostname` должно **точно совпадать** с именем хоста, создаваемого в веб-интерфейсе Zabbix.

### 2.6. Запуск агента

~~~bash
sudo systemctl restart zabbix-agent
sudo systemctl enable zabbix-agent
~~~

### 2.7. Открытие порта в группе безопасности

Для того чтобы Zabbix Server мог опрашивать агент пассивно, во второй ВМ в группе безопасности добавлено входящее правило:

| Параметр | Значение |
|---|---|
| Протокол | TCP |
| Порт | `10050` |
| Источник | `10.128.0.0/16` (вся подсеть облака) |
| Описание | Zabbix Agent passive checks |

### 2.8. Добавление хоста в веб-интерфейс

В Zabbix → **Configuration → Hosts → Create host**:

| Поле | Значение |
|---|---|
| Host name | `zabbix_agent_1` |
| Visible name | `Agent Host 1` |
| Groups | `Linux servers` |
| Interfaces → Agent | `10.128.0.11:10050` |
| Templates | `Linux by Zabbix agent` |

### 2.9. Результат

Оба хоста отображаются в списке со статусом **ZBX** (зелёный), данные собираются по шаблону **Linux by Zabbix agent**: CPU, память, диск, сетевые интерфейсы.

### 📸 Скриншоты Задания 2

| № | Описание | Скриншот |
|---|---|---|
| 7 | Конфиг `zabbix_agentd.conf` (Server / ServerActive / Hostname) | ![agent_conf](screenshots/07_agent_conf.png) |
| 8 | Лог агента (`connected to 10.128.0.5:10051`) | ![agent_log](screenshots/08_agent_log.png) |
| 9 | Список хостов (оба ZBX зелёные) | ![hosts_list](screenshots/09_hosts_list.png) |
| 10 | Monitoring → Latest data (метрики обоих хостов) | ![latest_data](screenshots/10_latest_data.png) |
---

## ✅ Итог

- Развёрнут Zabbix Server 6.0 LTS на прерываемой ВМ в Яндекс.Облаке
- Настроена связка PostgreSQL + Apache + Zabbix Server
- Установлен и настроен Zabbix Agent на двух хостах
- Оба хоста отображаются в веб-интерфейсе со статусом **ZBX** (доступны)
- Собираются метрики: CPU, память, диск, сетевые интерфейсы

---


