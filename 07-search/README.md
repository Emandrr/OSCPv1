# 7. DNS & File Search

## DNS / поддомены / vhost'ы

Vhost bruteforce (на основе Host-заголовка, когда несколько сайтов висят
на одном IP):
```bash
gobuster vhost -u http://<domain> \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt \
  --append-domain
```

Поддомены через ffuf (альтернатива gobuster, быстрее за счёт параллелизма):
```bash
ffuf -u http://FUZZ.<domain> \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt \
  -fs <размер_ответа_по_умолчанию>
```

Активный DNS-энум (зона, записи, trainsferы):
```bash
dig any <domain> @<dns-server>
dig axfr <domain> @<dns-server>          # проверка на zone transfer
dig @<dns-server> <domain> TXT           # TXT-записи — иногда содержат
                                          # SPF/подсказки/флаги для CTF
dnsenum <domain>
```
Пассивная разведка поддоменов (сертификаты, публичные записи):
```bash
curl -s "https://crt.sh/?q=%25.<domain>&output=json" | jq -r '.[].name_value' | sort -u
```

После нахождения нового vhost'а — не забыть добавить его в `/etc/hosts`:
```bash
echo "<ip>  <new-vhost>.<domain>" | sudo tee -a /etc/hosts
```

## Поиск файлов на удалённом хосте (пост-эксплуатация)

Linux — общий поиск по шаблону имени/содержимому:
```bash
find / -iname "*.txt" 2>/dev/null
find / -iname "*flag*" -o -iname "*config*" 2>/dev/null | grep -v '^/proc'
find / -mmin -60 -type f 2>/dev/null        # изменённые за последний час
grep -R -i "password" /etc /var/www 2>/dev/null
locate flag                                  # если есть mlocate/plocate база
```
SUID/SGID-файлы (см. также [Linux privesc](../06-privesc/linux.md)):
```bash
find / -perm -4000 -type f 2>/dev/null
```

Windows — поиск файлов и строк:
```
dir /s /b C:\*flag*.txt
dir /s /b C:\*password*
where /r C:\ *.kdbx
findstr /si password *.txt *.xml *.config
```

## Поиск файлов/директорий на веб-сервере (см. также [Web enum](../01-recon/web-enum.md))
```bash
dirb http://<target>
gobuster dir -u http://<target> -w /usr/share/wordlists/dirb/common.txt -x php,txt,bak,config
```

## SMB-шары как источник файлов (см. [SMB-энум](../01-recon/smb-enum.md))
```bash
smbclient -N -L <target>
smbclient -U <user> //<target>/<share>
# recurse ON; prompt OFF; mget *     — скачать всё из шары разом
```
