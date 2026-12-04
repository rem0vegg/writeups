# bitcoinnya pepeng dicuri | hard

*Pepeng has bitcoin, and then suddenly it's gone. Pepeng is confused. Help him find out how his bitcoin got stolen. Then try to recover the 12 mnemonic words from his cryptocurrency platform.*

**Flag format:** `PETIR{12 mnemonic words}`
Example: `PETIR{river_apple_matrix_candle_tiger_orange_planet_silver_garden_window_coffee_stone}`

**Attachment:** https://binusianorg-my.sharepoint.com/personal/owen_bong_binus_ac_id/_layouts/15/guestaccess.aspx?share=IQARq3SeQRogTpkNLFDV3h62AfOLnSPv9DbvQ72_TfC_G3s&e=cORE89 (3 `.ad1` files)
**Author:** wavess

**Solution:**

There are 3 `.ad1` files. I opened one with FTK Imager. In `C:\udin\Documents` there is `Default.rdp`. I opened it with [bmc-tools](https://github.com/anssi-fr/bmc-tools):

![](../assets/regen_7e9d3737a9.png)

From the bitmap, I can see that Mr. Pepeng uses the **Exodus** wallet.

Next, I found a memory dump, but its file type is ELF Core Dump, stored in the Windows Update temp storage (about 4 GB):

```
C:\Windows\SoftwareDistribution\Download\f0a03778abb5c41bc586947aa727d18e89ffcd21
```

To convert this core dump into a `.raw` memory dump, I found this script:

```python
from elftools.elf.elffile import ELFFile
src = "/mnt/d/ctf/2026_REGEN/aftermath/f0a03778abb5c41bc586947aa727d18e89ffcd21"
dst = src + ".raw"
with open(src, "rb") as f, open(dst, "wb") as out:
    elf = ELFFile(f)
    max_end = 0
    for seg in elf.iter_segments():
        if seg["p_type"] != "PT_LOAD":
            continue
        paddr = seg["p_paddr"]
        filesz = seg["p_filesz"]
        memsz = seg["p_memsz"]
        if filesz:
            out.seek(paddr)
            out.write(seg.data())
        if memsz > filesz:
            out.seek(paddr + memsz - 1)
            out.write(b"\x00")
        max_end = max(max_end, paddr + memsz)
    out.truncate(max_end)
print(f"done: {dst}")
print(f"final size: 0x{max_end:x} ({max_end} bytes)")
```

After that I got the `.raw` file. Since Mr. Pepeng uses the Exodus wallet, I just need to find `seed.seco` and `passphrase.json`.

![](../assets/regen_286d7e205d.png)

I got the virtual address, so I just dumped it. To find the passphrase, I ran `strings` with the keyword "passphrase":

![](../assets/regen_8e17ee847b.png)

The passphrase is `pepengoranghebat`:

![](../assets/regen_a7a819f450.png)

**Flag:**

`PETIR{dream_bargain_volcano_lumber_umbrella_cabin_double_wink_note_wealth_place_output}`
