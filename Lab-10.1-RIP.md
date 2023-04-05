# Summary
In this lab we built on our knowledge of routing methods by exploring RIP v2 in Cisco Packet Tracer.

# Tidbits
* To configure a Cisco router to use Ripv2 follow the steps below <br/>
```
enable
configure terminal
router rip
version 2
network NETWORK TO ADD TO RIP
```
* You can show routing tables with `show ip route`
* RIP packets contain the net address, subnet mask, next hop, and number of hops.

# Troubleshooting
At first I mistakenly configured RIP v1 instead of v2. I also accidentally deleted the configuration for R1 and had to reconfigure the entire router.