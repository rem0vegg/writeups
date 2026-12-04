# Kocak geming | easy

*A local startup wants to secure its important files and hands them to an IT intern. To look safe, he chooses the longest key. The file is processed gradually with AES-CBC, piece by piece, where each part depends on the previous result. Unfortunately, he makes a fatal mistake: 2 things that should be secret are placed at the start of the file.*

*Kocak Gemink. 🤯*

**Attachment:** `encrypted.bin`
**Author:** meezchy

**Solution:**

This is the file header:

![](../assets/regen_b6a6762007.png)

The description says the file is processed with AES-CBC, so I need a key and an IV. The last sentence says two secret things are placed at the start. The header has 384 bits of `0` and `1` characters. I assumed the first 256 bits are the key, the next 128 bits are the IV, and everything after bit 384 is ciphertext. Then I asked an AI to write the script:

```python
import sys
from Crypto.Cipher import AES

def bits_to_bytes(bits: str) -> bytes:
   return int(bits, 2).to_bytes(len(bits) // 8, byteorder='big')

def decrypt_file(input_path: str, output_path: str):
   with open(input_path, 'rb') as f:
       data = f.read()
   key = bits_to_bytes(data[:256].decode('ASCII'))
   iv  = bits_to_bytes(data[256:384].decode('ASCII'))
   ciphertext = data[384:]
   print(f"[*] Key (hex): {key.hex()}")
   print(f"[*] IV  (hex): {iv.hex()}")
   plaintext = AES.new(key, AES.MODE_CBC, iv).decrypt(ciphertext)
   with open(output_path, 'wb') as f:
       f.write(plaintext)
   print(f"[+] Selesai! Disimpan ke: {output_path}")

if __name__ == "__main__":
   if len(sys.argv) < 3:
       print("Usage: python3 decrypt.py <input_file> <output_file>")
       sys.exit(1)
   decrypt_file(sys.argv[1], sys.argv[2])
```

After running the script, the decrypted file turned out to be a PNG, so I just changed the extension to `.png`:

![](../assets/regen_82b3948684.png)

**Flag:** `PETIR{In7iny4_K4ca_Mata_M4mA_ud4h1a}`
