# 4. Active Directory

- [Kerberos attacks (AS-REP Roast / Kerberoast)](kerberos-attacks.md)
- [Delegation & RBCD](delegation-rbcd.md)
- [ADCS (certipy, ESC1)](adcs-esc1.md)
- [Lateral movement](lateral-movement.md)
- [Именованные уязвимости (NoPac/PetitPotam/PrintNightmare)](named-vulns.md)

Базовая энумерация (гостевые сессии, RID brute, LDAP, BloodHound) — в
[01-recon/smb-enum.md](../01-recon/smb-enum.md).

## Типичный путь атаки AD, который повторялся в практике

```
null/guest SMB
   → rid-brute (список юзеров)
   → AS-REP Roast по списку юзеров (без пароля)
        → hashcat -m 18200
   → полученный пароль → Kerberoast (GetUserSPNs) или password spray (nxc)
        → hashcat -m 13100 (если Kerberoast)
   → доступ RDP/WinRM учётки среднего уровня
   → доп. энумерация (ldapsearch description, BloodHound) → находим путь до DA
        - либо делегирование (RBCD/S4U) → impacket-getST → Administrator
        - либо уязвимый ADCS-шаблон (ESC1) → certipy → сертификат Administrator
   → impacket-wmiexec/smbexec -k -no-pass → shell от Administrator
```
