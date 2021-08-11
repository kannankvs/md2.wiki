# Monitoring Features 
* [Critical Resource Monitoring](https://github.com/Azure/SONiC/wiki/Critical-Resource-Monitoring-High-Level-Design) 
* [gRPC](https://github.com/Azure/SONiC/pull/207)
* [Dtel support](https://github.com/Azure/SONiC/pull/182)
* [Sensor transceiver monitoring](https://github.com/Azure/SONiC/pull/202)
* [Everflow enhancement](https://github.com/Azure/SONiC/blob/bb4f4a3a85935a38ec7f9625ef62cbe58c0998b4/doc/SONiC_EVERFLOW_IPv6.pdf) 
* [L3 RIF counter support](https://github.com/Azure/SONiC/pull/310 )
* [sFlow](https://github.com/Azure/SONiC/pull/389)
* [HW resource monitor](https://github.com/Azure/SONiC/pull/439) 
* [HW resource monitor](https://github.com/Azure/SONiC/blob/master/doc/DUT_monitor_HLD.md)
* [SSD diagnostic tolling](https://github.com/Azure/SONiC/blob/master/doc/ssdhealth_design.md)
* [PSU and FAN LED management](https://github.com/Azure/SONiC/blob/master/thermal-control-design.md)
* [Port Mirroring](https://github.com/Azure/SONiC/blob/e8c86d1b3a03d6320727ff148966081869461e4a/doc/SONiC_Port_Mirroring_HLD.md)
* [SONiC entity MIB extensions](https://github.com/Azure/SONiC/blob/0e53548a8f1023d1be2a1dffd62737c7a1b18a2e/doc/snmp/extension-to-physical-entity-mib.md)


# Routing/Switching Features
* [BGP/Neighbor-down fib-accelerate](https://github.com/Azure/SONiC/blob/gh-pages/doc/sonic-ecmp-acceleration.docx)
* [Routing Stack Graceful Restart](https://github.com/Azure/SONiC/blob/dcac72377f23521a394694214678ea4450f6f70a/doc/routing-warm-reboot/Routing_Warm_Reboot.md)
* [Basic VRF and L3 VXLAN](https://github.com/Azure/SONiC/blob/master/doc/vxlan/Vxlan_hld.md) 
* BGP-EVPN support(type 5), (related HLD [Fpmsyncd](https://github.com/Azure/SONiC/pull/375),[Vxlanmgr](https://github.com/Azure/SONiC/pull/369),[template](https://github.com/Azure/sonic-buildimage/pull/2838/files))
* [BFD - SW - 100ms interval from FRR](https://github.com/Azure/SONiC/pull/383)
* [VRF](https://github.com/Azure/SONiC/blob/master/doc/vrf/sonic-vrf-hld.md)
* [MLAG](https://github.com/Azure/SONiC/pull/325)
* [NAT](https://github.com/Azure/SONiC/pull/390) 
* [L3 performance and scaling enhancements](https://github.com/Azure/SONiC/blob/89abd4938d792215b75d801e87b47ccf2c22f111/doc/L3_performance_and_scaling_enchancements_HLD.md)
* [NAT in SONiC](https://github.com/kirankella/SONiC/blob/nat_doc_changes/doc/nat/nat_design_spec.md)
* [Proxy ARP](https://github.com/Azure/SONiC/blob/master/doc/arp/Proxy%20Arp.md)
* [SONiC VRF support](https://github.com/Azure/SONiC/blob/master/doc/vrf/sonic-vrf-hld.md)
* [Consistent ECMP support (fine grain ECMP)](https://github.com/anish-n/SONiC/blob/e5cdb3d9337026a98d6be5d558126926a4e959e4/doc/ecmp/fine_grained_next_hop_hld.md)
* [EVPN/VXLAN](https://github.com/Azure/SONiC/blob/7fbda34ee3315960c164a0c202f39c2ec515cfc3/doc/vxlan/EVPN/EVPN_VXLAN_HLD.md)
* [FRR BGP NBI](https://github.com/Azure/SONiC/blob/48e9012c548528b6528745bda9d75b4164e785eb/doc/mgmt/SONiC_Design_Doc_Unified_FRR_Mgmt_Interface.md)
* [Multi-ASIC 202006](https://github.com/Azure/SONiC/blob/ebe4f4b695af5d2dbd23756d3cff03aef0a0c880/doc/multi_asic/SONiC_multi_asic_hld.md)


# QoS Features
* [PFC WD](https://github.com/Azure/SONiC/wiki/PFC-Watchdog-Design) 
* [Asymmetric PFC](https://github.com/Azure/SONiC/wiki/Asymmetric-PFC-High-Level-Design) 
* [PFC Watermark](https://github.com/Azure/SONiC/blob/master/doc/watermarks_HLD.md)
* [Sub-port support](https://github.com/Azure/SONiC/pull/420)
* [Configurable drop counters](https://github.com/Azure/SONiC/pull/434)
* [Configurable Drop Counters in SONiC](https://github.com/Azure/SONiC/blob/master/doc/drop_counters/drop_counters_HLD.md)
* [Egress shaping (port, queue)](https://github.com/Azure/SONiC/blob/41e55d2762e9267454a4910b42a1eb7ad07acda8/doc/qos/scheduler/SONiC_QoS_Scheduler_Shaper.md)
* [Dynamic headroom calculation](https://github.com/Azure/SONiC/blob/415f19931bccd900ac528b100aafffa6000e82e9/doc/qos/dynamically-headroom-calculation.md)


# System
* [Debian Kernel Upgrade to 4.9](https://github.com/Azure/SONiC/wiki/Upgrading-SONiC-kernel-to-3.16.0‐5-or-later-versions)   
* [Warm Reboot](https://github.com/Azure/SONiC/pull/187)
* [Incremental Config (IP, LAG, Port shut/unshut)](https://github.com/Azure/SONiC/blob/7ae7106fd3106cfc9a6a60a81d3b8f5ebd9ebab5/doc/Incremental%20IP%20LAG%20Update.md)
* [ZTP - design review in progress](https://github.com/Azure/SONiC/blob/master/doc/ztp/ztp.md) 
* [Mgmt VRF](https://github.com/Azure/sonic-utilities/pull/463/commits/d6d14929ef1f1d27f92e4bb5db30fba8b39dcfd4)
* [L3 perf enhancement](https://github.com/Azure/SONiC/pull/399) 
* [Management Framework](https://github.com/Azure/SONiC/pull/436)
* [Build time improvements](https://github.com/Azure/SONiC/pull/419)
* [Log analyzer to pytest](https://github.com/Azure/SONiC/pull/421)
* [Debug Framework](https://github.com/Azure/SONiC/pull/398)
* [Inband Flow Analyzer](https://github.com/Azure/SONiC/pull/427)
* [L2 functional and performance enhancements](https://github.com/Azure/SONiC/pull/379) 
* [Multi-DB optimization](https://github.com/Azure/SONiC/blob/ed69d427dcf358299b2c1b812e59a1e26a4ef4a5/doc/database/multi_database_instances.md)
* [Build system improvements](https://github.com/Azure/SONiC/blob/master/doc/sonic-build-system/build_system_improvements.md)
* [Management Framework](https://github.com/Azure/SONiC/blob/master/doc/mgmt/Management%20Framework.md)
* [Multi-DB optimization](https://github.com/Azure/SONiC/blob/ed69d427dcf358299b2c1b812e59a1e26a4ef4a5/doc/database/multi_database_instances.md)
* [Sub-port support](https://github.com/wendani/SONiC/blob/a3e669e6778c272fc571a8bf3bd78e7eb75a8ec7/doc/sonic-sub-port-intf-hld.md)
* [Thermal control](https://github.com/Azure/SONiC/blob/master/thermal-control-design.md)
* [ZTP](https://github.com/Azure/SONiC/blob/master/doc/ztp/ztp.md)
* [D-Bus to Host Communications](https://github.com/Azure/SONiC/blob/master/doc/mgmt/Docker%20to%20Host%20communication.md)
* [Dynamic port breakout](https://github.com/Azure/SONiC/blob/master/doc/dynamic-port-breakout/sonic-dynamic-port-breakout-HLD.md)
* [FW utils extension](https://github.com/Azure/SONiC/blob/master/doc/fwutil/fwutil.md)
* [SPytest](https://github.com/Azure/sonic-mgmt/blob/master/spytest/Doc/intro.md)
* [Container warm restart (BGP/TeamD/SWSS/SyncD)](https://github.com/Azure/SONiC/blob/0c177995044316b898fc355456d9b6e8df72b522/doc/warm-reboot/SONiC_Warmboot.md)
* [CoPP Config/Management](https://github.com/Azure/SONiC/blob/fdc7cff16b7f42f1a1b01dd506279e3e9f9269cb/doc/copp/CoPP%20Config%20and%20Management.md)
* [Console Support for SONiC (SSH forwarding)](https://github.com/Azure/SONiC/blob/126a4f7af8cadd8451b22bd80227c07c11452a63/doc/console/SONiC-Console-Switch-High-Level-Design.md)
* [Enable synchronous SAI APIs (error handling)](https://github.com/shi-su/SONiC/blob/61762c8e709ead5f8ee7df83facea6ceee9de6f5/doc/synchronous-mode/synchronous-mode-cfg.md)
* [Management Framework (Phase 2)](https://github.com/Azure/SONiC/blob/34cac1aabdc865fc41cbe064a2ab2442645524b1/doc/mgmt/Management%20Framework.md)
* [Support hardware reboot/reload reason (Streaming Telemetry)](https://github.com/sujinmkang/SONiC/blob/6ed19e88c6f7aac74640d3d343210d840af70a23/doc/system-telemetry/reboot-cause.md)
* [System health and system LED](https://github.com/Azure/SONiC/blob/master/doc/system_health_monitoring/system-health-HLD.md)


# Platform Related
* [PMon Refactoring](https://github.com/Azure/SONiC/tree/master/doc/pmon)
* [Transceiver parameter tuning](https://github.com/Azure/SONiC/pull/328/files)
* [SSD diagnostic tolling](https://github.com/Azure/SONiC/pull/378) 
* [Platform Development Environment](https://github.com/Azure/SONiC/pull/407)
* [STP/PVST](https://github.com/Azure/SONiC/pull/386)
* [Kubernetes (docker to be controlled by Kubernetes)](https://github.com/renukamanavalan/SONiC/blob/kube_systemd/doc/kubernetes/Kubernetes-support.md)
* [ONIE FW tools](https://github.com/sujinmkang/SONiC/blob/357485991d768a9fa78873bb083e3979fbc5cf71/doc/fwutil/fwutil.md)
* [PDDF advance to SONiC Platform 2.0, BMC](https://github.com/Azure/SONiC/blob/master/doc/platform/brcm_pdk_pddf.md)
* [Gearbox](https://github.com/Azure/SONiC/blob/master/doc/gearbox/gearbox_mgr_design.md)


# Security
* [IPv6 ACL](https://github.com/Azure/SONiC/blob/gh-pages/doc/ACL-enhancements-on-SONIC.docx)
* [Egress ACL bug fix and ACL CLI enhancement](https://github.com/Azure/SONiC/blob/dfa7e58292deb4d7b10d1e0ca73f296cd206e9d2/doc/acl/egress-acl-bug-fix-description.md)
* [Egress mirroring support & ACL action capability check](https://github.com/Azure/SONiC/blob/master/doc/acl/acl_stage_capability.md)
* [Egress mirroring and ACL action support check via SAI](https://github.com/Azure/SONiC/pull/411)


Please refer to [SONiC Roadmap page](https://github.com/Azure/SONiC/wiki/Sonic-Roadmap-Planning) for which release, a particular feature is in. 
 