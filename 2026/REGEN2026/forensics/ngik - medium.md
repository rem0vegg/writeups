# ngik | medium

*A final-year student came to IT Support in a panic. He claimed he had just downloaded a free modified Discord Nitro app from an unofficial forum. Shortly after installing it, all his important documents and thesis files became unavailable, and their extensions changed to `.PETIR`.*

**Attachment:** https://drive.google.com/drive/folders/1q6DtCyGoCapo7qYUmq2ph2YIJNbBAdIJ?usp=sharing (password: `c2VsYW1hdCBiZWpydWFuZyBzdWtzZXM=`)
**Author:** arenaru

**Solution:**

First I extracted `discordnitromod.apk` from `Android_Disk/sdcard/Download/`, then analyzed it with JADX:

```java
public class MainActivity extends AppCompatActivity {
   private static final byte[] CUSTOM_HEADER = "PETIR".getBytes(StandardCharsets.UTF_8);
   private static final String ENCRYPTED_EXTENSION = ".PETIR";
   private static final String KEY_USER_INPUT = "activation_code";
   private static final String PREFS_NAME = "DiscordNitroModPrefs";
   private static final String TAG = "Discord Nitro Mod";
   private Button activateButton;
   private EditText activationCodeEditText;
   private SharedPreferences sharedPreferences;
   public native String generateKeyMaterial(String str, String str2);
   public native String getSecretSalt();
   static {
       System.loadLibrary("ctf");
   }

   public SecretKey generateAESKey(String keyMaterial) throws Exception {
       MessageDigest md = MessageDigest.getInstance("MD5");
       byte[] keyBytes = md.digest(keyMaterial.getBytes(StandardCharsets.UTF_8));
       return new SecretKeySpec(keyBytes, "AES");
   }

   private void encryptAndRename(SecretKey key, File inputFile) throws Exception {
       Cipher cipher = Cipher.getInstance("AES/CBC/PKCS5Padding");
       byte[] ivBytes = new byte[16];
       IvParameterSpec ivSpec = new IvParameterSpec(ivBytes);
       cipher.init(1, key, ivSpec);
       String originalName = inputFile.getName();
       String base64Name = Base64.encodeToString(originalName.getBytes(StandardCharsets.UTF_8), 10);
```

From this code, the encrypted files can be decrypted with the key `MD5(activation_code + salt + android_id)`, and an IV of 16 zero bytes.

The `activation_code` is in `Android_Disk\data\data\com.malware.ctf\shared_prefs\DiscordNitroModPrefs.xml`:

![](../assets/regen_44bcf4ab69.png)

The `android_id` is in `Android_Disk\data\system\users\0\settings_ssaid.xml`:

![](../assets/regen_8eaf2b1fca.png)

To get the salt, I had to analyze `libctf.so`. I used AI to help, and the salt is `PETIR{in1_buk4n_fl4gny4}`.

Since I now have all 3 requirements to decrypt, I asked AI to write a script that decrypts all the encrypted files in the folder:

```python
import base64
import hashlib
from pathlib import Path
from Cryptodome.Cipher import AES
from Cryptodome.Util.Padding import unpad

INPUT_DIR = Path(r"INPUT_PATH_FOLDER")
OUTPUT_DIR = Path(r"OUTPUT_PATH_FOLDER")
USER_INPUT = "B5HJ67H8"
SALT = "PETIR{in1_buk4n_fl4gny4}"
ANDROID_ID = "103add7c1337aad1"
IV = b"\x00" * 16
HEADER = b"PETIR"

key = hashlib.md5((USER_INPUT + SALT + ANDROID_ID).encode()).digest()

OUTPUT_DIR.mkdir(parents=True, exist_ok=True)
print("[+] key =", key.hex())

for enc_file in INPUT_DIR.glob("*.PETIR"):
    data = enc_file.read_bytes()
    ciphertext = data[len(HEADER):]
    plaintext = AES.new(key, AES.MODE_CBC, IV).decrypt(ciphertext)
    plaintext = unpad(plaintext, 16)
    original_name = base64.b64decode(enc_file.stem).decode()
    out_path = OUTPUT_DIR / original_name
    out_path.write_bytes(plaintext)
    print(f"[+] {enc_file.name} -> {out_path}")
```

Then the flag is in `Important.pdf`:

![](../assets/regen_7cfcbc894b.png)

**Flag:** `PETIR{rev3ng_t1p1s_t1p1s}`
