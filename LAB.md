# Тестовая среда для изучения Ansible

Всё железо: VMware Workstation Pro 25H2u1, Intel Core i9-14900HX, 64 ГБ RAM, 500 ГБ свободного места,
дистрибутив `debian-12.12.0-amd64-DVD-1.iso`.

## 0. Что проверить в PowerShell до начала работы

Все команды ниже выполняются на Windows-хосте в PowerShell. Они показывают, что реально
настроено в VMware и на сетевых адаптерах хоста. Выполните их до установки виртуалок и
сохраните вывод: позже с ним можно сравнить результат после настройки.

### 0.1. Сетевые адаптеры хоста

```powershell
Get-NetAdapter | Sort-Object Name |
  Format-Table Name, InterfaceDescription, Status, MacAddress -AutoSize
```

В списке должны быть два адаптера VMware:
- `VMware Network Adapter VMnet1` — Host-Only, статус `Up`;
- `VMware Network Adapter VMnet8` — NAT, статус `Up`.

Если их нет или статус `Disconnected`, значит в Virtual Network Editor не включён
**Connect a host virtual adapter to this network** (разделы 2.2–2.3).

### 0.2. Адреса и маски

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
  Sort-Object InterfaceAlias |
  Format-Table InterfaceAlias, IPAddress, PrefixLength -AutoSize
```

Ожидается:
- на `VMware Network Adapter VMnet1` — `192.168.56.1/24`;
- на `VMware Network Adapter VMnet8` — адрес из подсети NAT, например `192.168.x.1/24`.

Если VMnet1 имеет другой адрес или его нет, исправьте по разделу 2.3.

Альтернатива, если удобнее смотреть всё сразу:

```powershell
ipconfig /all
```

### 0.3. Маршруты

```powershell
Get-NetRoute -AddressFamily IPv4 |
  Sort-Object DestinationPrefix |
  Format-Table DestinationPrefix, NextHop, InterfaceAlias -AutoSize
```

Смотрите строку `0.0.0.0/0` (маршрут по умолчанию): он должен идти через физический
адаптер или `VMware Network Adapter VMnet8`, но не через VMnet1.

### 0.4. Службы VMware

```powershell
Get-Service -Name "VMnetDHCP", "VMware NAT Service" |
  Format-Table Name, Status, StartType -AutoSize
```

Обе службы должны быть `Running`. Если `Stopped`, запустите PowerShell от администратора:

```powershell
Start-Service "VMnetDHCP"
Start-Service "VMware NAT Service"
```

### 0.5. Фактические параметры сетей VMware

Эти файлы создаёт VMware; в них записаны подсеть, диапазон DHCP и шлюз NAT:

```powershell
Get-Content "C:\ProgramData\VMware\vmnetdhcp.conf"
Get-Content "C:\ProgramData\VMware\vmnetnat.conf"
```

Что смотреть:
- в `vmnetdhcp.conf` — блок `subnet 192.168.56.0 netmask 255.255.255.0` для VMnet1
  (при выключенном DHCP на VMnet1 блока быть не должно) и блок NAT-подсети с `range`
  и `option routers`;
- в `vmnetnat.conf` — строку `ip = ...` в секции `[host]`: это адрес шлюза NAT
  (обычно `192.168.x.2`).

Если файлы недоступны, откройте PowerShell от администратора.

### 0.6. Проверка связи с хост-адаптером

```powershell
Test-Connection -Count 2 192.168.56.1
```

Если пинг не проходит, это ещё не значит, что Host-Only сеть сломана: Windows Defender
Firewall по умолчанию блокирует входящий ICMP на адаптерах VMware. Проверьте сеть по TCP
(после установки Debian и `openssh-server`):

```powershell
Test-NetConnection 192.168.56.10 -Port 22
```

`TcpTestSucceeded : True` подтверждает, что сеть работает. Если нужен и ICMP, разрешите
его правилом (PowerShell от администратора):

```powershell
New-NetFirewallRule -DisplayName "VMnet1 ICMPv4" -Direction Inbound -Protocol ICMPv4 `
  -IcmpType 8 -Action Allow -InterfaceAlias "VMware Network Adapter VMnet1"
```

Связь между виртуалками проверяется отдельно в разделе 2.6 — она от firewall хоста
не зависит и является основной проверкой для Ansible.

## 1. Сколько виртуалок и зачем

| Имя     | Роль                | CPU | RAM  | Диск |
|---------|---------------------|-----|------|------|
| control | узел управления (здесь Ansible) | 2 | 2 ГБ | 20 ГБ |
| node1   | web: два .NET Core MVC + nginx | 2 | 2 ГБ | 20 ГБ |
| node2   | db: PostgreSQL для двух приложений | 1 | 2 ГБ | 30 ГБ |
| node3   | узел для восстановления бэкапов и отладки | 1 | 1 ГБ | 20 ГБ |

Итого ~8 ГБ RAM и ~90 ГБ диска — на вашем железе запас огромный.
Можно спокойно добавить ещё виртуалок (например, для кластера PostgreSQL).

Один Debian DVD-1 ISO хватает на все 4 машины — ставим по очереди с одного образа.

## 1.1 Целевая архитектура

Разворачиваем реальное окружение: PostgreSQL + два готовых веб-приложения .NET Core MVC (`app1`, `app2`).

| Компонент | Где | Порт | Назначение |
|-----------|-----|------|------------|
| nginx | node1 | 80 | единая точка входа, reverse proxy к обоим приложениям |
| app1 (.NET MVC) | node1 | 5001 | Kestrel, systemd unit `app1.service` |
| app2 (.NET MVC) | node1 | 5002 | Kestrel, systemd unit `app2.service` |
| PostgreSQL | node2 | 5432 | две базы: `app1_db`, `app2_db` |

Маршрутизация nginx по пути:
- `http://192.168.56.11/app1/` → `http://127.0.0.1:5001/`;
- `http://192.168.56.11/app2/` → `http://127.0.0.1:5002/`.

Схема доступа к базам:

| Приложение | База | Пользователь БД | Права |
|------------|------|------------------|-------|
| app1 | app1_db | app1_user | только своя база |
| app2 | app2_db | app2_user | только своя база |

Правила:
- PostgreSQL слушает только `127.0.0.1` и `192.168.56.12`; в `pg_hba.conf` разрешён вход по паролю (`scram-sha-256`) только с адреса node1 (`192.168.56.11/32`) и только к своей базе.
- Доступ к PostgreSQL с хоста и с других машин закрыт; проверяем это явно.
- node3 используется для проверки восстановления бэкапов и как «чужой» узел при проверке прав.
- Пароли БД хранятся в Ansible Vault; строки подключения попадают на сервер только через шаблон `appsettings.Production.json`.
- Для MVC нужен **ASP.NET Core Runtime** из официального репозитория Microsoft для Debian 12. Пакет выбираем по `TargetFramework` приложений: например, для `net8.0` — `aspnetcore-runtime-8.0`. SDK на сервер не ставим.
- Приложения получаем как готовые артефакты `dotnet publish`; сборка на сервере не требуется.

## 2. Сеть

> **Порядок работ.** Разделы 2.2–2.4 (Virtual Network Editor и адаптеры ВМ) выполняются
> до установки Debian. Статические адреса внутри Debian (2.5) настраиваются после
> установки — раздел 3. Если начать с 2.5 на машине без Debian, настраивать нечего.

На каждой виртуалке два адаптера:
- **NAT (VMnet8)** — доступ в интернет для установки пакетов;
- **Host-Only (VMnet1)** — постоянные адреса управляющей сети; весь Ansible-трафик идёт только через неё.

Так не придётся менять схему сети после установки, а управляющие адреса не будут зависеть от DHCP NAT.

### 2.1. План адресации

| Узел | Host-Only (VMnet1) | NAT (VMnet8) |
|------|--------------------|--------------|
| Windows-хост | 192.168.56.1 | выдаётся DHCP VMware |
| control | 192.168.56.10 | DHCP |
| node1 | 192.168.56.11 | DHCP |
| node2 | 192.168.56.12 | DHCP |
| node3 | 192.168.56.13 | DHCP |

- Подсеть управления: `192.168.56.0/24`.
- Шлюз и DNS для Host-Only не задаём: маршрут по умолчанию и интернет должны идти через NAT-адаптер.
- Если VMnet1 на хосте уже использует другую подсеть, задайте в Virtual Network Editor именно `192.168.56.0` или согласованно замените адреса во всех файлах репозитория.

### 2.2. Настройка VMnet8 (NAT) в VMware Workstation Pro 25H2u1

1. Открыть **Edit → Virtual Network Editor**.
2. Нажать **Change Settings** (нужны права администратора Windows).
3. Выбрать в списке **VMnet8**.
4. Включить **NAT mode**, поставить галочки **Connect a host virtual adapter to this network** и **Use local DHCP service to distribute IP addresses to VMs**.
5. Записать подсеть NAT (по умолчанию `192.168.x.0/24`) и нажать **NAT Settings…**. Убедиться, что шлюз NAT включён. Менять подсеть не нужно.
6. Нажать **Apply → OK**.

Проверка на хосте (PowerShell от администратора):

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Where-Object InterfaceAlias -like "VMware Network Adapter VMnet8*"
```

Должен быть адрес из подсети NAT на адаптере `VMware Network Adapter VMnet8`.

### 2.3. Настройка VMnet1 (Host-Only)

1. В том же **Virtual Network Editor** выбрать **VMnet1**.
2. Включить **Host-only**.
3. Поставить галочку **Connect a host virtual adapter to this network**.
4. Снять галочку **Use local DHCP service to distribute IP addresses to VMs**: адреса узлов задаём статически, DHCP здесь только мешает.
5. В поле **Subnet IP** указать `192.168.56.0`, в **Subnet mask** — `255.255.255.0`.
6. Нажать **Apply → OK**.

Проверка на хосте:

```powershell
Get-NetIPAddress -AddressFamily IPv4 -InterfaceAlias "VMware Network Adapter VMnet1"
```

Ожидается адрес `192.168.56.1` с префиксом `/24`. Если адрес другой, исправить его в свойствах адаптера:

```powershell
New-NetIPAddress -InterfaceAlias "VMware Network Adapter VMnet1" -IPAddress 192.168.56.1 -PrefixLength 24
```

Если команда сообщает, что адрес уже существует, сначала удалить старый:

```powershell
Remove-NetIPAddress -InterfaceAlias "VMware Network Adapter VMnet1" -IPAddress <старый_адрес> -Confirm:$false
```

### 2.4. Адаптеры внутри каждой виртуалки

Для **каждой** из четырёх ВМ (control, node1, node2, node3):

1. Выключить ВМ (не suspend, а полное выключение).
2. **VM → Settings → Hardware → Add… → Network Adapter → Finish**.
3. Первый адаптер: **Custom → VMnet8**.
4. Второй адаптер: **Custom → VMnet1**.
5. Для обоих адаптеров включить **Connect at power on**.
6. Нажать **OK** и включить ВМ.

Итог: у каждой ВМ два интерфейса — `VMnet8` (NAT, интернет) и `VMnet1` (Host-Only, управление). Порядок адаптеров в списке не важен, важны имена сетей.

После установки Debian проверить, что оба адаптера видны в системе:

```bash
ip -br link
```

Кроме `lo` должно быть два интерфейса в состоянии `UP`. Если один из них `DOWN` или
отсутствует, проверьте в настройках ВМ, что адаптер добавлен и у него включён
**Connect at power on**.

### 2.5. Статические адреса Host-Only в Debian 12

#### 2.5.1. Определить имена интерфейсов

На каждой ВМ:

```bash
ip -br link
ip -br addr
```

- Интерфейс, у которого есть адрес из NAT-подсети (`192.168.x.x`), — это VMnet8.
- Второй интерфейс без адреса — VMnet1 (Host-Only).

Обычно это `ens33` и `ens37`, но бывает `ens160`/`ens192`/`ens224`/`enp0s3`/`enp0s8` —
ориентируйтесь на фактический вывод и подставляйте своё имя.

Если виден только один интерфейс (кроме `lo`), второй адаптер не добавлен в ВМ или у него
снят **Connect at power on** — вернитесь к разделу 2.4. Если адреса есть у обоих
интерфейсов, на VMnet1 не выключен DHCP — вернитесь к разделу 2.3.

Пример: VMnet8 — `ens33`, VMnet1 — `ens37`.

#### 2.5.2. Проверить текущую конфигурацию

```bash
cat /etc/network/interfaces
ls -l /etc/network/interfaces.d/
grep -rn "iface" /etc/network/interfaces /etc/network/interfaces.d/
```

Требования:
- в `/etc/network/interfaces` должна быть строка `source /etc/network/interfaces.d/*`
  (или `source-directory /etc/network/interfaces.d`). Если её нет — добавьте:
  ```bash
  echo 'source /etc/network/interfaces.d/*' | sudo tee -a /etc/network/interfaces
  ```
- для Host-Only интерфейса (`ens37`) не должно быть второго блока `iface ens37 ...`
  ни в `/etc/network/interfaces`, ни в `interfaces.d/`. Если установщик Debian уже
  прописал там `iface ens37 inet dhcp`, удалите или закомментируйте этот блок, иначе
  получится дубль и `ifup` не применит статический адрес.

#### 2.5.3. Создать файл статического адреса

На **control**:

```bash
sudo tee /etc/network/interfaces.d/host-only >/dev/null <<'EOF'
auto ens37
iface ens37 inet static
    address 192.168.56.10/24
EOF
sudo chown root:root /etc/network/interfaces.d/host-only
sudo chmod 644 /etc/network/interfaces.d/host-only
```

На **node1** — `address 192.168.56.11/24`, на **node2** — `.12`, на **node3** — `.13`.
Имя интерфейса подставить своё.

Права `644 root:root` обязательны: ifupdown игнорирует файлы, доступные на запись группе
или остальным.

#### 2.5.4. Применить и проверить

```bash
sudo ifquery ens37          # покажет, как ifupdown разобрал конфигурацию
sudo ifup ens37
ip -br addr show ens37
ip route
ping -c 3 192.168.56.11     # с control; на других ВМ — на control .10
ping -c 3 deb.debian.org
```

`ifup` поднимает только нужный интерфейс и не рвёт SSH. Команда
`sudo systemctl restart networking` перезапускает все интерфейсы и обрывает текущую
SSH-сессию — если используете её, выполняйте из консоли VMware.

`ifup: interface ens37 already configured` — не ошибка: интерфейс уже был поднят.

Ожидается:
- на `ens37` адрес `192.168.56.1X/24`;
- `default via 192.168.x.2 dev ens33` — маршрут по умолчанию через NAT-адаптер
  (шлюз обычно `.2`; точное значение сверьте с `ip route` и `vmnetnat.conf` из раздела 0.5);
- пинг между виртуалками по адресам `192.168.56.1X` проходит;
- пинг `deb.debian.org` проходит.

Пинг `192.168.56.1` (Windows-хост) может не проходить из-за Windows Defender Firewall —
это не признак ошибки настройки, см. раздел 0.6.

#### 2.5.5. Если адрес не появился

| Симптом | Причина | Что сделать |
|---------|---------|-------------|
| `ifup: unknown interface ens37` | нет блока `iface ens37` или не подключён `interfaces.d` | проверить `grep`, добавить `source /etc/network/interfaces.d/*` |
| `ifup: Cannot find device "ens37"` | неверное имя интерфейса | взять имя из `ip -br link` |
| `RTNETLINK answers: File exists` | адрес уже назначен (DHCP или дубль `iface`) | `ip -br addr show ens37`, убрать дубль блока `iface` |
| `ifup` без ошибок, адреса нет | файл проигнорирован из-за прав или интерфейсом управляет NetworkManager | `ls -l /etc/network/interfaces.d/`, `systemctl status NetworkManager` |
| адрес есть, пинг `192.168.56.1` не идёт | Windows Defender Firewall блокирует ICMP | раздел 0.6; связь между ВМ проверить по 2.6 |
| нет интернета, `Network is unreachable` | нет маршрута по умолчанию через NAT | `ip route`, адаптер VMnet8 |

Для разбора смотрите журнал:

```bash
sudo journalctl -u networking -n 50 --no-pager
```

Если Debian при установке уже настроил оба интерфейса через `/etc/network/interfaces`,
файл `interfaces.d/host-only` должен переопределять только Host-Only интерфейс.
Не дублировать один и тот же `iface` в двух файлах.

### 2.6. Проверка сети между всеми узлами

С **control**:

```bash
for ip in 192.168.56.11 192.168.56.12 192.168.56.13; do ping -c 2 "$ip"; done
```

Ожидается 0% потерь до каждого адреса. Это основная проверка Host-Only сети для Ansible:
трафик идёт напрямую между виртуалками и не зависит от firewall Windows-хоста.

С **Windows-хоста** (PowerShell):

```powershell
Test-NetConnection 192.168.56.10 -Port 22
Test-NetConnection 192.168.56.11 -Port 22
Test-NetConnection 192.168.56.12 -Port 22
Test-NetConnection 192.168.56.13 -Port 22
```

Все проверки должны вернуть `TcpTestSucceeded : True`.

Проверка маршрута SSH с хоста:

```powershell
ssh ansible@192.168.56.10
```

### 2.7. Что проверять после появления приложений и БД

С хоста:

```powershell
Test-NetConnection 192.168.56.11 -Port 80    # nginx на node1
Test-NetConnection 192.168.56.12 -Port 5432  # PostgreSQL на node2
```

Ожидается: порт `80` на node1 открыт. Порт `5432` на node2 может отвечать на уровне TCP,
потому что PostgreSQL слушает адрес `192.168.56.12` в подсети `192.168.56.0/24`, куда
входит и Windows-хост. Запрет доступа выполняется не на уровне порта, а в `pg_hba.conf`:
для `192.168.56.1` там нет правила, поэтому подключение отклоняется при аутентификации.

`Test-NetConnection` проверяет только доступность порта. Реальный запрет подключения
проверяется `psql` с node3 (этап 4.3 плана):

```bash
psql -h 192.168.56.12 -U app1_user -d app1_db
```

Должен быть отказ. Если порт `5432` не отвечает вовсе — проверьте `listen_addresses`
и `ss -lntp` на node2.

### 2.8. Типовые ошибки

| Симптом | Причина | Что проверить |
|---------|---------|----------------|
| Нет интернета в ВМ | Нет адаптера VMnet8 или он отключён | `ip -br link`, настройки ВМ, `ip route` |
| `192.168.56.1` не пингуется с ВМ | Windows Defender Firewall блокирует ICMP или VMnet1 в другой подсети | `Get-NetIPAddress`, раздел 0.6 |
| ВМ не пингуется с хоста | Host-Only интерфейс не поднят или неверный адрес | `ip -br addr`, файл `interfaces.d/host-only` |
| Два адреса на одном интерфейсе | DHCP VMnet1 не отключён или дубль `iface` | Virtual Network Editor, `grep -r iface /etc/network/interfaces*` |
| Маршрут по умолчанию через Host-Only | Указан `gateway` в файле Host-Only | Убрать `gateway`, оставить только `address` |
| `Network is unreachable` при apt | Нет маршрута по умолчанию | `ip route`, адаптер VMnet8 |
| `ifup: unknown interface` | Нет блока `iface` или не подключён `interfaces.d` | раздел 2.5.2, `grep -rn iface /etc/network/interfaces*` |
| `ifup` без ошибок, адреса нет | Файл с правами шире `644` или интерфейсом управляет NetworkManager | `ls -l /etc/network/interfaces.d/`, `systemctl status NetworkManager` |
| SSH с хоста не подключается | Не установлен `openssh-server` или порт 22 закрыт | `systemctl status ssh`, `ss -lntp` |

Если меняли подсеть VMnet1, поменяйте адреса синхронно в `LAB.md`, `/etc/hosts`, `inventory.ini` и во всех плейбуках.

## 3. Что ставить

### 3.1. Учётная запись `ansible` на всех узлах

Виртуалки уже установлены. На каждой из четырёх машин есть пользователь, созданный
при установке (`controluser`, `node1user`, `node2user`, `node3user`), и `root`.
Эти учётные записи **не удаляем и не переименовываем**.

Для Ansible создаётся отдельная учётная запись `ansible` — на всех четырёх машинах,
включая control. Выполнять от `root` на каждой ВМ.

**Все команды лабораторной неинтерактивные.** Ни одна из них не должна ждать ввода:
ввод пароля или подтверждения ломает воспроизводимость и приводит к ошибкам.

```bash
apt update
apt install -y sudo openssl
useradd -m -s /bin/bash -G sudo -p "$(openssl passwd -6 'toor')" ansible
echo 'ansible ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/ansible
chmod 440 /etc/sudoers.d/ansible
```

Пароль `ansible` — `toor`, как и у остальных учётных записей стенда (`vm.md`).
Хэш создаётся `openssl passwd -6` (SHA-512), поэтому `useradd` не запрашивает пароль
и не требует ввода.

Проверка на каждой ВМ (неинтерактивная):

```bash
id ansible
passwd -S ansible
sudo -l -U ansible
```

Ожидается:
- в выводе `id` есть группа `sudo` (например, `27(sudo)`);
- `passwd -S` показывает `ansible P ...` (`P` — пароль установлен);
- `sudo -l -U ansible` показывает строку `(ALL) NOPASSWD: ALL`.

Если `id` не показывает группу `sudo`, повторите `usermod -aG sudo ansible` и проверьте
`id ansible`. Если `sudo -l -U ansible` не показывает `NOPASSWD`, проверьте
`ls -l /etc/sudoers.d/ansible` — права должны быть `440 root:root`.

Проверки в разделе 4 используют `become`; благодаря `NOPASSWD` в `/etc/sudoers.d/ansible`
пароль не запрашивается.

### 3.2. Пакеты

На **node1, node2, node3** от `root`:

```bash
apt update
apt install -y python3
```

На **control** от `root`:

```bash
apt update
apt install -y ansible git python3 sshpass
```

Проверить на control: `ansible --version`, `git --version`.
Ansible есть в штатном репозитории Debian 12 (2.14.x) — для этого курса достаточно.
На **node1–node3** Ansible не нужен: управление выполняется по SSH.

### 3.3. Справочно: параметры установки Debian
При установке Debian:
- отключить всё лишнее (Desktop Environment не нужен), оставить `SSH server` + `standard system utilities`;
- пароль root не задаём; создаём обычного пользователя `ansible`.

Если ставите ВМ заново, можно сразу создать пользователя `ansible` и не выполнять 3.1.
На текущем стенде учётная запись `ansible` создаётся по разделу 3.1.

### На хост (Windows)
Не требуется ничего, кроме:
- VMware Workstation (уже есть);
- удобнее всего управлять виртуалками по SSH из Windows Terminal / PowerShell:
  `ssh ansible@192.168.56.10`

## 4. Первичная настройка (один раз)

Все действия ниже выполняются пользователем `ansible` на control.

1. Создать отдельный SSH-ключ для учебного стенда без passphrase, чтобы дальше не было
   интерактивного ввода:
   ```
   ssh-keygen -t ed25519 -N '' -f ~/.ssh/id_ed25519_ansible_lab
   ```
2. Скопировать ключ на узлы одной неинтерактивной командой (`sshpass` установлен в 3.2):
   ```
   for ip in 192.168.56.11 192.168.56.12 192.168.56.13; do
     sshpass -p 'toor' ssh-copy-id -o StrictHostKeyChecking=no \
       -i ~/.ssh/id_ed25519_ansible_lab.pub "ansible@$ip"
   done
   ```
   `StrictHostKeyChecking=no` убирает вопрос о fingerprint нового хоста.
3. Проверить вход без пароля (ключ и `BatchMode` исключают любой запрос ввода):
   ```
   ssh -i ~/.ssh/id_ed25519_ansible_lab -o BatchMode=yes ansible@192.168.56.11 hostname
   ```
   Повторить для `.12` и `.13`. Ожидается имя узла без запроса пароля.
4. В `/etc/hosts` на control добавить:
   ```
   192.168.56.10 control
   192.168.56.11 node1
   192.168.56.12 node2
   192.168.56.13 node3
   ```
5. Создать в `/home/ansible/ansible` файл `inventory.ini`:
   ```
   [web]
   node1 ansible_host=192.168.56.11

   [db]
   node2 ansible_host=192.168.56.12

   [lab]
   node3 ansible_host=192.168.56.13

   [all:vars]
   ansible_user=ansible
   ansible_python_interpreter=/usr/bin/python3
   ansible_ssh_private_key_file=/home/ansible/.ssh/id_ed25519_ansible_lab
   ```
6. Проверить доступ и privilege escalation:
   ```
   ansible all -i inventory.ini -m ping
   ansible all -i inventory.ini -b -m command -a "id -u"
   ```
   Ожидание: все узлы отвечают `pong`, вторая команда выводит `0`.
   Пароль не запрашивается: `become` работает через `NOPASSWD` из раздела 3.1.

## 5. Снапшоты и проверка стенда

1. После всех проверок выше сделать снапшоты VMware с именем `clean-debian-ansible`.
2. В репозитории на control сохранить `inventory.ini` и последующие плейбуки. Снапшот VMware не заменяет git.
3. Убедиться, что стенд восстанавливается:
   - откатить node3 на `clean-debian-ansible`;
   - запустить `ansible node3 -i inventory.ini -m ping`;
   - получить `pong`.

Дальнейшие эксперименты проводим после снапшота: вместо переустановки откатываем узлы и повторно применяем плейбук.
