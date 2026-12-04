# durja otw magang

Given `chall.img`.

I started with Autopsy and found an encrypted drive:

![](../assets/itfest_f7fe079a67.png)

Then I extracted the drive image:

![](../assets/itfest_476ca9df30.png)

Next I checked the logs in `/var/log`. `dpkg.log` shows that `cryptsetup` was installed at `2026-08-04 16:35:44`.

![](../assets/itfest_854c876efc.png)

I checked other folders like `home`, `mnt`, and `tmp`, but found nothing. In `/root` there is a hidden file named `.m`, with a timestamp not long after `cryptsetup` was installed. I extracted it.

Because I am bad at reverse engineering, I gave `.m` to Claude (sorry admin, I forgot to put it in the CTF): https://claude.ai/share/816cfb39-712c-4374-8849-81b29d8d9a9f

The Claude chat explains what the program does. The main thing I needed was the passphrase to decrypt the encrypted drive.

When I tried the passphrase from Claude, it failed:

![](../assets/itfest_a7b0da4adb.png)

After re-checking the flow and logic, I searched Autopsy for the strings `stolen` and `.mnt`. Both point to the same file: `syslog`.

![](../assets/itfest_b304e449b3.png)

![](../assets/itfest_8247065af1.png)

I extracted it and analyzed the file:

![](../assets/itfest_7ddd0ea673.png)

It turned out that this is not the real syslog.

![](../assets/itfest_cfee066ae6.png)

![](../assets/itfest_5ec44b7f13.png)

The header has a fake log, but after it there is an ELF Core Dump signature. So I extracted that part as a file.

![](../assets/itfest_05d0dd4a66.png)

The BuildID matches. Then I checked the key array offsets from `.m` against this ELF file:

![](../assets/itfest_638833e862.png)

Array B is similar but differs at the end. Array A is no longer 0.

![](../assets/itfest_84082ffa1e.png)

![](../assets/itfest_14925fe8fa.png)

After I got the key, I tested opening the encrypted partition:

![](../assets/itfest_ab23c25a1f.png)

The key was correct. I mounted the partition and got the flag:

![](../assets/itfest_5e75329e7f.png)

**Flag:** `ITFest2026{sec_eng_bravo_4th_place_lmitd_top_1_region_cbc_rev_role_olivia_big_congratulations_top_solver}`

https://claude.ai/share/816cfb39-712c-4374-8849-81b29d8d9a9f
