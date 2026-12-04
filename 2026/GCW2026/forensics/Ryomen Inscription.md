# Ryomen Inscription

Given `cursed.raw` and `flag.enc`. I started by analyzing `cursed.raw` with Volatility3.

![](../assets/gcw_675798acbb.png)

There were several suspicious `.exe` files, and each one was followed by a `conhost.exe` process.

![](../assets/gcw_bdeeef02b1.png)

To narrow the scope, I scanned with `cmdscan` / `consoles`:

![](../assets/gcw_07f17aa8e9.png)

This showed a file called `decoy.ps1`. I dumped it:

![](../assets/gcw_b74ce8ff12.png)

![](../assets/gcw_d70c725366.png)

`decoy.ps1` adds noise to the process list using a list of names. But that list has one suspicious file that is excluded: `domain.exe`. I dumped `domain.exe` and asked Codex to reverse it (sorry if the Codex chat is unclear, it got compacted 🙂):

![](../assets/gcw_2d4798ecce.png)

![](../assets/gcw_93a3653b46.png)

![](../assets/gcw_ef2a333d65.png)

![](../assets/gcw_146a40f770.png)

![](../assets/gcw_24f120729a.png)

![](../assets/gcw_705c499258.png)

**Solver:**

```javascript
const fs = require("fs");
const crypto = require("crypto");
const dump = fs.readFileSync("pid.6740.dmp");
const carrier = Buffer.from("RZ7::ZsrESd3ocgIvmsGP0XTKqesN");
const tokenOffset = dump.indexOf(carrier);
if (tokenOffset === -1) {
  throw new Error("Carrier tidak ditemukan");
}
const rsp = tokenOffset - 0x108;
const key = dump.subarray(rsp + 0x5d0, rsp + 0x5d0 + 32);
const iv = dump.subarray(rsp + 0xe10, rsp + 0xe10 + 16);
const ciphertext = fs.readFileSync("flag.enc");
const decipher = crypto.createDecipheriv("aes-256-cbc", key, iv);
decipher.setAutoPadding(false);
const plaintext = Buffer.concat([
  decipher.update(ciphertext),
  decipher.final(),
]);
fs.writeFileSync("rage_decrypted.gif", plaintext);
console.log("key =", key.toString("hex"));
console.log("iv  =", iv.toString("hex"));
console.log("header =", plaintext.subarray(0, 6).toString("ascii"));
```

I edited the decrypted GIF with ezgif to get the frame that contains the flag:

![](../assets/gcw_d8cc3d90f9.png)

![](../assets/gcw_37e27aeada.png)

**Flag:** `GCW{5u7un4_m3m0ry_d15c0v3ry_2026}`
