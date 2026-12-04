# Traitor

Given `chall.ad1`, a Windows disk dump.

There are two users: `bagas` and `bagassetyadi`. I started with `bagas` and found a `Notes.txt` with this content:

![](../assets/itfest_202e1b91a0.png)

The dump has the Windows folder but not the important artifacts like Prefetch or winevt. I checked AppData and found 3 Google Chrome profiles: `Default`, `Profile 1`, and `Profile 2`.

![](../assets/itfest_decaee8d35.png)

After checking all three, `Profile 1` stood out. Its History has `internal_document.pdf`, saved in the Downloads folder, but when I checked again it looked deleted:

![](../assets/itfest_09cda1f892.png)

There is also a saved `Login Data` file:

![](../assets/itfest_295b684776.png)

Chrome's `Login Data` is encrypted with DPAPI, so we can decrypt it using the flow below:

![](../assets/itfest_46bf567cd3.png)

To decrypt it, we need the masterkey. The masterkey comes from the prekey, which needs the user's SID (`%User%/AppData/Roaming/Microsoft/Protect/S-1-xxx`) and a password. The password can be found by carving the NTLM hash from the SAM file and brute-forcing it with a wordlist:

![](../assets/itfest_471d56f655.png)

![](../assets/itfest_5f776099e2.png)

![](../assets/itfest_1a6f676e8b.png)

![](../assets/itfest_40606221f4.png)

After logging in, `history.php` shows `internal_document.pdf`, which was deleted. But opening it needs a password:

![](../assets/itfest_16f361073a.png)

I used the password from Claude, but in lowercase, because one point in `Notes.txt` said so. So it became `malachite`. This opened the file and gave the flag:

![](../assets/itfest_d83034b0e1.png)

**Flag:** `ITFest26{6a669d1d-7e5c-83ec-8334-1e95e2328909}`

**References:**
- https://www.kunalganglani.com/blog/chrome-master-key-info-stealer-malware
- https://github.com/skelsec/pypykatz/wiki/dpapi
- https://github.com/skelsec/pypykatz/wiki/dpapi-prekey-command
- https://github.com/skelsec/pypykatz/wiki/dpapi-masterkey-command
- https://claude.ai/share/b8db2074-3ba8-4cb6-a018-4b8a257478b9
