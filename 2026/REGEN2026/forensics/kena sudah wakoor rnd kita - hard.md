# kena sudah wakoor rnd kita | hard

*wakoor rnd kita got hit by malware again. Please find out where the malware came from. Flip over the important files of wakoor rnd. The flag is inside one of those files.*

**Attachment:** https://binusianorg-my.sharepoint.com/personal/owen_bong_binus_ac_id/_layouts/15/guestaccess.aspx?share=IQAD5j9ArNR4T7rk_w5thk-xAZ-cmLn4kUoQ6rnfRs1--yM&e=uSsbiS (`.ad1` file)
**Author:** wavess

**Solution:**

This challenge gives a `.ad1` file. I mounted it and opened it with Autopsy:

![](../assets/regen_bc9c11e738.png)

In Web History I found a GitHub gist link, `thekeyofmolwer.txt`, and its content is the password: `sumpahkalianharuscobainayamcekobsddahbeneranenakbgt`

Then I checked the Chrome Cache folder:

![](../assets/regen_fb5ca507b1.png)

There it is. I extracted all the files and analyzed them with ChromeCacheViewer:

![](../assets/regen_119cd06669.png)

I found a Discord message cache containing a direct message with a link to download the malware (`cekoko.zip` → `cekoko.exe`):

![](../assets/regen_7d8ee1799b.png)

I extracted `cekoko.zip` with the password from `thekeyofmolwer.txt`. Then I analyzed the malware with PyInstxtractor. `cekoko.exe` is obfuscated with **PyArmor**. One way to deobfuscate it is to dump its memory. But this program closes very quickly, so I opened ProcMon and set a filter like this:

![](../assets/regen_d116159c36.png)

When the `WriteFile` filter triggers, I quickly suspended `cekoko.exe` with Process Hacker and made a full dump.

After I got the full dump, I analyzed it with HxD. I found the KEY `6562806effeea10e`, and the Telegram API link the malware uses to upload to a Telegram bot: https://api.telegram.org/bot8774272808:AAFNsiQNEzheqdkZNKnJaM2edub9y6VUO_w/sendDocument, with chat_id `-1003845646754`.

Since I know the bot token and chat_id, I can use the `getChat?chat_id=value` method to get info about a chat, group, or channel:

https://api.telegram.org/bot8774272808:AAFNsiQNEzheqdkZNKnJaM2edub9y6VUO_w/getChat?chat_id=-1003845646754

![](../assets/regen_ffff651bbb.png)

This gives an invite link to join the bot's chat: https://t.me/+bFLOYRH3TCk3ZDI1. Inside, there are many encrypted files from the malware's runs, including wakoor rnd's file:

`C_Userswakoor_rndDocuments2b9f8bfe5d78a0994a6d618bc0439413.ayamceko`

That file is the flag, so I just need to decrypt it:

```python
#!/usr/bin/env python3
import argparse, sys
from pathlib import Path
from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad

KEY = b"6562806effeea10e"

def decrypt(data, key, raw=False):
    if len(data) < 32 or len(data[16:]) % 16:
        raise ValueError("Invalid IV/ciphertext length")
    iv, ct = data[:16], data[16:]
    pt = AES.new(key, AES.MODE_CBC, iv).decrypt(ct)
    return pt if raw else unpad(pt, 16)

def iter_files(paths, recursive):
    for p in map(Path, paths):
        if p.is_file():
            yield p
        elif p.is_dir():
            yield from p.glob("**/*.ayamceko" if recursive else "*.ayamceko")
        else:
            print(f"[!] Missing: {p}", file=sys.stderr)

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("paths", nargs="+")
    ap.add_argument("--key", default=KEY.decode())
    ap.add_argument("-o", "--output-dir", type=Path)
    ap.add_argument("-s", "--suffix", default=".decrypted.bin")
    ap.add_argument("-r", "--recursive", action="store_true")
    ap.add_argument("--raw", action="store_true")
    args = ap.parse_args()
    key = args.key.encode()
    if len(key) != 16:
        sys.exit("[!] Key must be exactly 16 bytes")
    if args.output_dir:
        args.output_dir.mkdir(parents=True, exist_ok=True)
    failed = 0
    for src in iter_files(args.paths, args.recursive):
        dst_name = src.name.removesuffix(".ayamceko") + args.suffix
        dst = (args.output_dir / dst_name) if args.output_dir else src.with_name(dst_name)
        try:
            dst.write_bytes(decrypt(src.read_bytes(), key, args.raw))
            print(f"[+] {src} -> {dst}")
        except Exception as e:
            failed += 1
            print(f"[!] Failed {src}: {e}", file=sys.stderr)
    return int(failed > 0)

if __name__ == "__main__":
    raise SystemExit(main())
```

Decrypted result:

![](../assets/regen_7b6af5b8eb.png)

**Flag:** `PETIR{kalian_bener_bener_harus_coba_ayam_tiga_rasa}`

https://t.me/+bFLOYRH3TCk3Z
