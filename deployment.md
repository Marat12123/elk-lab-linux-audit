markdown
# Алгоритм настройки auditd и rsyslog

## Предварительные требования
- ВМ3 с Kali Linux / Ubuntu Server.
- Сетевой доступ к ВМ1 (192.168.56.10) по порту 514.
- Установленные пакеты: `auditd`, `rsyslog`.

## Шаг 1. Установка auditd
```bash
sudo apt update
sudo apt install auditd audispd-plugins -y
sudo systemctl start auditd
sudo systemctl enable auditd
Шаг 2. Настройка правил аудита
bash
# Создать файл правил
sudo nano /etc/audit/rules.d/audit.rules

# Содержимое – см. /config/audit.rules

# Перезапустить auditd
sudo systemctl restart auditd
Шаг 3. Настройка rsyslog для чтения audit.log
bash
# Создать конфиг
sudo nano /etc/rsyslog.d/50-audit-forward.conf

# Содержимое – см. /config/50-audit-forward.conf

# Перезапустить rsyslog
sudo systemctl restart rsyslog
Шаг 4. Генерация тестовых событий
bash
sudo whoami
sudo cat /etc/shadow
ssh localhost
Шаг 5. Проверка логов
bash
# Просмотр локального лога аудита
sudo tail -f /var/log/audit/audit.log

# Проверка отправки через rsyslog
sudo tail -f /var/log/syslog | grep "192.168.56.10"
Шаг 6. Проверка в Kibana
Открыть http://192.168.56.10:5601.

Перейти в Discover.

Поиск: program:auditd или key:access_denied.

Установить временной диапазон Today.
