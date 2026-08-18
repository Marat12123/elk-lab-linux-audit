markdown
# Архитектура Linux-хоста с auditd

## Схема компонентов
┌─────────────────────────────────────────────────────────┐
│ ВМ3 (192.168.56.12) │
│ ┌─────────────────────────────────────────────────┐ │
│ │ auditd │ │
│ │ - Правила мониторинга: │ │
│ │ * /etc/passwd, /etc/sudoers (ключ identity) │ │
│ │ * /usr/bin/sudo (ключ sudo_exec) │ │
│ │ * openat, execve (ключи access_denied, │ │
│ │ process_execution) │ │
│ │ - Логи: /var/log/audit/audit.log │ │
│ └─────────────────────────────────────────────────┘ │
│ │ │
│ ┌─────────────────▼─────────────────────────────────┐ │
│ │ rsyslog (модуль imfile) │ │
│ │ - Чтение /var/log/audit/audit.log │ │
│ │ - Отправка на Logstash (TCP 514) │ │
│ └─────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
│
▼
Logstash (ВМ1, 192.168.56.10:514)

text

## Правила аудита
| Правило | Описание | Ключ |
|---------|----------|------|
| `-w /etc/passwd -p wa` | Изменение файла паролей | `identity` |
| `-w /etc/sudoers -p wa` | Изменение конфигурации sudo | `identity` |
| `-w /usr/bin/sudo -p x` | Запуск команды sudo | `sudo_exec` |
| `-a openat -F success=0` | Неудачные попытки доступа | `access_denied` |
| `-a execve -F arch=b64` | Запуск процессов | `process_execution` |

## Пример события аудита (sudo whoami)
type=SYSCALL msg=audit(1786956241.409:183052): arch=c000003e syscall=59 success=yes exit=0 comm="sudo" exe="/usr/bin/sudo" key="sudo_exec"
type=CWD msg=audit(1786956241.409:183052): cwd="/home/kali"
type=PATH msg=audit(1786956241.409:183052): item=0 name="/usr/bin/sudo"

text

## Заключение
Архитектура обеспечивает полный сбор системных событий и их доставку в SIEM. Интеграция с Logstash позволяет нормализовать и анализировать логи аудита вместе с другими источниками.
