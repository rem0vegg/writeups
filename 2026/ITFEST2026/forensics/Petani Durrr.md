# Petani Durrr

Given a pcap and an Android dump.

I analyzed the pcap first. I found HTTP traffic to `https://caviar-unmarked-shush.ngrok-free.dev/get_flag`. I opened the response, and it contained a hex string:

![](../assets/itfest_c3d2452598.png)

I decoded the hex and then applied ROT13. That gave the flag:

![](../assets/itfest_2e83b5bb4e.png)
