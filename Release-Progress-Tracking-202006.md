We track the progress of 202006 release in detail here. 

| Feature | HLD<br/>Review<br/>Date |Owner| Code Review Owner| Code Review Date | 202006  Release | PR Link & Status of PR                                                     |
| --------------------------------- | --------------------- | -----------|-----------| ------------------------ | --------------------------- | --------------------------------------------------- |
<<<<<<< HEAD
| [AAA improvement ](https://github.com/Azure/SONiC/pull/541/files#diff-0fe927c97d0445fd919a2316bd0c5aa7) | 04/07/20     | Dell   |  |   |  Yes |PR not available till 06/30|
| ACL-based rate limiting, Mirroring, L2  |      | BRCM|  |   | No  |Moving to Backlog|
| [BFD SW 100ms interval from FRR](https://github.com/Azure/SONiC/pull/383/files#diff-93861062eace24add663831081adefc8)| Done     | BRCM   | MSFT<br>MLNX|   |Yes| [3838](https://github.com/Azure/sonic-buildimage/pull/3838) - change requested;<br>[5197](https://github.com/FRRouting/frr/pull/5197) - FRR merge|
| Build Improvements |  10/29/19     | BRCM| Dell| MSFT<br>MLNX | | [3292](https://github.com/Azure/sonic-buildimage/pull/3292)  -   Closed. New PR number is unknown<br>[4117](https://github.com/Azure/sonic-buildimage/pull/4117) - Merged<br>[4425](https://github.com/Azure/sonic-buildimage/pull/4425) - Merged |
| Bulk API for route   |      | MSFT|  |   | |  |
| Config Replace  | 04/07/20     | BRCM|  |   | No |Moving to Backlog |
=======
| [AAA improvement ](https://github.com/Azure/SONiC/pull/541/files#diff-0fe927c97d0445fd919a2316bd0c5aa7) | 04/07/20     | Dell   |  |   |   |  |
| ACL-based rate limiting, Mirroring, L2  |      | BRCM|  |   |   |  |
| [BFD SW 100ms interval from FRR](https://github.com/Azure/SONiC/pull/383/files#diff-93861062eace24add663831081adefc8)                        | Done     | BRCM | MLNX|   |   | [3385](https://github.com/Azure/sonic-buildimage/pull/3385)  - Closed<br>[3838](https://github.com/Azure/sonic-buildimage/pull/3838) - change requested;<br>[5197](https://github.com/FRRouting/frr/pull/5197) - FRR merge|
| Build Improvements |  10/29/19     | BRCM| Dell|  | | [3292](https://github.com/Azure/sonic-buildimage/pull/3292)  -   Closed. New PR number is unknown<br>[4117](https://github.com/Azure/sonic-buildimage/pull/4117) - Merged<br>[4425](https://github.com/Azure/sonic-buildimage/pull/4425) - Merged |
| Bulk API for route   |      | MSFT|  |   |   |  |
| Config Replace  | 04/07/20     | BRCM|  |   |   |  |
>>>>>>> 3408a0027bbe22e21209f261fd70b79bdfe5cc9b
| Consistent ECMP support  | 04/28/20     | MSFT|  |   |   |  |
| Container warm restart (BGP/TeamD/SWSS/SyncD)    |      | MSFT|  |   |   |  |
| [D-Bus to Host Communications](https://github.com/Azure/SONiC/pull/541/files#diff-0fe927c97d0445fd919a2316bd0c5aa7)  | 04/14/20     | Dell|  |   | Yes |Dell is targeting PR to be raised by 06/26|
| Debian 10 upgrade, base image,driver     |      | MSFT<br>MLNX<br>BRCM   |  |   |   |[145](https://github.com/Azure/sonic-linux-kernel/pull/145) - Ready for approval<br> [4711](https://github.com/Azure/sonic-buildimage/pull/4711) - Request for review|
| Dynamic headroom calculation      |   Ready for review   |    |  |   |   |  |
<<<<<<< HEAD
| [Dynamic port break](https://github.com/zhenggen-xu/SONiC/blob/1ef4fd1143ef6014d6fd14b431a36a5d201599f1/doc/dynamic-port-breakout/sonic-dynamic-port-breakout-HLD.md)|     |  LNKD  |  |   |   |many files, 95% will be able to check in  |
| [Egress shaping (port, queue)](https://github.com/Azure/SONiC/blob/41e55d2762e9267454a4910b42a1eb7ad07acda8/doc/qos/scheduler/SONiC_QoS_Scheduler_Shaper.md)| 03/17/20    | BRCM<br>LNKD  |  |   |   |[1296](https://github.com/Azure/sonic-swss/pull/1296) - Review<br>[991](https://github.com/Azure/sonic-swss/pull/991) - Merged<br>[535](https://github.com/Azure/SONiC/pull/535) - Old HLD PR|
| [EVPN/VXLAN](https://github.com/Azure/SONiC/blob/99375a92951eda1579d8610c3b08dca6648a15e2/doc/vxlan/EVPN/EVPN_VXLAN_HLD.md)| 05/12/20    |  BRCM|  |   |   |[437](https://github.com/Azure/SONiC/pull/437) - Open<br>[339](https://github.com/Azure/sonic-swss-common/pull/339) - Merged<br>[350](https://github.com/Azure/sonic-swss-common/pull/350) - Open<br>[1264](https://github.com/Azure/sonic-swss/pull/1264) - Open<br>[1266](https://github.com/Azure/sonic-swss/pull/1266) - Open<br>[1318](https://github.com/Azure/sonic-swss/pull/1318) - Open<br>[1267](https://github.com/Azure/sonic-swss/pull/1267) - Draft<br>[870](https://github.com/Azure/sonic-utilities/pull/870) - Open  |
=======
| Dynamic port break      |     |  LNKD|  |   |   |  |
| Egress shaping (port, queue)      | 03/17/20    | BRCM<br>LNKD|  |   |   |[1296](https://github.com/Azure/sonic-swss/pull/1296) - Review<br>[991](https://github.com/Azure/sonic-swss/pull/991) - Merged<br>[535](https://github.com/Azure/SONiC/pull/535) - Old HLD PR|
| EVPN/VXLAN      | 05/12/20    |  BRCM|  |   |   |  |
>>>>>>> 3408a0027bbe22e21209f261fd70b79bdfe5cc9b
| Flow-based Services (incl. packet DSCP remark)      |     |  BRCM|  |   |   |  |
| FRR BGP NBI (Dell)      | 05/01/20    |  BRCM<br>Dell  |  |   |   |[544](https://github.com/Azure/SONiC/pull/544) - Open|
| FW utils extension: SSD upgrade       | Closed on 05/05/20    |  MLNX|  |   |   |  |
| [Gearbox](https://github.com/dan-arsenault/SONiC/blob/b523fcd51a2ba94b672d217f74ea0b84be330d88/doc/gearbox/gearbox_mgr_design.md)| 02/25/20    |  BRCM|  |   |   |[347](https://github.com/Azure/sonic-swss-common/pull/347) - In review <br>[931](https://github.com/Azure/sonic-utilities/pull/931) - Merged  |
| IP Helper      |     |  BRCM|  |   |   |  |
| IPv6 Link Local and BGP Unnumbered      |     |  BRCM|  |   |   |  || Dynamic port break      |     |  BRCM|  |   |   |  |
| [Kernel programming performance enhancement](https://github.com/Azure/SONiC/blob/f39c72147209aab8fec5deebb965bf4c91a1f876/doc/platform/nlapi/netlink_api_kernel_programming.md)| 04/27/20    |  BRCM|  |   |   |  |
| Kubernetes (docker to be controlled by Kubernetes)       | Best Effort    |  MSFT|  |   |   |  |
| L2 Dot1Q tunneling support       |     |  MSFT|  |   |   |  |
| L2 functional and performance enhancements|     |BRCM|  |   |   |[885](https://github.com/Azure/sonic-swss/pull/885) - Reviewed,awaiting approval<br>[529](https://github.com/Azure/sonic-utilities/pull/529) - Awaiting Approval<br>[114](https://github.com/Azure/sonic-snmpagent/pull/114) - Merged|
| [Management Framework (Phase 2)](https://github.com/Azure/SONiC/blob/34cac1aabdc865fc41cbe064a2ab2442645524b1/doc/mgmt/Management%20Framework.md)| 04/14/20    |  BRCM|  |   |   |[18](https://github.com/Azure/sonic-mgmt-framework/pull/18) - Merged<br>[19](https://github.com/Azure/sonic-mgmt-framework/pull/19) - Closed<br>[25](https://github.com/Azure/sonic-mgmt-framework/pull/25) - Closed  |
| Management Framework RBAC (Dell)      | 04/21/20    |  BRCM<br>Dell  |  |   |   |PR will be not available by 06/30|
| MC-LAG (L2)      | 05/05/20    |  BRCM|  |   |   |[596](https://github.com/Azure/SONiC/pull/596) - Open<br>[885](https://github.com/Azure/sonic-swss/pull/885) - Open<br>[529](https://github.com/Azure/sonic-utilities/pull/529) - Open  |
| Multi-ASIC 202006       |     |  MSFT|  |   |   |  |
| Multi-DB enhancement-Part 2     |     |  Alibaba  |  |   |   |  |
<<<<<<< HEAD
| ONIE FW tools     |     |  MLNX  |  |   |   |  |
| PDDF advance to SONiC Platform 2.0, BMC      | 04/07/20    |  BRCM|  |   |   |[4756](https://github.com/Azure/sonic-buildimage/pull/4756) - Open<br>[940](https://github.com/Azure/sonic-utilities/pull/940) - Open<br>[92](https://github.com/Azure/sonic-platform-common/pull/92) - Open|
| PDK - Platform Development Environment      | Merged    |  BRCM|  |   |   |[3778](https://github.com/Azure/sonic-buildimage/pull/3778) - Open<br>[28](https://github.com/Azure/sonic-platform-pdk-pde/pull/28) - Open|
| PDK - Platform Driver Development Framework      | Merged    |  BRCM|  |   |   |[3387](https://github.com/Azure/sonic-buildimage/pull/3387) - Open<br>[624](https://github.com/Azure/sonic-utilities/pull/624) - Merged<br>[62](https://github.com/Azure/sonic-platform-common/pull/62) - Merged|
| Platform APIs move to new APIs * - Continuation      |     |    |  |   |   |  |
| Port Mirroring      | 03/24/20    |  BRCM|  |   |   |[1314](https://github.com/Azure/sonic-swss/pull/1314) - Open<br>[936](https://github.com/Azure/sonic-utilities/pull/936) - Open|
| [Proxy ARP](https://github.com/Azure/SONiC/pull/579/files#diff-27f0a7d1396a80ae9bb361e779f14e8c)       | Ready for review    |  MLNX  |  |   |   |  |
=======
| ONIE FW tools     |     |  MLNX|  |   |   |  |
| PDDF advance to SONiC Platform 2.0, BMC      | 04/07/20    |  BRCM|  |   |   |[4756](https://github.com/Azure/sonic-buildimage/pull/4756)<br>[940](https://github.com/Azure/sonic-utilities/pull/940)<br>[92](https://github.com/Azure/sonic-platform-common/pull/92)|
| PDK - Platform Development Environment      | Merged    |  BRCM|  |   |   |[3778](https://github.com/Azure/sonic-buildimage/pull/3778)<br>[28](https://github.com/Azure/sonic-platform-pdk-pde/pull/28)|
| PDK - Platform Driver Development Framework      | Merged    |  BRCM|  |   |   |[3387](https://github.com/Azure/sonic-buildimage/pull/3387)<br>[624](https://github.com/Azure/sonic-utilities/pull/624) - Merged<br>[62](https://github.com/Azure/sonic-platform-common/pull/62) - Merged|
| Platform APIs move to new APIs * - Continuation      |     |    |  |   |   |  |
| Port Mirroring      | 03/24/20    |  BRCM|  |   |   |[1314](https://github.com/Azure/sonic-swss/pull/1314)<br>[936](https://github.com/Azure/sonic-utilities/pull/936)|
| [Proxy ARP](https://github.com/Azure/SONiC/pull/579/files#diff-27f0a7d1396a80ae9bb361e779f14e8c)       | Ready for review    |  MLNX|  |   |   |  |
>>>>>>> 3408a0027bbe22e21209f261fd70b79bdfe5cc9b
| Pytest 100% moved from ansible to Pytest       |     |  MSFT<br>MLNX  |  |   |   |  |
| [RADIUS AAA](https://github.com/Azure/SONiC/pull/500)| 10/29/19    |BRCM|  |   |   |[4220](https://github.com/Azure/sonic-buildimage/pull/4220) - Open <br>[830](https://github.com/Azure/sonic-utilities/pull/830) - Open|
| SPytest      | 05/26/20    |  BRCM|  |   |   |[1533](https://github.com/Azure/sonic-mgmt/pull/1533) - Merged|
| Static Anycast Gateway      | 04/21/20    |  BRCM|  |   |   | Moving to Backlog |
| System health and system LED      |  Ready in 2 weeks 5/26   |  MLNX|  |   |   | |
| Thermal control        |     |  MLNX|  |   |   | |
