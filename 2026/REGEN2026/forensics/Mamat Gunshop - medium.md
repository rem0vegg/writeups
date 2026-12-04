# Mamat Gunshop | medium

*On February 22, 2026, someone logged in as root over SSH. The next day, their server credentials were changed. But before that, they analyzed their server. Everything looked normal and nothing was suspicious, but they said there is a package/dependency installed on the server that was not checked and validated that day. Analyze the installed packages and find what the threat actor may have used it for.*

**Attachment:** https://drive.google.com/file/d/1B35uCl57Ee1BsspKY4Ac7O69-NKRAVxi/view?usp=drive_link
**Author:** ud1npebe

**Solution:**

The file is `MamatGunshop.ova`. I extracted it, which produced `MamatGunshop-disk001.vmdk` and `MamatGunshop.ovf`. Then I mounted the `.vmdk`:

![](../assets/regen_d1a4001642.png)

After mounting, I re-read the description: "there is a package/dependency installed on the server that was not checked and validated that day." So I checked which packages were installed in `/var/log/apt/history.log`:

![](../assets/regen_56cabca360.png)

One package looks suspicious: `attr`, which gets or sets extended attributes on an object. So I checked all files and folders for extended attributes. In `/home/mamat/.script.sh` there is an attribute `user.notes` with a base64 value. I decoded it and got the flag:

![](../assets/regen_8f3903381b.png)

**Flag:** `PETIR{sepandai_pandainya_tupai_melompat_pasi_akan_sesekali_ke_warung_untuk_ngopi}`
