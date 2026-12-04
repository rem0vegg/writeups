# seorang CEO

![](../assets/ace_1a2ca2eebf.png)

### Executive Summary

This challenge gives `android_data` and `challenge.pcap`. Players must do a digital forensics investigation to answer a series of questions and uncover who is behind the incident. We analyzed Android artifacts (SQLite databases, SMS, and Chrome history) and the app `com.sebuahapel.kedai`.

Reverse engineering shows that the app runs a background service. The service encrypts every file in the Download folder with AES-256-CBC using a hardcoded key, then sends the encrypted output to a server over HTTP. The same hardcoded key can decrypt the files recorded in the PCAP, so the document contents can be recovered.

The recovered artifacts include documents and a set of QR codes. After we rebuilt them, they point to the main culprit. The investigation shows that the CEO made the malware himself. It also gives the answers to the rest of the challenge, ending with `codenuklir` as the final flag.

### Technical Report

**Question 1:** The DFIR team secured an Android device that belongs to the CEO of a coffee shop. Before further analysis, identify the Google account registered on the device. (format: `email@example.com`)

![](../assets/ace_67f035c22d.png)

After searching Google, I looked for the db file at that path and opened it with DB Browser.

![](../assets/ace_22f88cd8cb.png)

**Answer:** `akusangceo1337@gmail.com`

**Question 2:** What is the phone number of the sender who said the QR code was ready to download? (format: `08xxx...`)

I searched Google and found https://www.magnetforensics.com/blog/android-messaging-forensics-sms-mms-and-beyond/. SMS history is stored in `..\data\data\com.android.providers.telephony\database\mmssms.db`. I went to that path and opened it with DB Browser.

![](../assets/ace_4157bc4013.png)

**Answer:** `08123456789`

**Question 3:** Based on the SMS content, which folder was the QR code saved in? (format: folder name, lowercase)

**Answer:** `download`

**Question 4:** Before the incident, the victim searched Google for how to grow his business. What was his first search keyword? (format: as in the search history)

I found Chrome's history in the `History` file at `\data\user\0\com.android.chrome\app.chrome\Default`.

![](../assets/ace_34395bfab2.png)

**Answer:** `cara membuat cafe ramai` (Indonesian for "how to make a cafe busy")

**Question 5:** What key was used to decrypt the files? (format: 32-bit key length)

The source code of the app is in `\data\user\0\com.sebuahapel.kedai\files\app`.

![](../assets/ace_66fe0c28ca.png)

I analyzed `main.pyc` with PyLingual. Nothing important was there, but the app calls `service.pyc` in the background when it starts. Then I analyzed `service.pyc` with PyLingual and found the key:

![](../assets/ace_e74c4ca478.png)

**Answer:** `12345678901234567890123456789012`

**Question 6:** Who has the highest salary at the coffee shop? (format: full name, lowercase)

The `challenge.pcap` has many HTTP objects, including `Salary.xlsx`, `Employee_Handbook.pdf`, and several `.png` files. But these files are not saved as real files. They are `multipart/form-data` payloads that still contain headers, the IV, the ciphertext, and the closing boundary. They must be processed before they can be rebuilt and decrypted. Since I already had the key and the file structure, I asked an AI to write a carving and decryption script.

![](../assets/ace_9a082fa0e0.png)

**Answer:** `indah`

**Question 7:** Who is the main culprit? (format: `codenuklir`)

![](../assets/ace_31fe812011.png)

**Answer:** `N0b0dYKn0w5`

**Code (`solver.py`):**

```python
import os
import re
from pathlib import Path
from Cryptodome.Cipher import AES
from Cryptodome .Util.Padding import unpad
# AES-256 key (32 bytes)
KEY = b"12345678901234567890123456789012"
INPUT_DIR = "."
OUTPUT_DIR = "decrypted"
os.makedirs(OUTPUT_DIR, exist_ok=True)
def extract_payload(data):
    """
    Extracts the multipart payload.
    The payload starts after the first CRLFCRLF
    and ends before the closing boundary.
    """
    sep = b"\r\n\r\n"
    idx = data.find(sep)
    if idx == -1:
        raise Exception("Header multipart tidak ditemukan")
    payload = data[idx + len(sep):]
    # The boundary is at the start of the file
    first_line_end = data.find(b"\r\n")
    boundary = data[:first_line_end]
    closing = b"\r\n" + boundary + b"--"
    end = payload.rfind(closing)
    if end == -1:
        raise Exception("Closing boundary tidak ditemukan")
    payload = payload[:end]
    return payload
def decrypt_file(path):
    with open(path, "rb") as f:
        data = f.read()
    payload = extract_payload(data)
    if len(payload) < 16:
        raise Exception("Payload terlalu pendek")
    iv = payload[:16]
    ciphertext = payload[16:]
    cipher = AES.new(KEY, AES.MODE_CBC, iv)
    plaintext = unpad(cipher.decrypt(ciphertext), AES.block_size)
    out = os.path.join(OUTPUT_DIR, Path(path).name)
    with open(out, "wb") as f:
        f.write(plaintext)
    print(f"[+] {path} -> {out}")
def main():
    for name in sorted(os.listdir(INPUT_DIR)):
        if re.fullmatch(r"upload(\(\d+\))?", name):
            try:
                decrypt_file(name)
            except Exception as e:
                print(f"[-] {name}: {e}")
if __name__ == "__main__":
    main()
```

### Conclusion

https://chatgpt.com/share/6a4df859-dde8-83ec-9a49-f873b141de9e

**Flag:** `ACE{1775dbc47ddee65c1a844a47fd6e344334f3869f}`

There were more questions, but I did not finish the write-up, because we gave up and did not pass the qualifier 😅
