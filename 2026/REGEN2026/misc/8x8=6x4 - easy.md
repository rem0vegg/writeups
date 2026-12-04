# 8x8=6x4 | easy

*u must look deeper*

**Attachment:** https://drive.google.com/drive/folders/1Ub9oGf-kANMXHTw5XQmpEhxbJlQ6kAa5?usp=sharing
**Author:** arenaru

**Solution:**

We are given `secret.wav`. I checked its metadata with `exiftool`, found a base64 string, and decoded it.

![](../assets/regen_bd11f2aeda.png)

The decoded text says to look at the author's profile, and there are clues: **DEEP** and **SOUND**. That reminds me of **DeepSound**, an audio steganography tool that hides data inside audio files.

![](../assets/regen_7d48a742a1.png)

I checked the Discord profile of the challenge author. The About Me section has Morse code, so I translated it.

![](../assets/regen_f62d5fbf71.png)

I assumed the Morse result is the password to decrypt `secret.wav` with DeepSound. It was correct, and it gave `flag.txt`:

![](../assets/regen_b793d010f3.png)

**Flag:** `PETIR{1nt1ny4_k4c4m4t4_m4m4_ud4hl4hhhhh}`
