[← назад](README.md)

# Web Enumeration

## Directory / file bruteforce
```bash
dirb http://<target>
dirb http://<target>/
dirb https://<target>/<subpath>/
```

С gobuster (быстрее, больше контроля):
```bash
gobuster dir -u http://<target> -w /usr/share/wordlists/dirb/common.txt -x php,txt,html
```

## Vulnerability scan веб-сервера
```bash
nikto -h http://<target>/
```

## Virtual host / поддомены (см. также [07 — DNS & file search](../07-search/README.md))
```bash
gobuster vhost -u http://<domain> \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt \
  --append-domain
```

## WordPress
```bash
wpscan --url http://<target>
wpscan --url http://<target>/blog -U admin -P /usr/share/wordlists/rockyou.txt

# полный энум (уязвимости плагинов/тем, юзеры, config backups, db exports)
# --api-token — с wpvulndb/WPScan для расшифровки CVE по найденным плагинам
wpscan --url http://<target>/wordpress --enumerate vp,vt,u,cb,dbe \
  --plugins-detection mixed --api-token <token>
```
`vp` — уязвимые плагины, `vt` — уязвимые темы, `u` — юзеры, `cb` — config
backups, `dbe` — db exports; `--plugins-detection mixed` — комбинировать
пассивное (из HTML) и активное (перебор известных путей) обнаружение
плагинов.

## Ручные проверки, которые реально сработали в практике
- Параметр `?file=` → подозрение на LFI/RFI → проверить известные CVE для
  обнаруженного CMS (пример: Pluck CMS 4.7.13 → CVE-2020-29607, publicly
  known authenticated file upload RCE PoC).
- Клиентская валидация логина (запрос на сервер не уходит при вводе
  admin:admin) → креды лежат прямо в JS/исходнике страницы — смотреть
  DevTools / View Source.
- Найденный CMS/framework → сразу гуглить `<CMS> <version> exploit-db /
  github PoC` вместо ручного фаззинга.

## Чеклист после обнаружения CMS/фреймворка
1. Определить точную версию (страница `/README`, meta-generator, баннер).
2. Поискать публичный эксплойт (exploit-db, GitHub).
3. Если RCE требует аутентификации — искать дефолтные/слабые креды, utility
   аккаунты, файлы конфигурации в открытых шарах (см. [SMB-энум](smb-enum.md)).
