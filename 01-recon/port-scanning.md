[← назад](README.md)

# Port Scanning (nmap)

## Быстрый первый проход
```bash
nmap -Pn <target>
nmap -Pn --max-rate 3000 <target>
```

## Все TCP-порты
```bash
nmap -p- <target>
nmap -p- --max-rate 5000 -T4 <target>
```

## Детальный скан по найденным портам
```bash
nmap -sC -sV -p <ports> <target>
nmap -A <target>                     # OS/version/script/traceroute разом
nmap -T4 -Pn --max-rate 5000 <target>
```

## Скрипты NSE на уязвимости
```bash
nmap --script vuln <target>
nmap -sC -sV -p 80,6498,65524 --script vuln <target>
```

## Заметки
- `-Pn` — не делать ping-дискавери (полезно, если ICMP зарезан).
- `--max-rate <N>` — ограничение скорости пакетов, полезно в лабах с
  ограничением по трафику/стабильностью.
- Нестандартные порты (например `65524`) стоит сразу проверять `curl -i`
  вручную — часто там debug/API-эндпоинты:
  ```bash
  curl -i http://<target>:<port>/
  ```
