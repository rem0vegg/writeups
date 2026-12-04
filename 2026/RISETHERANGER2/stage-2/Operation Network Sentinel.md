# Operation Network Sentinel

**Q1:** `Bonitasoft`

I filtered HTTP first. Many requests went to a Bonita endpoint.

![](../assets/rtr_668ebdb982.png)

Then I checked `alerts.json` and searched for "Bonita". That gave the full name:

![](../assets/rtr_fbc9def993.png)

**Q2:** `Credential Stuffing`

I filtered HTTP with the POST method. Many requests were sent to `loginservice`.

![](../assets/rtr_62677922cf.png)

When I looked at the requests, the attacker tried different usernames and passwords. That is a sign of credential stuffing.

**Q3:** `CVE-2022-25237`

`alerts.json` shows a Bonitasoft Authorization Bypass CVE: `CVE_2022_25237`.

![](../assets/rtr_ccc6328280.png)

**Q4:** `i18ntranslation`

![](../assets/rtr_496ca7f444.png)

Still with the POST filter, if I scroll down, I can see the attacker inserted a string into the API URL.

**Q5:** `59`

I added `username` as a new column and filtered POST. I excluded the urlencoded value `install`, and only kept requests to the `loginservice` endpoint.

![](../assets/rtr_3716a808f6.png)

**Q6:** `seb.broom@forela.co.uk:g0vernm3nt`

![](../assets/rtr_afbcb4c657.png)

I sorted by the email value. Four credentials were tried many times with the same username and password.

**Q7:** `pastes.io`

After the threat actor logged in with those credentials, they used a string to exploit the RCE vulnerability. They then installed a script from `pastes.io`.

![](../assets/rtr_e71273a279.png)

**Q8:** `hffgra4unv`

![](../assets/rtr_0a993239dc.png)

Opening the link from Q7 gives a bash script that redirects the download to `pastes.io/raw/hffgra4unv`.

**Q9:** `/home/ubuntu/.ssh/authorized_keys`

Opening `pastes.io/raw/hffgra4unv` gives an `authorized_keys` file.

![](../assets/rtr_c6846c7ec8.png)

In the Q8 image, the script tries to replace the server's `authorized_keys` with the threat actor's `authorized_keys`.

**Q10:** `T1098.004`

![](../assets/rtr_5db17acf98.png)
