# Блок 3: Управление пакетами, системными сервисами и настройка сети

ФИО студента: Дьяченко Никита Владимирович ИС-25

---

## 1. Управление пакетами

### 1.1. Настройка `/etc/apt/sources.list`

Файл `/etc/apt/sources.list` был отредактирован с помощью `sudo nano /etc/apt/sources.list` для использования официальных репозиториев Debian (`deb.debian.org`, `security.debian.org`) и дополнительного зеркала **Яндекс** (`mirror.yandex.ru`) для ветки `trixie`.

Содержимое `/etc/apt/sources.list`:

![Настройка файла /etc/apt/sources.list с официальными репозиториями и зеркалом Яндекс](3\1_Yandex.png)

После сохранения файла выполнено обновление списка доступных пакетов:

![Обновление списка пакетов командой sudo apt update](3\2_update.png)

---

### 1.2. Установка пакетов (`vim`, `curl`, `net-tools`, `apache2`)

Установка необходимых пакетов выполнена одной командой с флагом `-y` для автоматического подтверждения:

![Установка пакетов vim, curl, net-tools и apache2](3\3_install.png)

---

### 1.3. Bash-скрипт для автоматической установки пакетов

В каталоге `~/bash_script` создан скрипт `install_tools.sh`, который обновляет индекс пакетов и устанавливает `vim`, `curl`, `net-tools` и `apache2`.

Файл `install_tools.sh`:
```bash
#!/bin/bash
apt update
apt install -y vim curl net-tools apache2
```

Создание файла, выдача прав на выполнение и запуск скрипта:

![Создание, выдача прав и запуск скрипта install_tools.sh](3\4_sh_script.png)

---

## 2. Работа с системными сервисами

### 2.1. Настройка автозапуска Apache и SSH

Для автоматического запуска веб-сервера `apache2` и SSH-сервера `ssh` при старте системы использованы команды:

![Включение автозапуска сервисов apache2 и ssh](3\5_apache2_ssh.png)

---

### 2.2. Проверка статуса и управление сервисами через `systemctl`

#### Проверка статуса сервиса `apache2`

```bash
sudo systemctl status apache2
```

![Проверка статуса сервиса apache2](3\6_status_apache2.png)

#### Остановка, запуск и отключение автозапуска сервиса

```bash
sudo systemctl stop apache2
sudo systemctl start apache2
```

![Остановка и запуск сервиса apache2](3\7_stop_start.png)

Главные изменения в `Active`, `Process`, `Main PID` и других параметрах

После `sudo systemctl stop apache2`:

```text
apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: inactive (dead) since Wed 2026-11-25 03:29:11 +07; 3s ago
   Duration: 1min 40.882s
 Invocation: 968b52c9ca06487db82f647fe6aaef37
       Docs: https://httpd.apache.org/docs/2.4/
    Process: 4173 ExecStop=/usr/sbin/apachectl graceful-stop (code=exited, status=0/SUCCESS)
   Main PID: 3537 (code=exited, status=0/SUCCESS)
   Mem peak: 6.7M
        CPU: 114ms
```

После `sudo systemctl start apache2`:

```text
apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-11-25 03:31:20 +07; 2s ago
 Invocation: d5d4e3e5a9c64a33a0b3fb6f069c38d8
       Docs: https://httpd.apache.org/docs/2.4/
    Process: 4468 ExecStart=/usr/sbin/apachectl start (code=exited, status=0/SUCCESS)
   Main PID: 4471 (apache2)
      Tasks: 55 (limit: 4618)
     Memory: 4.9M (peak: 5.4M)
        CPU: 64ms
     CGroup: /system.slice/apache2.service
             ├─4471 /usr/sbin/apache2 -k start
             ├─4473 /usr/sbin/apache2 -k start
             └─4474 /usr/sbin/apache2 -k start
```

После `sudo systemctl disable apache2`:

```text
apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; disabled; preset: enabled)
     Active: active (running) since Wed 2026-11-25 03:31:20 +07; 1min 54s ago
 Invocation: d5d4e3e5a9c64a33a0b3fb6f069c38d8
       Docs: https://httpd.apache.org/docs/2.4/
   Main PID: 4471 (apache2)
      Tasks: 55 (limit: 4618)
     Memory: 4.9M (peak: 5.4M)
        CPU: 73ms
     CGroup: /system.slice/apache2.service
             ├─4471 /usr/sbin/apache2 -k start
             ├─4473 /usr/sbin/apache2 -k start
             └─4474 /usr/sbin/apache2 -k start

Nov 25 03:31:20 DebianZGU systemd[1]: Starting apache2.service - The Apache HTTP Server...
Nov 25 03:31:20 DebianZGU systemd[1]: Started apache2.service - The Apache HTTP Server.
```

**Примечание: после проверки команды `disable` автозапуск включили снова командой `sudo systemctl enable apache2`.**

---

### 2.3. Настройка ежедневного перезапуска Apache через `cron`

Для настройки периодической задачи от имени суперпользователя открыта таблица `crontab`:

```bash
sudo crontab -e
```

В конец файла добавлена строка для ежедневного перезапуска `apache2` в **03:00**:

![Добавление задачи в crontab для ежедневного перезапуска Apache](3\8_cron.png)

Проверить список активных задач планировщика можно командой `sudo crontab -l`.

---

## 3. Конфигурация сети

### 3.1. Анализ текущих параметров и настройка `/etc/network/interfaces`

Перед настройкой статического адреса проверены сетевые интерфейсы и таблица маршрутизации командами `ip a` и `ip r`. Изначально интерфейс `enp0s3` получал динамический адрес `10.0.2.15/24` по DHCP со шлюзом по умолчанию `10.0.2.2`.

![Просмотр сетевых интерфейсов командой ip a](3\9_ip_adress.png)

В файле `/etc/network/interfaces` для интерфейса `enp0s3` настроена статическая IP-адресация (`10.0.2.50`):

![lab3_l](3\9_etc.png)

Основные директивы `/etc/network/interfaces`:
- `auto` - автоматический запуск интерфейса при загрузке системы или подключении линка;
- `iface enp0s3 inet static` - указание статической конфигурации IPv4 для интерфейса `enp0s3`;
- `address` - статический IP-адрес хоста (`10.0.2.50`);
- `netmask` - маска подсети (`255.255.255.0`);
- `gateway` - адрес шлюза по умолчанию (`10.0.2.2`);
- `dns-nameservers` - адреса DNS-серверов.

Применение сетевых настроек `sudo systemctl restart networking`.

---

### 3.2. Проверка сетевой конфигурации (`ifconfig`, `ip`, `ping`)

1. **`ifconfig`** - подтверждает, что на интерфейсе `enp0s3` установлен статический адрес `10.0.2.50` с маской `255.255.255.0` и широковещательным адресом `10.0.2.255`:

```bash
ifconfig
```

![Проверка статического IP-адреса командой ifconfig](3\10_ifconfig.png)

!!!! 2. **`ip r`** - отображение таблицы маршрутизации (маршрут по умолчанию через `10.0.2.2` на интерфейсе `enp0s3`):

```bash
ip r
```

![Просмотр таблицы маршрутизации командой ip r](3\10_ip.png)

3. **`ping`** - проверка связности с внешним узлом `8.8.8.8` (4 контрольных пакета доставлены без потерь, `ttl=106`, `time=105 ms`):

```bash
ping -c 4 8.8.8.8
```

![Проверка доступности сети командой ping -c 4 8.8.8.8](3\10_ping.png)

---

## 4. Диагностика сетевых проблем

### 4.1. Назначение команд и примеры использования

#### 1) `traceroute`
**Назначение:** отслеживает маршрут следования пакетов до целевого узла через промежуточные маршрутизаторы, показывая задержки на каждом шаге (помогает локализовать обрыв связи или узел с высокой задержкой).

Результат выполнения `traceroute 8.8.8.8`:

![Трассировка маршрута командой traceroute 8.8.8.8](3\11_traceroute.png)

---

#### 2) `netstat`
**Назначение:** классическая утилита из пакета `net-tools` для просмотра активных сетевых соединений, открытых портов и таблиц маршрутизации.

Результат выполнения `netstat` (видны активные SSH-сессии `DebianZGU:ssh` <-> `_gateway` в состоянии `ESTABLISHED` и системные UNIX-сокеты):

![Просмотр активных соединений командой netstat](3\11_netstat.png)

---

#### 3) `ss`
**Назначение:** современная и более быстрая замена `netstat`, получающая информацию о сокетах напрямую из ядра Linux.
Результат выполнения `ss`:

![Просмотр сокетов командой ss](3\11_ss.png)

## Вывод

В ходе лабораторной работы освоены базовые навыки администрирования Debian: настроены репозитории в `/etc/apt/sources.list`, выполнена ручная и автоматическая (через bash-скрипт) установка пакетов (`vim`, `curl`, `net-tools`, `apache2`). Изучено управление системными службами через `systemctl` и планирование задач в `cron` на примере веб-сервера `apache2`. Настроена статическая IP-адресация (10.0.2.50) в `/etc/network/interfaces`, а корректность работы и диагностика сети проверены с помощью утилит `ifconfig`, `ip`, `ping`, `traceroute`, `netstat` и `ss`.