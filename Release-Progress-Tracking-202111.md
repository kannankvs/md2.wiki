# 202106 Features Tracking
Please scroll right to see additional information (SAI, Priority & Description)

Go back to [Roadmap Page](https://github.com/Azure/SONiC/wiki/Sonic-Roadmap-Planning)

| Feature| HLD<br/>Review<br/>Date | Owner| Code<br>Review<br>Owner| Code<br>Review<br>Date | Code PR<br>Status |SAI Change | Priority/Conf<br>(High/Low) | Description   | 
| ------ | ------- | -----|---------| ------------ | ------- |------- |------- |------|
| PINS |   |Intel,<br> Google | | | | | |PINS (P4 Integrated Network Stack), a P4Runtime (P4RT) based SDN interface for SONiC |
| Class-Based Forwarding |   |Metaswitch<br>(MSFT) | | | | | |Policy-based tunnel selection |
| Next hop split|   |Metaswitch<br>(MSFT) | | | | | |Split next hop groups out of routing table (back-compatibly). |
| Support for passing IS-IS, LDP and MicroBFD packets to CPU|   |Metaswitch<br>(MSFT) | | |  | | | Adding new protocols to supported hostif trap types|
| EXP to TC QoS maps|   |Metaswitch<br>(MSFT) | |  | | | |Support for further QoS map type |
| 100% SONiC YANG model|   |MSFT | |  | | | |Build a full and complete YANG model for SONiC configDB |
| (Test) Deprecating Python2 platform daemons|   |MSFT | |  | | | |All platform daemons will run using Python 3. Python 2 support will be removed. Vendors must build and install Python 3 sonic-platform packages. <br> Question: Will there be new platform APIs to be added in 202111? @Guohan to confirm |
| MACSEC enhancement: primary & fallback case|   |MSFT |  | | | | |MACsec can enable primary and fallback Connectivity Association Keys(CAK) at a same time. Meanwhile the primary and fallback key can be switched or replaced without any outage. |
| DHCP support IPv6 support |   |MSFT | |  | | | | |
| New branch creation for Debian11|   |MSFT |  | | | | | Create initial testing image and Debian 11 branch for community to integrate with respective platform drivers, SAI etc.|
| SONiC fanout support|   |MSFT |  | | | | |Change fanout switch o.s to SONiC |
| Overlay ECMP|   |MSFT | | |  | | | Support overlay ECMP for Vxlan, route will be sent to multiple tunnels requiring ECMP support|
| ACL UDF |   |MSFT | | |  | | | Support user defined fields in ACL. <br> Comment: Please align with Nvidia team as dynamic policy based hashing requires changes to edit flow. |
| CLI level authorization|   |MSFT | | |  | | |Fine grain access control at CLI level using TACACs  |
| Sonic IPSEC support|   |Intel | | | |  | |IPSEC vpn tunnels for secure & route traffic between sites  |
| SRv6 support (Cntd)|   |Intel,<br>Alibaba  | | |  | | |SRv6 support for dataplane  |
| SONIC NAT Scaling|   |Intel | | | |  | | Dis implementation in the kernel can be added for NAT|
| EVPN VXLAN  for platforms using P2MP tunnel based L2 forwarding|   |Nvidia | | |  | | |PR[806](https://github.com/Azure/SONiC/pull/806) <br>Question: <br>1.	Vxlan multicast support, is it included? Not at the moment <br>2.	What is the usecase of p2mp vxlan & is Ingress replication used? Refer PR (806)<br>3.	L2VNI is it included? |
| Dynamic Policy Based Hashing |   |Nvidia | | |  | | |Static policy based hashing is supported, dynamic policy based hashing with edit flow is being added |
| VXLAN src port configuration |   |Nvidia | |  | | | |Controlling the fixed/hash Bits and port range |
| Automatic techsupport and core dump creation|   |Nvidia | | |  | | |Triggered by a failure |
| Upgrade  SONiC init flow|   |Nvidia | | |  | | |Utilize query statistics SAI API  |
| Align crmorch with sai_object_type_get_availability|   |Nvidia | | |  | | |Will not require a new SAI API, but vendors will have to implement this API for using this functionality  |
| Host interface trap counter|   |Nvidia | | |  | | | ARP, DHCP, LLDP|
| Generic  counters (Flow counters)|   |Nvidia | | |  | | | [SAI-Proposal-Generic-Counters](https://github.com/opencomputeproject/SAI/blob/master/doc/SAI-Proposal-Generic-Counters.md)|
| System with zero port support|   |Nvidia | |  | | | | |
| One line command to extract multiple DBs info of a SONiC component |   |Nvidia | | |  | | | Infrastructure enhancement for debuggability. Debug command to retrieve config, application and ASIC DBs per component  |
| BRCM contribution List|   |BRCM | | |  | | ||
| DELL contribution List |   |Dell | | |  | | | |