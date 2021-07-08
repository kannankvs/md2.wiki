# 202106 Features Tracking
Please scroll right to see additional information (SAI, Priority & Description)

Go back to [Roadmap Page](https://github.com/Azure/SONiC/wiki/Sonic-Roadmap-Planning)

| Feature| HLD<br/>Review<br/>Date | Owner| Code<br>Review<br>Owner| Code<br>Review<br>Date | Code PR<br>Status |SAI Change | Priority/Conf<br>(High/Low) | Description   | 
| ------ | ------- | -----|---------| ------------ | ------- |------- |------- |------|
| PINS | July 15 |Intel,<br> Google | Microsoft,<br> Intel,<br> ONF | Aug 30 | |Yes | |PINS (P4 Integrated Network Stack), a P4Runtime (P4RT) based SDN interface for SONiC |
| Class-Based Forwarding | July 7 |Metaswitch<br>(MSFT) | | Aug 30 | |Yes,<br>Class-Based Forwarding by j-bos PR [1193](https://github.com/opencomputeproject/SAI/pull/1193) | |Policy-based tunnel selection |
| Next hop split| Done  |Metaswitch<br>(MSFT) | BRCM | July 30 | | No | |Split next hop groups out of routing table (back-compatibly). |
| Support for passing IS-IS, LDP and MicroBFD packets to CPU| N/A (trivial 2 line code change to map to new SAI values)  |Metaswitch<br>(MSFT) | | July 30 |  |Yes (ISIS trap support for SAI [1238](https://github.com/opencomputeproject/SAI/pull/1238) · opencomputeproject/ SAI@68be575   is merged, Trap type changes by dkourkouzelis · [1258](https://github.com/opencomputeproject/SAI/pull/1258) · opencomputeproject/ SAI (github.com) is ready to merge) | | Adding new protocols to supported hostif trap types|
| EXP to TC QoS maps| Aug 30  |Metaswitch<br>(MSFT) | | Sep 30 | | No | |Support for further QoS map type |
| 100% SONiC YANG model|   |MSFT | MSFT/<br>YANG WG |  | | No | |Build a full and complete YANG model for SONiC configDB |
| (Test) Deprecating Python2 platform daemons|   |MSFT | |  | |N/A | |All platform daemons will run using Python 3. Python 2 support will be removed. Vendors must build and install Python 3 sonic-platform packages. <br> Question: Will there be new platform APIs to be added in 202111? @Guohan to confirm |
| MACSEC enhancement: primary & fallback case|   |MSFT |BRCM<br>Juniper | | |No | |MACsec can enable primary and fallback Connectivity Association Keys(CAK) at a same time. Meanwhile the primary and fallback key can be switched or replaced without any outage. |
| DHCP support IPv6 support |   |MSFT | |  | | | | |
| New branch creation for Debian11|   |MSFT | MSFT | | |No | | Create initial testing image and Debian 11 branch for community to integrate with respective platform drivers, SAI etc.|
| SONiC fanout support|   |MSFT |TBD  | | | No| |Change fanout switch o.s to SONiC |
| Overlay ECMP|   |MSFT | | |  |No (use existing, vendors to implement) | | Support overlay ECMP for Vxlan, route will be sent to multiple tunnels requiring ECMP support|
| ACL UDF |   |MSFT | | |  |No (use existing, vendors to implement) | | Support user defined fields in ACL. <br> Comment: Please align with Nvidia team as dynamic policy based hashing requires changes to edit flow. |
| CLI level authorization|   |MSFT | | |  | | |Fine grain access control at CLI level using TACACs  |
| Sonic IPSEC support|   |Intel | | | | Yes, discussed SAI subgroup | |IPSEC vpn tunnels for secure & route traffic between sites  |
| SRv6 support (Cntd)|   |Intel,<br>Alibaba  | | |  | | |SRv6 support for dataplane  |
| SONIC NAT Scaling|   |Intel | | | |  | | Dis implementation in the kernel can be added for NAT|
| EVPN VXLAN  for platforms using P2MP tunnel based L2 forwarding| July 6: Ready for review  |Nvidia | | |  | | |PR[806](https://github.com/Azure/SONiC/pull/806) <br>Question: <br>1.	Vxlan multicast support, is it included? Not at the moment <br>2.	What is the usecase of p2mp vxlan & is Ingress replication used? Refer PR (806)<br>3.	L2VNI is it included? |
| Dynamic Policy Based Hashing |   |Nvidia | | |  | | |Static policy based hashing is supported, dynamic policy based hashing with edit flow is being added |
| VXLAN src port configuration |   |Nvidia | |  | | | |Controlling the fixed/hash Bits and port range |
| Automatic techsupport and core dump creation| July 6: Ready for review |Nvidia | | |  | | |Triggered by a failure |
| Upgrade  SONiC init flow|   |Nvidia | | |  | | |Utilize query statistics SAI API  |
| Align crmorch with sai_object_type_get_availability|   |Nvidia | | |  |No | |Will not require a new SAI API, but vendors will have to implement this API for using this functionality  |
| Host interface trap counter|   |Nvidia | | |  | | | ARP, DHCP, LLDP|
| Generic  counters (Flow counters)|   |Nvidia | | |  | | | [SAI-Proposal-Generic-Counters](https://github.com/opencomputeproject/SAI/blob/master/doc/SAI-Proposal-Generic-Counters.md)|
| System with zero port support|   |Nvidia | |  | | | | |
| One line command to extract multiple DBs info of a SONiC component |   |Nvidia | | |  | | | Infrastructure enhancement for debuggability. Debug command to retrieve config, application and ASIC DBs per component  |
| BRCM contribution List|   |BRCM | | |  | | ||
| DELL contribution List |   |Dell | | |  | | | |