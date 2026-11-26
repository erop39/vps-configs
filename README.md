# 🛰️ VPS Configs — Ubuntu Server Homelab

> Повторяемый чек-лист развёртывания VPS: системные обновления, мониторинг **Netronome + Beszel**, тесты **iperf3**, **3X-UI / Xray**, **BBR**, firewall, Fail2ban и SSH по ключам.

**Обновлено:** 26.11.2026 · **Система:** Ubuntu Server 24.04 / 26.04 LTS · **Подход:** native systemd без обязательного Docker.

> [!IMPORTANT]
> Это руководство **для Ubuntu**. На AlmaLinux команды `apt` / `ufw` неприменимы. Сначала настройте вход по SSH-ключу, проверьте его во **второй сессии**, и только затем отключайте пароли. Не закрывайте действующую SSH-сессию до окончания проверки firewall.

## 📚 Содержание

1. [Проверка VPS](#1--проверка-vps)
2. [APT и автоматические обновления](#2--apt-и-автоматические-обновления)
3. [SSH-ключи и отдельный пользователь](#3--ssh-ключи-и-отдельный-пользователь)
4. [Firewall UFW](#4--firewall-ufw)
5. [Netronome Agent и автообновление](#5--netronome-agent)
6. [Beszel Agent и автообновление](#6--beszel-agent)
7. [iperf3 с systemd](#7--iperf3-server)
8. [3X-UI, Xray и BBR](#8--3x-ui--xray--bbr)
9. [Fail2ban](#9--fail2ban)
10. [Отключение паролей SSH](#10--отключаем-пароли-ssh)
11. [SSH со второго компьютера](#11--ssh-со-второго-компьютера)
12. [Проверка портов и итоговый аудит](#12--проверка-портов-и-аудит)
13. [Обслуживание и восстановление](#13--обслуживание)

## 1. 🔎 Проверка VPS

Подключение с Windows PowerShell (замените IP и пользователя):

```powershell
$VPS = "203.0.113.10"
$SSH_PORT = 22
$SSH_USER = "ubuntu"
ssh -p $SSH_PORT "$SSH_USER@$VPS"
```

На сервере:

```bash
cat /etc/os-release
uname -r
ip -br a
ip route
free -h
df -h /
sudo ss -tulpen
systemctl --failed
```

### План портов

| Сервис | Порт | Доступ |
|---|---|---|
| SSH | TCP 22 либо свой | Административные IP / Tailscale |
| Netronome Agent | TCP 8200 | Только Hub/NAS |
| Beszel Agent | TCP 45876 | Только Hub/NAS |
| iperf3 | TCP 5201 | Только тестовые клиенты, если возможно |
| 3X-UI panel | Фактический порт панели | Только SSH-туннель/VPN |
| Xray inbound | Настроенные TCP/UDP | Только необходимые протоколы |
| Let's Encrypt HTTP-01 | TCP 80 | На время выпуска/обновления сертификата |

Публичный firewall провайдера и локальный UFW проверяются **по отдельности**.

## 2. 📦 APT и автоматические обновления

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl ca-certificates git jq ufw fail2ban \
  vnstat iproute2 iputils-ping dnsutils mtr-tiny \
  unattended-upgrades apt-listchanges
```

Включаем автоматические обновления, **без неожиданной автоматической перезагрузки**:

```bash
sudo tee /etc/apt/apt.conf.d/20auto-upgrades >/dev/null <<'EOF'
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
EOF

sudo tee /etc/apt/apt.conf.d/52-vps-reboot-policy >/dev/null <<'EOF'
Unattended-Upgrade::Automatic-Reboot "false";
EOF

sudo systemctl enable --now apt-daily.timer apt-daily-upgrade.timer
systemctl list-timers 'apt-daily*'
sudo unattended-upgrade --dry-run --debug
```

> [!NOTE]
> `unattended-upgrades` обновляет пакеты из разрешённых APT-репозиториев. Оно **не обновляет** отдельно скачанные бинарники Netronome/Beszel/3X-UI. Для них предусмотрены отдельные механизмы.

## 3. 🔑 SSH-ключи и отдельный пользователь

На VPS:

```bash
sudo adduser operator
sudo usermod -aG sudo operator
id operator
```

На **локальном Windows ПК**:

```powershell
ssh-keygen -t ed25519 -a 100 -f "$env:USERPROFILE\.ssh\vps_operator_ed25519" -C "vps-main-pc"
Get-Content "$env:USERPROFILE\.ssh\vps_operator_ed25519.pub"
```

Скопируйте **публичную** строку `ssh-ed25519 ...`; приватный файл без суффикса `.pub` никуда не передавайте. На VPS:

```bash
sudo install -d -m 700 -o operator -g operator /home/operator/.ssh
sudo nano /home/operator/.ssh/authorized_keys
sudo chown operator:operator /home/operator/.ssh/authorized_keys
sudo chmod 600 /home/operator/.ssh/authorized_keys
```

В **новом** окне PowerShell:

```powershell
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no `
  -i "$env:USERPROFILE\.ssh\vps_operator_ed25519" `
  -p 22 operator@203.0.113.10
```

Проверьте `sudo -v` после входа. Старую сессию пока не закрывайте.

## 4. 🧱 Firewall UFW

**Не включайте UFW до разрешения фактического SSH-порта.**

```bash
SSH_PORT=22 # Изменить, если SSH использует другой порт
sudo ufw allow "${SSH_PORT}/tcp" comment 'SSH'
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status numbered verbose
```

iperf3: выберите **один** вариант.

```bash
# A. Открытый тестовый порт
sudo ufw allow 5201/tcp comment 'iperf3'

# B. Вместо A: только доверенный публичный IP
# sudo ufw allow from 198.51.100.20 to any port 5201 proto tcp
```

Для агентов используйте IP источника, который **реально видит VPS**, либо Tailscale:

```bash
# Пример правил для уже настроенной сети Tailscale
# sudo ufw allow in on tailscale0 to any port 8200 proto tcp
# sudo ufw allow in on tailscale0 to any port 45876 proto tcp

# Пример ограничения по публичному IP мониторинга
# sudo ufw allow from 198.51.100.20 to any port 8200 proto tcp
# sudo ufw allow from 198.51.100.20 to any port 45876 proto tcp
```

Панель 3X-UI не выставлять публично; Xray inbound открывать **только после** выбора его конкретного порта.

## 5. 📡 Netronome Agent

Netronome Hub размещён на NAS; на VPS нужен Agent. Установщик поддерживает таймер автообновления.

```bash
sudo systemctl enable --now vnstat
ip -br link
vnstat --iflist

curl -fsSL https://netrono.me/install-agent -o /tmp/netronome-install-agent.sh
less /tmp/netronome-install-agent.sh
sudo bash /tmp/netronome-install-agent.sh
```

В мастере выберите внешний интерфейс, порт `8200`, **API key = Yes**, **auto-update = Yes**. Сохраните ключ в менеджере паролей.

Проверка:

```bash
sudo systemctl status netronome-agent --no-pager
sudo systemctl status netronome-agent-update.timer --no-pager
systemctl list-timers --all | grep -i netronome
sudo ss -lntp | grep ':8200'
sudo journalctl -u netronome-agent -n 40 --no-pager
```

В Netronome Hub: **Agents → Add Agent**, адрес `http://<доступный-IP-VPS>:8200`, API key. Hub должен иметь сетевой маршрут к агенту.

Ручное обновление и включение автоматического режима:

```bash
curl -fsSL https://netrono.me/install-agent -o /tmp/netronome-install-agent.sh
sudo bash /tmp/netronome-install-agent.sh --update
sudo bash /tmp/netronome-install-agent.sh --auto-update true
```

Документация: https://netrono.me/monitoring/agents/

## 6. 📈 Beszel Agent

В Beszel Hub: **Добавить систему → Linux/Universal → SSH**. Скопируйте ключ и параметры установки. Ключ Beszel — **не тот же самый**, что администраторский SSH-ключ.

```bash
curl -fsSL https://get.beszel.dev -o /tmp/beszel-install-agent.sh
less /tmp/beszel-install-agent.sh
sudo bash /tmp/beszel-install-agent.sh
```

Укажите ключ из Hub, порт `45876`, включите **automatic daily updates**. Если Hub сформировал готовую команду — используйте её вместо повторного ручного ввода.

```bash
systemctl status beszel-agent --no-pager
systemctl cat beszel-agent
sudo ss -lntp | grep ':45876'
systemctl list-timers --all | grep -i beszel
sudo journalctl -u beszel-agent -n 40 --no-pager
```

**Для существующего работающего агента:** не переустанавливайте его вслепую; сначала сверяйте `systemctl cat beszel-agent`, таймер и параметры. При SSH-режиме не добавляйте произвольно `HUB_URL` или `TOKEN`.

Документация: https://beszel.dev/guide/agent-installation

## 7. 🚀 iperf3 server

Устанавливаем пакет из Ubuntu — затем он обновляется через APT.

```bash
sudo apt install -y iperf3
iperf3 --version
systemctl status iperf3.service --no-pager 2>/dev/null || true
sudo ss -lntp | grep ':5201' || true
```

Если порт `5201` уже занят сервером iperf3, **не запускайте вторую копию**. Если свободен, создайте службу:

```bash
sudo tee /etc/systemd/system/iperf3-netronome.service >/dev/null <<'EOF'
[Unit]
Description=iperf3 server for Netronome tests
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/iperf3 --server --port 5201
Restart=on-failure
RestartSec=3
DynamicUser=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now iperf3-netronome
sudo systemctl status iperf3-netronome --no-pager
sudo ss -lntp | grep ':5201'
```

Тест **с другого узла**, а не с VPS:

```bash
iperf3 -c <VPS_IP> -p 5201 -t 15
iperf3 -c <VPS_IP> -p 5201 -R -t 15
iperf3 -c <VPS_IP> -p 5201 -P 4 -t 15
```

`-R` меняет направление, `-P 4` включает 4 потока. Для тестирования из Netronome адрес VPS должен быть доступен **из самого Netronome/контейнера NAS**.

После обновления APT проверьте сервис:

```bash
apt-cache policy iperf3
systemctl is-active iperf3-netronome
sudo journalctl -u iperf3-netronome -n 30 --no-pager
```

## 8. 🛡️ 3X-UI · Xray · BBR

Установка официального native-скрипта после просмотра источника:

```bash
curl -fsSL https://raw.githubusercontent.com/MHSanaei/3x-ui/master/install.sh -o /tmp/3x-ui-install.sh
less /tmp/3x-ui-install.sh
sudo bash /tmp/3x-ui-install.sh
```

```bash
sudo x-ui status
sudo x-ui settings
sudo systemctl is-enabled x-ui
sudo ss -lntp
```

**Настройки панели:** случайный base path; сложный уникальный пароль; TOTP; HTTPS; отдельный порт панели; ограничение по firewall или SSH-туннель. Не путать панель и Xray inbound.

Для локального доступа к панели с Windows без публичного открытия порта (пример `3993`):

```powershell
ssh -N -p 22 -i "$env:USERPROFILE\.ssh\vps_operator_ed25519" `
  -L 127.0.0.1:13993:127.0.0.1:3993 operator@203.0.113.10
```

Открыть `https://127.0.0.1:13993/<ВАШ_BASE_PATH>/` либо `http://...` — согласно TLS-настройке. Сертификат домена может не совпадать с `127.0.0.1`.

### BBR + fq

BBR управляет перегрузкой **TCP**, не ускоряет UDP и не исправляет блокировку IP.

```bash
uname -r
sysctl net.ipv4.tcp_available_congestion_control
sudo modprobe tcp_bbr 2>/dev/null || true
sysctl net.ipv4.tcp_available_congestion_control
```

Только если `bbr` доступен:

```bash
sudo tee /etc/sysctl.d/99-vps-bbr.conf >/dev/null <<'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
EOF
sudo sysctl --system
sysctl net.ipv4.tcp_congestion_control net.core.default_qdisc
```

Если VPS использует контейнерную виртуализацию или провайдер запрещает sysctl, не форсируйте настройки. Не включайте BBR одновременно конфликтующими способами в панели и вручную.

### Xray / REALITY / XHTTP

- Начинать с одного VLESS + REALITY inbound и проверять соединение, затем отдельно тестировать XHTTP.
- Синхронизировать `dest`, `serverNames`, `shortIds`, ключи, fingerprint и время VPS.
- При частых блокировках учитывать независимость входной и выходной нод, а не считать BBR лечением RKN/TSPU.
- Не публиковать UUID, приватные REALITY-ключи и ссылки клиентов в GitHub.
- Обновлять 3X-UI после бэкапа и проверки совместимости, а не запускать root-install ежедневно через cron.

## 9. 🔒 Fail2ban

```bash
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
sudo tee /etc/fail2ban/jail.d/sshd-local.conf >/dev/null <<'EOF'
[sshd]
enabled = true
backend = systemd
maxretry = 4
findtime = 10m
bantime = 1h
EOF
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

Дополнительно: 2FA у VPS-провайдера, ограничения по исходным IP, секреты только вне репозитория, регулярные проверки `journalctl` и `auth.log`.

## 10. 🚫 Отключаем пароли SSH

**Только после успешного входа по ключу во втором терминале.** Сначала смотрим фактическую конфигурацию и переопределения:

```bash
sudo sshd -T | grep -E '^(passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|permitrootlogin) '
sudo grep -RniE 'PasswordAuthentication|KbdInteractiveAuthentication|PermitRootLogin|Match ' \
  /etc/ssh/sshd_config /etc/ssh/sshd_config.d/ 2>/dev/null
```

```bash
sudo tee /etc/ssh/sshd_config.d/01-key-only.conf >/dev/null <<'EOF'
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
EOF

sudo sshd -t && sudo systemctl reload ssh
sudo sshd -T | grep -E '^(passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|permitrootlogin) '
```

Учитывайте порядок `Include` и блоки `Match`: **если `sshd -T` не показывает нужные значения, не закрывайте старую сессию и исправьте конфликт конфигурации**.

Проверьте повторный вход по ключу из нового окна; при необходимости используйте консоль провайдера для восстановления.

## 11. 💻 SSH со второго компьютера

**Отдельный ключ для каждого устройства.** На втором Windows-ПК:

```powershell
ssh-keygen -t ed25519 -a 100 -f "$env:USERPROFILE\.ssh\vps_second_ed25519"
Get-Content "$env:USERPROFILE\.ssh\vps_second_ed25519.pub"
```

Добавьте этот **публичный** ключ новой строкой в `/home/operator/.ssh/authorized_keys` через уже авторизованную сессию или консоль провайдера. Затем:

```powershell
ssh -i "$env:USERPROFILE\.ssh\vps_second_ed25519" -p 22 operator@203.0.113.10
```

Удобный локальный файл `~/.ssh/config`:

```sshconfig
Host my-vps
    HostName 203.0.113.10
    User operator
    Port 22
    IdentityFile ~/.ssh/vps_second_ed25519
    IdentitiesOnly yes
```

Теперь `ssh my-vps`. Для Linux/macOS последовательность та же с `ssh-keygen` и правами `chmod 600` на приватный ключ.

**При потере всех ключей:** консоль/KVM провайдера → добавить новый публичный ключ в `authorized_keys` → проверить вход. Не нужно включать SSH-пароль глобально.

## 12. 🔍 Проверка портов и аудит

На VPS:

```bash
sudo ss -tulpen
sudo ufw status numbered verbose
sudo fail2ban-client status
sudo systemctl --failed
systemctl is-active ssh netronome-agent beszel-agent iperf3-netronome x-ui
systemctl list-timers --all | grep -E 'apt-daily|netronome|beszel'
```

С **другого компьютера** PowerShell:

```powershell
Test-NetConnection 203.0.113.10 -Port 22
Test-NetConnection 203.0.113.10 -Port 5201
Test-NetConnection 203.0.113.10 -Port 8200
Test-NetConnection 203.0.113.10 -Port 45876
```

**Ожидаемо:** SSH доступен с доверенных IP; iperf3 доступен только тестовым клиентам; агентские порты доступны только Hub; **панель 3X-UI извне закрыта**. TCP-проверка не подтверждает работу UDP inbound: проверяйте соответствующим клиентом.

## 13. 🧰 Обслуживание

```bash
echo '=== OS ==='; cat /etc/os-release | head
echo '=== PORTS ==='; sudo ss -tulpen
echo '=== FIREWALL ==='; sudo ufw status verbose
echo '=== SERVICES ==='; systemctl --failed
echo '=== UPDATES ==='; systemctl list-timers --all | grep -E 'apt-daily|netronome|beszel'
echo '=== LOGS ==='
sudo journalctl -u netronome-agent -u beszel-agent -u iperf3-netronome -u x-ui \
  --since '1 hour ago' --no-pager | tail -100
```

Бэкап панели (проверить реальное расположение конфигурации и включить бэкап вне VPS):

```bash
sudo tar -C / -czf "/root/3x-ui-config-$(date +%F).tar.gz" etc/x-ui
sudo ls -lh /root/3x-ui-config-*.tar.gz
```

Перезапуск iperf3, когда запланирован:

```bash
sudo systemctl restart iperf3-netronome
sudo systemctl status iperf3-netronome --no-pager
```

### Первоисточники

- [Netronome Agent](https://netrono.me/monitoring/agents/)
- [Beszel Agent](https://beszel.dev/guide/agent-installation)
- [3X-UI](https://github.com/MHSanaei/3x-ui)
- [Ubuntu unattended upgrades](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/)
- [iperf3](https://software.es.net/iperf/)

---

**Чек-лист:** APT auto-update ✅ · SSH-ключи ✅ · пароли SSH отключены ✅ · UFW ✅ · Fail2ban ✅ · Netronome ✅ · Beszel ✅ · iperf3 ✅ · 3X-UI/TOTP ✅ · BBR проверен ✅ · порты проверены ✅ · бэкап ✅
