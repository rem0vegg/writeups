# pppnnnggg | easy

*Uh, please do something to this file. Don't overthink it, just do it so it doesn't turn into weird stuff.*

**Attachment:** `challenge.jpg`
**Author:** arenaru

**Solution:**

The challenge gives `challenge.jpg`, but it fails to open. I checked its metadata first:

![](../assets/regen_af21399d54.png)

It warns that the PNG magic number has no IHDR. I also checked and there is no IDAT or IEND. So I changed the magic number to the JPG one:

![](../assets/regen_d19958f6b8.png)

![](../assets/regen_f9542fa53c.jpeg)

The result looks like this. Then I ran `exiftool`, but this time the image's width and height differ from the EXIF width and height. So I replaced the 4 bytes after `ff c0 00 11 08` with `08 c5 06 33` (2245x1587):

![](../assets/regen_a9692becdd.png)

The result:

![](../assets/regen_9780c1eede.png)

**Flag:** `PETIR{ee33aaa44}`
