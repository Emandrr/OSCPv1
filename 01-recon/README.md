# 1. Recon & Enumeration

- [Port scanning](port-scanning.md)
- [Web enumeration](web-enum.md)
- [SMB / AD enumeration](smb-enum.md)
- [Other services](other-services.md)

Общий порядок, который реально использовался в практике:

```
nmap (быстрый) → nmap -p- (все порты) → nmap -sC -sV -p <найденные> →
веб-энум / SMB-энум по найденным сервисам → поиск учётных данных
```
