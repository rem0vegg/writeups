# Nakal | easy

*Just finished making a website and someone already attacked it, and they even stole important files. You really have to be careful when studying Cyber Security at Binus.*

**Attachment:** `chall.zip`
**Author:** ud1npebe

**Solution:**

This challenge gives `access.log` and an encrypted `dumped.bin`. I analyzed the log and found a suspicious command, which seems to be base64-encoded:

![](../assets/regen_7ec54d740f.png)

If I decode all the base64 strings together, it doesn't decode. So I sliced them and decoded each part. Long story short, the command encrypts a PNG with `aes-128-cbc` using `-salt` and `-pbkdf2`. I got part of the passphrase from it, so I decrypted the file:

![](../assets/regen_5c2800ca12.png)

![](../assets/regen_0617818236.png)

![](../assets/regen_ccde2cb091.png)

**Flag:** `PETIR{h4yo_s14p4_yg_kemaren_m0kel}`
