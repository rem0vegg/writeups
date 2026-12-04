# Operation Silent Powershell

![](../assets/rtr_26fb3aecea.png)

**Q1:** `2024-11-06 01:57:54`

![](../assets/rtr_c5e968502f.png)

![](../assets/rtr_dc7f9603b6.png)

![](../assets/rtr_ee1bff63dc.png)

**Q2:** `filesuneedtodownload.s3.eu-north-1.amazonaws.com`

![](../assets/rtr_c6de33ec97.png)

![](../assets/rtr_e618a794e5.png)

**Q3:** `de733beed85f39605fcdea42dddee190506424f2`

I parsed `Amcache.hve` with AmcacheParser and opened it in Timeline Explorer.

![](../assets/rtr_997560f793.png)

![](../assets/rtr_af9aa04b6f.png)

**Q4:** `https://github.com/gentilkiwi/mimikatz/archive/refs/heads/master.zip`

![](../assets/rtr_e3639a1df2.png)

I opened the Windows Defender Support log at `C:\ProgramData\Microsoft\Windows Defender\Support\MPLog-20241029-115405.log`.

![](../assets/rtr_8be38f88a7.png)

**Q5:** `TEAMSUPDATE.BAT`

I parsed the `TeamsUpdater.exe` prefetch and opened it in Timeline Explorer, then hovered over Files Loaded.

![](../assets/rtr_780f4f3cae.png)

![](../assets/rtr_a86ca4a0a6.png)

**Q6:** `60003`

![](../assets/rtr_12c9521feb.png)

I parsed `SRUDB.dat` (at `C:\Windows\System32\sru\SRUDB.dat`) with SrumECmd, opened it in Timeline Explorer, and filtered for `TeamsSetup`.

![](../assets/rtr_80a1192684.png)

**Q7:** `https://filebin.net/archive/0rkhisv2iq4slveo/kape.zip`

I opened `WebCacheV01.dat` with IECacheView. There was a zip folder downloaded from S3.

![](../assets/rtr_251381fb48.png)

![](../assets/rtr_e2149e6402.png)

**Q8:** `TeamsUpdater`

I opened the SOFTWARE hive with RegistryExplorer and went to `TaskCache`.

![](../assets/rtr_949cf69dad.png)

**Q9:** `{A4F7ED3E-E7CD-4539-8E79-D73B568FC298}`

The Q8 image also shows the GUID of the task.

![](../assets/rtr_84a2d9e08e.png)

**Q10:** `powershell.exe -ExecutionPolicy Bypass -WindowStyle Hidden -File C:\Users\Eli\AppData\Local\Temp\Teams.ps1`

The Q8 image also shows the command that runs when this task starts.

![](../assets/rtr_6445656b58.png)

**Q11:** `192.168.137.132:443`

I extracted the resident file from the MFT with `MFTECmd -f "$MFT" --dr --csv "output"`. That gave `Teams.ps1`. Then I decoded its base64 string.

![](../assets/rtr_22c91d486c.png)

![](../assets/rtr_b83c0a3635.png)

That gives the IP and port.

![](../assets/rtr_6036a03e35.png)

**Q12:** `Employees_Contact_Info.pdf`

![](../assets/rtr_6d6121907f.png)

I checked the PowerShell history (`ConsoleHistory.txt`) at `C:\Users\Eli\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine`.

![](../assets/rtr_4c0698b6ed.png)

**Q13:** `balikvar@laffa.com`

I used this script to parse `Windows.edb`:

```python
from dissect.esedb import EseDB
db = EseDB(open("Windows.edb", "rb"))
table = db.table("SystemIndex_PropertyStore")
for record in table.records():
    try:
        path = record.get("4447-System_ItemPathDisplay")
        summary = record.get("4625-System_Search_AutoSummary")
        if path and summary:
            print(f"\n{'='*60}")
            print(f"File: {path}")
            print(f"Content:\n{summary}")
    except:
        pass
```

![](../assets/rtr_299c0ee187.png)

![](../assets/rtr_0645141fd5.png)

**Q14:** `2024-11-06 02:16:50`

I parsed `Security.evtx` with EvtxeCmd, opened it in Timeline Explorer, and filtered for EventID 1102 (Audit Log Cleared).

![](../assets/rtr_e75e79f4ce.png)

![](../assets/rtr_847a411b15.png)

**Q15:** `KAPE`

Q7 already showed that the threat actor installed the artifact parser KAPE.

![](../assets/rtr_5f09222dfe.png)

**Q16:** `blackrose`

![](../assets/rtr_85f66abb5e.png)
