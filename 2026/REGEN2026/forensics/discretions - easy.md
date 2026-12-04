# discretions | easy

*not discrete, but discreet maths*

**Flag format:** `PETIR{omg_is_this_a_flag}`
**Attachment:** `Dismath_Quantifiers_Assigment.docx`
**Author:** snakebyte

**Solution:**

The challenge gives a `.docx`. I analyzed it with `oleid`, and there is an external relationship with High risk pointing to https://github.com/f1ndm3e/dismath-assignment/blob/main/dismath%20assignment.dotm

![](../assets/regen_33bbf2ba98.png)

I analyzed that `.dotm` file with `oleid` again, and it contains a macro. I checked the macro with `olevba`:

![](../assets/regen_964ce1fcc9.png)

The macro has a hex-encoded string. When joined, it is a Google Drive link to download `flag.zip`, which is encrypted with a password:

![](../assets/regen_98406f809a.png)

![](../assets/regen_66747b5227.png)

Then I checked `document.xml` in the `.dotm` and found this text:

> In plain sight the message rests, yet deeper still the secret stays. This is the key, though not what one thinks. Not in the line, but in its dress.

Then I looked at the fonts folder. There are many obfuscated `.ttf` files:

![](../assets/regen_64560502d2.png)

I checked which font the file uses. It turns out to be **Shehroz**, with `font8.odttf` and `font9.odttf`:

![](../assets/regen_2f4abcf28d.png)

I asked AI about it, and it said: *"ODTTF Obfuscation (ECMA-376). The `.odttf` format is a normal TrueType/OpenType font, but the first 32 bytes are XORed with a key derived from the font's GUID."*

So I asked AI to write a deobfuscation script:

```python
import uuid
g = uuid.UUID('{B819BDCF-0033-42AC-9676-6A11959CA4D5}')
# bytes_le = little-endian representation (16 bytes)
# then reversed
key = bytes(reversed(g.bytes_le))
with open('font8.odttf', 'rb') as f:
    data = bytearray(f.read())
# XOR only the first 32 bytes, cycling the 16-byte key
for i in range(32):
    data[i] ^= key[i % 16]
# Now data is a valid TTF/OTF
with open('shehroz8.ttf', 'wb') as f:
    f.write(data)
```

After that I got the deobfuscated TTF. I checked all the characters in the font with https://fontdrop.info/#/?darkmode=true

![](../assets/regen_ca70194d0e.png)

There is a password: `C0ngra4ts_Gng!!!!`. I used it to extract `flag.zip` and open `flag.txt` to get the flag:

![](../assets/regen_954b5b360d.png)

**Flag:** `PETIR{m4croh4rd_4nd_w3ird_f0nts_uwu_owo}`
