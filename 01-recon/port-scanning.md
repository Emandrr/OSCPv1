[← назад](README.md)

# Port Scanning (nmap)

## Ping sweep (найти живые хосты в подсети)
```bash
nmap -sn 10.211.11.0/24
```
`-sn` отключает сканирование портов — только ICMP/ARP-дискавери живых
хостов. Результат удобно сохранить в `hosts.txt` и дальше сканировать
только найденные адреса.

## Быстрый первый проход
```bash
nmap -Pn <target>
nmap -Pn --max-rate 3000 <target>
```

## Скан по списку хостов, точечно по AD-портам
```bash
nmap -p 88,135,139,389,445 -sV -sC -iL hosts.txt
```
`88` (Kerberos), `135` (MSRPC), `139`/`445` (SMB), `389` (LDAP) — почти
гарантированный признак контроллера домена/машины в AD; `-iL hosts.txt` —
список целей из файла (например, результат `-sn` выше).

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

## UDP-скан
```bash
nmap -sU --top-ports 10 <target>       # быстрый проход по топ-10 UDP портов
sudo nmap -sU <target>                 # полный UDP-скан (медленный, требует root)
```
UDP-порты отвечают только при наличии подходящего сервиса/пробы, поэтому
скан UDP значительно медленнее TCP — сначала стоит прогнать `--top-ports`.

## Типы сканов — сводная таблица
| Тип скана | Команда | Примечание |
|---|---|---|
| Connect Scan | `nmap -sT <target>` | полное TCP-соединение, не требует root, но заметнее |
| TCP SYN Scan | `sudo nmap -sS <target>` | "полуоткрытый" скан, скан по умолчанию с root |
| UDP Scan | `sudo nmap -sU <target>` | см. выше |

## Выбор портов
| Опция | Назначение |
|---|---|
| `-p22,80,443` | список конкретных портов |
| `-p1-1023` / `-p20-25` | диапазон портов (включительно) |
| `-p-` | все 65535 портов |
| `-F` | 100 самых частых портов |
| `--top-ports 10` | N самых частых портов |

## Таймин и скорость
```bash
nmap -T<0-5> <target>
```
Шаблоны таймингов: `0` paranoid, `1` sneaky, `2` polite, `3` normal
(по умолчанию), `4` aggressive, `5` insane. `-T0`/`-T1` — для скрытности
(избежать IDS), `-T4` — обычно используется в CTF/обучении, `-T1` — в
реальных engagement'ах, где важна скрытность. `-T5` самый быстрый, но
повышает риск потери пакетов и неточности результатов.

Альтернатива таймингу — явный контроль скорости и параллелизма:
```bash
nmap --min-rate <N> --max-rate <N> <target>
nmap --min-parallelism <N> --max-parallelism <N> <target>
```
`--max-rate 10` — не больше 10 пакетов/сек; `--min-parallelism 512` —
держать не менее 512 параллельных проб на этапе host discovery/port scan.

## Скрытные/нестандартные TCP-сканы
Основаны на нестандартных комбинациях TCP-флагов — полезны, когда
классический SYN-скан блокируется простым (stateless) файрволом,
пропускающим только пакеты с флагом SYN.

| Скан | Команда | Когда применять |
|---|---|---|
| Null Scan | `sudo nmap -sN <target>` | нет флагов — провоцирует ответ от **закрытых** портов на stateless-файрволе |
| TCP FIN Scan | `sudo nmap -sF <target>` | только FIN — та же идея, что Null/Xmas |
| TCP Xmas Scan | `sudo nmap -sX <target>` | FIN+PSH+URG — та же идея |
| TCP Maimon Scan | `sudo nmap -sM <target>` | FIN+ACK — полезен против старых BSD-систем; современные ОС отвечают на открытые/закрытые порты одинаково |
| TCP ACK Scan | `sudo nmap -sA <target>` | не определяет open/closed, а показывает, какие порты пропускает файрвол |
| TCP Window Scan | `sudo nmap -sW <target>` | как ACK, но смотрит на размер TCP window для отличия open/closed |
| Custom scan (свои флаги) | `sudo nmap --scanflags URGACKPSHRSTSYNFIN <target>` | полный контроль над выставляемыми флагами |

Null/FIN/Xmas провоцируют ответ **от закрытых** портов (RST), открытые
молчат; Maimon/ACK/Window дают ответ и от открытых, и от закрытых — отличие
именно в способе интерпретации ответа.

## Маскировка/уклонение
```bash
sudo nmap -S <spoofed-ip> <target>          # спуфинг исходного IP (ответ не придёт вам)
sudo nmap --spoof-mac <spoofed-mac> <target>
sudo nmap -D <decoy-ip1>,<decoy-ip2>,ME <target>   # decoy-скан, ME — ваша реальная позиция в списке
sudo nmap -sI <zombie-ip> <target>          # idle/zombie-скан — скрывает ваш реальный IP, нужен "тихий" хост с предсказуемым IP ID
sudo nmap -f <target>                       # фрагментация IP-пакетов на 8 байт
sudo nmap -ff <target>                      # фрагментация на 16 байт
nmap --source-port <port> <target>          # задать порт источника (обход файрволов, доверяющих, например, порту 53/88)
nmap --data-length <N> <target>             # добавить случайные данные к пакету для усложнения сигнатурного детекта
```
Decoy и фрагментация полезны, чтобы затруднить трассировку скана или
проскочить простой файрвол/IDS; idle-скан — когда нужно полностью скрыть
свой IP, используя "зомби"-хост с предсказуемым приращением IP ID.

## Диагностика результатов
```bash
nmap --reason <target>   # как именно Nmap пришёл к выводу open/closed/filtered
nmap -v <target>         # verbose
nmap -vv <target>        # очень подробно
nmap -d <target>         # debug
nmap -dd <target>        # ещё подробнее для debug
```
`--reason` стоит добавлять, когда результат скана неожиданный и нужно
понять, на основании какого именно пакета/флага Nmap сделал вывод.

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
