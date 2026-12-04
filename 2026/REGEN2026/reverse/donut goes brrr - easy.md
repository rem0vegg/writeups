# donut goes brrr | easy

*donut spin haha funni also j.co > krispy kreme & dunkin*

**Flag format:** `PETIR{donut_donut}`
**Attachment:** `donut.zip`
**Author:** snakebyte

**Solution:**

I ran the program and it showed a spinning ASCII-art donut.

![](../assets/regen_ba860b921b.png)

Then I ran `objdump` on the file and found a hex-like string in `.rodata`:

![](../assets/regen_0101b6daa4.png)

Next I decoded the hex:

![](../assets/regen_2349c88c0b.png)

It looks like a flag format, but scrambled or ciphered. So I decoded it with ROT13:

![](../assets/regen_171e83d03e.png)

**Flag:** `PETIR{mmmm_3d_ascii_d0nut_g0es_brRrRrRr}`
