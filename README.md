# Pentest Cheatsheet

Личный cheatsheet по пентесту/CTF — от recon до privilege escalation.
Собран на основе практики на TryHackMe/HTB-style машинах (Archetype, Forward,
Ledger, Reset, VulnNet Roasted, Proxy, Dreaming, EasyPeasy, MrRobot,
SimpleCTF, Root Me, Blueprint, Brooklyn 99, Anthem и др.).

## Методологии пентеста

Общепринятые фреймворки, на которые стоит ссылаться при планировании
теста/отчёте:

- **OSSTMM** (Open Source Security Testing Methodology Manual) — научный,
  метрико-ориентированный подход к тестированию безопасности.
- **WSTG** (Web Security Testing Guide, OWASP) — основной фреймворк для
  оценки веб-приложений.
- **NIST SP 800-115** — техническое руководство по тестированию
  безопасности и оценке (US government).
- **PTES** (Penetration Testing Execution Standard) — практический,
  пофазовый стандарт, близкий к тому, как реально проводятся engagement'ы.
- **ISSAF** (Information Systems Security Assessment Framework) —
  исторически влиятельная методология с детальной 9-шаговой моделью оценки.

Структура этого cheatsheet повторяет типичный kill chain пентеста:

1. [Recon & Enumeration](01-recon/) — сканирование портов, веб-энум, SMB-энум,
   прочие сервисы
2. [Web Exploitation](02-web/README.md) — SQLi, file upload RCE, известные CVE,
   auth bypass
3. [Credential Access](03-creds/README.md) — хэш-кракинг, bruteforce,
   Responder/NTLM relay, стеганография
4. [Active Directory](04-active-directory/) — Kerberos-атаки, делегирование,
   ADCS, lateral movement
5. [Foothold & Shells](05-foothold/README.md) — msfvenom, reverse/bind shells,
   стабилизация шелла, file upload трюки
6. [Privilege Escalation](06-privesc/) — Linux и Windows
7. [DNS & File Search](07-search/README.md) — поиск поддоменов/vhost'ов и
   поиск файлов на хосте

🔎 **[Поиск по всем командам на одной странице](search.html)** — все команды
из всех разделов, с фильтром по категории и подсветкой совпадений.

> ⚠️ Все IP/креды/флаги — из учебных лабораторий (TryHackMe и т.п.). Не
> используйте эти техники против систем, на тестирование которых у вас нет
> письменного разрешения.

## Быстрая навигация по инструментам

| Категория | Инструменты |
|---|---|
| Сканирование | `nmap` |
| Веб-энум | `dirb`, `gobuster`, `nikto`, `ffuf` |
| SMB/AD-энум | `nxc` (NetExec/CrackMapExec), `smbclient`, `ldapsearch`, `bloodhound-ce-python`, `rpcclient` |
| Kerberos | `impacket-GetNPUsers`, `impacket-GetUserSPNs`, `impacket-getST`, `bloodyAD` |
| ADCS | `certipy-ad` |
| Password cracking | `hashcat`, `john`, `hydra`, `hashid` |
| Эксплуатация | `msfvenom`, `impacket-mssqlclient`, `xp_cmdshell`, public PoC exploits |
| Post-exploitation | `impacket-smbexec`/`wmiexec`, `evil-winrm`, `mimikatz`, GodPotato |
| Privesc энум | `linpeas.sh`, `winPEAS`, GTFOBins |

## Внешние справочники (не дублируются здесь целиком)
- [Cr0wTom/OSCP-PWK-Repo](https://github.com/Cr0wTom/OSCP-PWK-Repo) — более
  обширный публичный репозиторий заметок по OSCP/PWK, полезен как второй
  источник, если в этом cheatsheet чего-то не хватает.
- [GTFOBins](https://gtfobins.github.io/) — см. также 06-privesc/linux.md.
- [PortSwigger SQLi Cheat Sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet) —
  см. также 02-web/README.md.

## Deploy на GitHub Pages

```bash
git init
git add .
git commit -m "init cheatsheet"
git branch -M main
git remote add origin git@github.com:<you>/<repo>.git
git push -u origin main
```

Затем в репозитории: **Settings → Pages → Source: Deploy from branch →
`main` / `(root)`**. GitHub Pages сам соберёт сайт через Jekyll (тема задана
в `_config.yml`), markdown-файлы и ссылки между ними будут работать как
обычные страницы.
