### Summary
This lab looked at using variable length subnetting in Cisco Packet Tracer.

### Address Table
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-fa5a9c4b-7fff-3ccc-cd74-5112016dd256"><div dir="ltr" style="margin-left:-56.25pt;" align="left">

Network | Hosts | CIDR | Increment | Network Addr | First Usable | Last Usable | Broadcast
-- | -- | -- | -- | -- | -- | -- | --
Sales | 1200 | /21 | 8.0 | 172.16.0.0 | 172.16.0.1 | 172.16.7.254 | 172.16.7.255
Man | 612 | /22 | 4.0 | 172.16.8.0 | 172.16.8.1 | 172.16.11.254 | 172.16.11.255
Eng | 31 | /26 | 0.64 | 172.16.12.0 | 172.16.12.1 | 172.16.12.62 | 172.16.12.63
Acct | 24 | /27 | 0.32 | 172.16.12.64 | 172.16.12.65 | 172.16.12.94 | 172.16.12.95
HR | 10 | /28 | 0.16 | 172.16.12.96 | 172.16.12.97 | 172.16.12.110 | 172.16.12.111
NorthAm to Mumbai | 2 | /30 | 0.4 | 172.16.12.112 | 172.16.12.113 | 172.16.12.114 | 172.16.12.115

</div></b><!--EndFragment-->
</body>
</html>

### Tidbits
* I ran into an issue with switching to RIP V2, found out that I need to use\
`router rip
version 2`
* Remember to properly configure network connecting routers