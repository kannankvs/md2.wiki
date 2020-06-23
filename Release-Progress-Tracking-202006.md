We track the progress of 202006 release in detail here. 

| Feature                                                 | HLD<br/>Review<br/>Date | Owner| Code<br>Review<br> Owner| Code<br>Review<br>Date | 202006  Release | PR Link & Status of PR                                                     |
| ------------------------------------------------------- | --------------------- | -----------|-----------| ------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| [AAA improvement ](https://github.com/Azure/SONiC/pull/541/files#diff-0fe927c97d0445fd919a2316bd0c5aa7) | 04/07/20     | Dell   |  |   |  Yes |PR not available till 06/30|
| ACL-based rate limiting, Mirroring, L2  |      | BRCM|  |   | No  |Moving to Backlog|
| [BFD SW 100ms interval from FRR](https://github.com/Azure/SONiC/pull/383/files#diff-93861062eace24add663831081adefc8)| Done     | BRCM   | MSFT<br>MLNX|   |Yes| [3838](https://github.com/Azure/sonic-buildimage/pull/3838) - change requested;<br>[5197](https://github.com/FRRouting/frr/pull/5197) - FRR merge|
| Build Improvements |  10/29/19| BRCM| Dell| |Yes | [3292](https://github.com/Azure/sonic-buildimage/pull/3292)  -   Closed. New PR number is unknown<br>[4117](https://github.com/Azure/sonic-buildimage/pull/4117) - Merged<br>[4425](https://github.com/Azure/sonic-buildimage/pull/4425) - Merged |
| Bulk API for route   |      | MSFT   |  |   |   |  |
| Config Replace  | 04/07/20     | BRCM|  |   | No |Moving to Backlog |
| Consistent ECMP support  | 04/28/20     | MSFT|  |   |   |  |
| Container warm restart (BGP/TeamD/SWSS/SyncD)    |      | MSFT|  |   |   |  |
| [D-Bus to Host Communications](https://github.com/Azure/SONiC/pull/541/files#diff-0fe927c97d0445fd919a2316bd0c5aa7)  | 04/14/20     | Dell|  |   | Yes |Dell is targeting PR to be raised by 06/26|
| Debian 10 upgrade, base image,driver     |      | MSFT<br>MLNX<br>BRCM   |  |   | Yes |[145](https://github.com/Azure/sonic-linux-kernel/pull/145) - Ready for approval<br> [4711](https://github.com/Azure/sonic-buildimage/pull/4711) - Request for review|
| Dynamic headroom calculation      |   Ready for review   |    |  |   |   |  |
| [Dynamic port break](https://github.com/zhenggen-xu/SONiC/blob/1ef4fd1143ef6014d6fd14b431a36a5d201599f1/doc/dynamic-port-breakout/sonic-dynamic-port-breakout-HLD.md)|     |  LNKD  |  |   | Yes|many files, 95% will be able to check in  |
| [Egress shaping (port, queue)](https://github.com/Azure/SONiC/blob/41e55d2762e9267454a4910b42a1eb7ad07acda8/doc/qos/scheduler/SONiC_QoS_Scheduler_Shaper.md)| 03/17/20    | BRCM<br>LNKD  |  |   |Yes|[1296](https://github.com/Azure/sonic-swss/pull/1296) - Review<br>[991](https://github.com/Azure/sonic-swss/pull/991) - Merged<br>[535](https://github.com/Azure/SONiC/pull/535) - Old HLD PR|
| EVPN/VXLAN      | 05/12/20    |  BRCM  |  |   |   |  |
| Flow-based Services (incl. packet DSCP remark)      |     |  BRCM  |  |   |   |  |
| FRR BGP NBI (Dell)      | 05/01/20    |  BRCM/Dell  |  |   |   |  |
| FW utils extension: SSD upgrade       | Closed on 05/05/20    |  Mellanox  |  |   |   |  |
| Gearbox      | 02/25/20    |  BRCM  |  |   |   |  |
| IP Helper      |     |  BRCM  |  |   |   |  |
| IPv6 Link Local and BGP Unnumbered      |     |  BRCM  |  |   |   |  || Dynamic port break      |     |  BRCM  |  |   |   |  |
| Kernel programming performance enhancement      | 04/27/20    |  BRCM  |  |   |   |  |
| Kubernetes (docker to be controlled by Kubernetes)       | Best Effort    |  MSFT  |  |   |   |  |
| L2 Dot1Q tunneling support       |     |  MSFT  |  |   |   |  |
| Management Framework (Phase 2)      | 04/14/20    |  BRCM  |  |   |   |  |
| Management Framework RBAC (Dell)      | 04/21/20    |  BRCM/Dell  |  |   |   |  |
| MC-LAG (L2)      | 05/05/20    |  BRCM  |  |   |   |  |
| Multi-ASIC 202006       |     |  MSFT  |  |   |   |  |
| Multi-DB enhancement-Part 2     |     |  Alibaba  |  |   |   |  |
| ONIE FW tools     |     |  Mellanox  |  |   |   |  |
| PDDF advance to SONiC Platform 2.0, BMC      | 04/07/20    |  BRCM  |  |   |   |  |
| PDK - Platform Development Environment      | Merged    |  BRCM  |  |   |   |  |
| PDK - Platform Driver Development Framework      | Merged    |  BRCM  |  |   |   |  |
| Platform APIs move to new APIs * - Continuation      |     |    |  |   |   |  |
| Port Mirroring      | 03/24/20    |  BRCM  |  |   |   |  |
| [Proxy ARP](https://github.com/Azure/SONiC/pull/579/files#diff-27f0a7d1396a80ae9bb361e779f14e8c)       | Ready for review    |  Mellanox  |  |   |   |  |
| Pytest 100% moved from ansible to Pytest       |     |  MSFT/MLNX  |  |   |   |  |
| RADIUS AAA      | 10/29/19    |  BRCM  |  |   |   |  |
| SPytest      | 05/26/20    |  BRCM  |  |   |   |  |
| Static Anycast Gateway      | 04/21/20    |  BRCM  |  |   |   |  |
| System health and system LED      |  Ready in 2 weeks 5/26   |  Mellanox  |  |   |   |  |
| Thermal control        |     |  Mellanox  |  |   |   |  |
