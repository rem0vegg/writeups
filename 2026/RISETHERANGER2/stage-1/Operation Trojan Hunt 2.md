# Operation Trojan Hunt 2

**Q1:** `19044`

To find the Windows build version, I ran the `windows.info` plugin in Volatility.

![](../assets/rtr_67e8edee5e.png)

**Q2:** `DESKTOP-38NVPD0`

![](../assets/rtr_28998e67b1.png)

I mounted the memory file with MemProcFS, went to the registry key `HKLM\SYSTEM\ControlSet001\Control\ComputerName\ActiveComputerName`, and opened `ComputerName.txt`.

**Q3:** `Data_Recovery.zip`

![](../assets/rtr_060de28a52.png)

I opened the `.ad1` file with FTK Imager, went to the Downloads folder, and found the zip folder.

**Q4:** `praetorial-gears.000webhostapp.com`

I extracted `History.db` from the local Google Chrome profile and opened it with DB Browser. That gave the source link the file was downloaded from.

![](../assets/rtr_357f8e28da.png)

**Q5:** `484`

From the memory capture, I ran the `windows.pslist` plugin to get the PID of the `Recover_Setup` process.

![](../assets/rtr_b66fb20787.png)

**Q6:** `C:\Users\John\Downloads\Data_Recovery\Recovery_Setup.exe`

![](../assets/rtr_7379f5a46e.png)

I opened the `.ad1` file with FTK again, went to user John's Download folder, and found the unzipped `Data_Recovery.zip`. That gave the full path.

**Q7:** `c34601c5da3501f6ee0efce18de7e6145153ecfac2ce2019ec52e1535a4b3193`

![](../assets/rtr_321a4a03ef.png)

I extracted `Recovery_Setup.exe` with FTK Imager, then got its SHA256 with `sha256sum`.

**Q8:** `2023-05-30 02:06:29`

I extracted the `Recover_Setup.exe` prefetch file from `C:\Windows\Prefetch` and parsed it with PECmd.

![](../assets/rtr_8913fa9409.png)

Then I opened it in Timeline Explorer (it was already in the output above, but I checked again to be sure).

![](../assets/rtr_abc37c9cbb.png)

**Q9:** `2`

![](../assets/rtr_5772f360ee.png)

Still in Timeline Explorer, I hovered over the RunCount bar and got `2`.

**Q10:** `IS-R7RFP.TMP`

![](../assets/rtr_4fc03d158b.png)

Still in Timeline Explorer, I hovered over Files Loaded and found another `.TMP` file.

**Q11:** `4`

![](../assets/rtr_f3af10b6c4.png)

**Q12:** `puk.php`

![](../assets/rtr_7acb44cbc8.png)

I filtered the malicious IP from the VirusTotal Contacted URLs, then filtered for HTTP. The app inserts `fuckingdllENCR.dll` when it accesses `puk.php`.

**Q13:** `Final Recovery v3.0.7.0325`

I ran `Recover_Setup.exe` in a sandbox environment. The malware dropped a note named `readme.txt` that contained the real name and version of the program.

![](../assets/rtr_587a71d1da.png)
