# tidak terurut (Unordered)

Given `chall.ad1` and `chall.ad2`. I started by analyzing `chall.ad1` with FTK Imager. Two things stood out:

- `Users\millkywaay\Desktop` contains `maybeclue.exe`
- `Users\mullkywaay\Documents\flag` contains deleted flag artifacts: `flag_2.dat`, `flag_3.dat`, `flag_4.dat`, and `flag_5.dat`

I analyzed `maybeclue.exe` next. I ran `pyinstxtractor` on it, and it worked:

![](../assets/gcw_1d3234451b.png)

Then I analyzed `mw.pyc` with PyLingual:

![](../assets/gcw_138442cd54.png)

It had nothing important. But when I looked at the icon of `maybeclue.exe`:

![](../assets/gcw_3bcac3b483.png)

The icon gives an order: flag 5 → 4 → 2 → 3. I then looked at the deleted flag artifacts and linked them to this clue. The hexdump of `flag_5.dat` and `flag_3.dat` shows that both are the header and trailer of a PDF file:

![](../assets/gcw_58e0c9dce0.png)

![](../assets/gcw_07f2c5b808.png)

I assumed that 4 and 2 are the body of the PDF. So I merged all the flag artifacts in the order from the icon and saved the output as a PDF:

![](../assets/gcw_2d7e4d7c19.png)

Here is the flag:

![](../assets/gcw_4cc15944c7.png)

**Flag:** `GCW{tH3_cAch3d_FAc3_r3bu1ld5_thE_trUTh}`
