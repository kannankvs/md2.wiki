We track the progress of 202006 release in detail here. 

| Feature | HLD<br/>Review<br/>Date | Contributor| Code Review Owner| Code Review Date | 202006  Release | PR Link & Status of PR                                                     |
| --------------------------------- | --------------------- | -----------|-----------| ------------------------ | --------------------------- | --------------------------------------------------- |
| [AAA improvement ](https://github.com/Azure/SONiC/pull/541/files#diff-0fe927c97d0445fd919a2316bd0c5aa7) | 04/07/20     | Dell   |  |   |   |  |
| ACL-based rate limiting, Mirroring, L2  |      | Broadcom   |  |   |   |  |
| [BFD SW 100ms interval from FRR](https://github.com/Azure/SONiC/pull/383/files#diff-93861062eace24add663831081adefc8)                        | Done     | Broadcom   | Mellanox                 |   |   | [3385](https://github.com/Azure/sonic-buildimage/pull/3385)  - Closed<br>[3838](https://github.com/Azure/sonic-buildimage/pull/3838) - change requested;<br>[5197](https://github.com/FRRouting/frr/pull/5197) - FRR merge|
| Build Improvements                                      |  10/29/19     | Broadcom   | Dell                     |  | | [3292](https://github.com/Azure/sonic-buildimage/pull/3292)  -   Closed. New PR number is unknown<br>[4117](https://github.com/Azure/sonic-buildimage/pull/4117) - Merged<br>[4425](https://github.com/Azure/sonic-buildimage/pull/4425) - Merged |
| Bulk API for route   |      | Microsoft   |  |   |   |  |
| Config Replace  | 04/07/20     | Broadcom   |  |   |   |  |
| Consistent ECMP support  | 04/28/20     | Microsoft   |  |   |   |  |
| Container warm restart (BGP/TeamD/SWSS/SyncD)    |      | Microsoft   |  |   |   |  |
| [D-Bus to Host Communications](https://github.com/Azure/SONiC/pull/541/files#diff-0fe927c97d0445fd919a2316bd0c5aa7)  | 04/14/20     | Dell   |  |   |   |  |
| Debian 10 upgrade, base image,driver     |      | MSFT/MLNX/BRCM   |  |   |   |[145](https://github.com/Azure/sonic-linux-kernel/pull/145) - ready for approval<br> [4711](https://github.com/Azure/sonic-buildimage/pull/4711)|
| Dynamic headroom calculation      |   Ready for review   |    |  |   |   |  |
| Dynamic port break      |     |  LinkedIn  |  |   |   |  |
| Egress shaping (port, queue)      | 03/17/20    | Broadcom LinkedIn  |  |   |   |[1296](https://github.com/Azure/sonic-swss/pull/1296) - Review<br>[991](https://github.com/Azure/sonic-swss/pull/991) - Merged<br>[535](https://github.com/Azure/SONiC/pull/535) - Old HLD PR|
| EVPN/VXLAN      | 05/12/20    |  Broadcom  |  |   |   |  |
| Flow-based Services (incl. packet DSCP remark)      |     |  Broadcom  |  |   |   |  |
| FRR BGP NBI (Dell)      | 05/01/20    |  Broadcom/Dell  |  |   |   |[544](https://github.com/Azure/SONiC/pull/544)|
| FW utils extension: SSD upgrade       | Closed on 05/05/20    |  Mellanox  |  |   |   |  |
| Gearbox      | 02/25/20    |  Broadcom  |  |   |   |[347](https://github.com/Azure/sonic-swss-common/pull/347)<br>[931](https://github.com/Azure/sonic-utilities/pull/931) - Merged  |
| IP Helper      |     |  Broadcom  |  |   |   |  |
| IPv6 Link Local and BGP Unnumbered      |     |  Broadcom  |  |   |   |  || Dynamic port break      |     |  Broadcom  |  |   |   |  |
| Kernel programming performance enhancement      | 04/27/20    |  Broadcom  |  |   |   |  |
| Kubernetes (docker to be controlled by Kubernetes)       | Best Effort    |  Microsoft  |  |   |   |  |
| L2 Dot1Q tunneling support       |     |  Microsoft  |  |   |   |  |
| L2 functional and performance enhancements|     |Broadcom |  |   |   |[885](https://github.com/Azure/sonic-swss/pull/885) - Reviewed, Awaiting Approval<br>[529](https://github.com/Azure/sonic-utilities/pull/529) - Awaiting Approval<br>[114](https://github.com/Azure/sonic-snmpagent/pull/114) - Merged|
| Management Framework (Phase 2)      | 04/14/20    |  Broadcom  |  |   |   |  |
| Management Framework RBAC (Dell)      | 04/21/20    |  Broadcom/Dell  |  |   |   |  |
| MC-LAG (L2)      | 05/05/20    |  Broadcom  |  |   |   |  |
| Multi-ASIC 202006       |     |  Microsoft  |  |   |   |  |
| Multi-DB enhancement-Part 2     |     |  Alibaba  |  |   |   |  |
| ONIE FW tools     |     |  Mellanox  |  |   |   |  |
| PDDF advance to SONiC Platform 2.0, BMC      | 04/07/20    |  Broadcom  |  |   |   |[4756](https://github.com/Azure/sonic-buildimage/pull/4756)<br>[940](https://github.com/Azure/sonic-utilities/pull/940)<br>[92](https://github.com/Azure/sonic-platform-common/pull/92)|
| PDK - Platform Development Environment      | Merged    |  Broadcom  |  |   |   |[3778](https://github.com/Azure/sonic-buildimage/pull/3778)<br>[28](https://github.com/Azure/sonic-platform-pdk-pde/pull/28)|
| PDK - Platform Driver Development Framework      | Merged    |  Broadcom  |  |   |   |[3387](https://github.com/Azure/sonic-buildimage/pull/3387)<br>[624](https://github.com/Azure/sonic-utilities/pull/624) - Merged<br>[62](https://github.com/Azure/sonic-platform-common/pull/62) - Merged|
| Platform APIs move to new APIs * - Continuation      |     |    |  |   |   |  |
| Port Mirroring      | 03/24/20    |  Broadcom  |  |   |   |[1314](https://github.com/Azure/sonic-swss/pull/1314)<br>[936](https://github.com/Azure/sonic-utilities/pull/936)|
| [Proxy ARP](https://github.com/Azure/SONiC/pull/579/files#diff-27f0a7d1396a80ae9bb361e779f14e8c)       | Ready for review    |  Mellanox  |  |   |   |  |
| Pytest 100% moved from ansible to Pytest       |     |  MSFT/MLNX  |  |   |   |  |
| [RADIUS AAA](https://github.com/Azure/SONiC/pull/500)| 10/29/19    |  Broadcom  |  |   |   |[4220](https://github.com/Azure/sonic-buildimage/pull/4220)<br>[830](https://github.com/Azure/sonic-utilities/pull/830)|
| SPytest      | 05/26/20    |  Broadcom  |  |   |   |[1533](https://github.com/Azure/sonic-mgmt/pull/1533)|
| Static Anycast Gateway      | 04/21/20    |  Broadcom  |  |   |   |  |
| System health and system LED      |  Ready in 2 weeks 5/26   |  Mellanox  |  |   |   |  |
| Thermal control        |     |  Mellanox  |  |   |   |  |
