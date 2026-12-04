# Operation Silent Breach

**Q1:** `162.252.172.54`

![](../assets/rtr_076237bd24.png)

In the Endpoints statistics, I sorted by the number of bytes sent. Then I matched the result with the constraints in the question.

**Q2:** `9b8ffdc8ba2b2caa485cca56a82b2dcbd251f65fb30bc88f0ac3da6704e4d3c6`

I checked HTTP and found an interesting request:

![](../assets/rtr_746b80ed47.png)

![](../assets/rtr_d306d607ba.png)

The server's response says `content-type: gif`. But in TCP Reassembled, the file is actually a PE file. I downloaded it and uploaded it to VirusTotal to get the hash.

![](../assets/rtr_583e53725c.png)

**Q3:** `Pikabot`

![](../assets/rtr_e1b98bde64.png)

**Q4:** `2023–05–19 14:01:21`

![](../assets/rtr_7e882ef097.png)

**Q5:** `2078, 2222, 32999`

![](../assets/rtr_ddc27ec19a.png)

I checked the Destination and Ports statistics, then filtered `ssl`. That gave the ports the malware used.

**Q6:** `Pyopneumopericardium`

I filtered for IP and port 2078 in self-signed TLS traffic.

![](../assets/rtr_379a06adc2.png)

In the packet details, the certificate subject shows the `id-at-localityName`.

![](../assets/rtr_c2b9adcecf.png)

**Q7:** `2023-05-14 08:36:52`

![](../assets/rtr_2b691c0719.png)

Still in the packet details, I went to the validity section, where `notBefore` is listed.

**Q8:** `steasteel.net`

![](../assets/rtr_927da2e893.png)

I filtered `dns`. There were many long, changing subdomains, which is a sign of DNS tunneling. The domain used is `steasteel.net`.
