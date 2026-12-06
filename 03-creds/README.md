# 3. Credential Access

## Идентификация хэша
```bash
hashid <hash>
```

## hashcat — режимы, реально использованные
| `-m` | Тип хэша |
|---|---|
| `0` | MD5 |
| `20` | MD5(salt.pass) — salted MD5 (найден через public exploit, формат `hash:salt`) |
| `5600` | NetNTLMv2 |
| `6900` | конкретный кастомный формат (проверять по `hashid`) |
| `13100` | Kerberoast (TGS-REP, RC4) |
| `16500` | JWT |
| `18200` | AS-REP Roast |

Примеры команд:
```bash
hashcat -m 0 -a 0 -O -w 3 hash.txt /usr/share/wordlists/rockyou.txt
hashcat -m 20 hash.txt /usr/share/wordlists/rockyou.txt
hashcat -m 5600 hash.txt /usr/share/wordlists/rockyou.txt
hashcat -m 13100 -D 1 hash.txt /usr/share/wordlists/rockyou.txt
hashcat -m 18200 -D 1 asrep_hashes.txt /usr/share/wordlists/rockyou.txt
```
`-D 1` — форсировать CPU-девайс (полезно, если GPU-драйвер не подхватывается
в VM); `RUSTICL_ENABLE=llvmpipe` перед командой — software OpenCL fallback
для окружений без нормального GPU:
```bash
RUSTICL_ENABLE=llvmpipe hashcat -m 13100 -D 1 hash.txt /usr/share/wordlists/rockyou.txt
```

## John the Ripper
```bash
john hash.txt --wordlist=/usr/share/wordlists/rockyou.txt
john --format=netntlmv2 hash.txt --wordlist=rockyou.txt
```

## PGP/GPG-ключ с паролем
```bash
gpg2john tryhackme.asc > pgp_hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt pgp_hash.txt
```
`gpg2john` конвертирует приватный PGP-ключ (`.asc`/`.gpg`) в формат,
который понимает John — актуально, когда найден зашифрованный приватный
ключ и нужно подобрать passphrase к нему.

## KeePass bruteforce
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python bfkeepass.py -d /path/to/db.kdbx -w /usr/share/wordlists/rockyou.txt
```

## Responder — захват NetNTLM-хэшей в сети
```bash
sudo responder -I tun0 -v
```
Полученный `NTLMv2` ответ → в файл → `hashcat -m 5600` или
`john --format=netntlmv2`.

## Стеганография
```bash
steghide info <file.jpg>
steghide extract -sf <file.jpg>
```
Если в извлечённом файле бинарная строка — конвертировать из двоичного в
текст:
```bash
python3 -c "print(''.join(chr(int(b,2)) for b in '<binary string>'.split()))"
```

## Общий воркфлоу подбора креды → доступ
1. Найти хэш/креды (конфиг на шаре, steg, dump БД, sniffing).
2. `hashid` → определить тип → подобрать правильный `-m` для hashcat.
3. Если словарь не взял — пробовать `rockyou.txt`, кастомные списки
   (например, список паролей, сгенерированный самим приложением/CTF).
4. Проверить креды везде, где возможно: SMB (`nxc smb ... --shares`), SSH,
   RDP (`xfreerdp`), веб-панель, WinRM (`evil-winrm`).
