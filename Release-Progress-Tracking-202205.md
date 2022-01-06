# 202205 Features Tracking
Please scroll right to see additional information (SAI, Priority & Description)

Go back to [Roadmap Page](https://github.com/Azure/SONiC/wiki/Sonic-Roadmap-Planning)

| Feature| HLD<br/>Review<br/>Date | Test Plan Ready for Review ETA | Owner| Code<br>Review<br>Owner| Code<br>Review<br>Date | Test PR Ready for Review ETA | Design/<br>Code<br>Master<br>PR|SAI Change | Priority/Conf<br>(High/Low) | Description   | 
| ------ | ------- | -----|---------| ------------ | ------- |------- |------- |------|------|------|
| NVGRE/GRE | Scheduled on 10/12 | |Nvidia | Intel/<br>Dell |  | | [869](https://github.com/Azure/SONiC/pull/869) |Yes| |NVGRE is a Layer 3 tunneling protocol that utilizes a standard GRE header to encapsulate a Layer 2 packet.   |
| System with zero port support| N/A | |Nvidia |Juniper | Jul 13:<br> ready | [900](https://github.com/Azure/SONiC/pull/900) |No| | Allows to bring up system and finish the init flow |
| Align crmorch with sai_object_type_get_availability| N/A  |  |Nvidia | TBD | | |  |No<br>PR [942](https://github.com/opencomputeproject/SAI/pull/942) | |Will not require a new SAI API, but vendors will have to implement this API for using this functionality  |
|  Move Nvidia syncd and pmon to debian11 |  Nvidia | |  |  | Jan 30 | |  | No | | |
| Dynamic Policy Based Hashing (edit flow) | Jan 30 | |Nvidia |  | | |  | No | | Dynamic policy based hashing with edit flow |




| counter delay via config_db and not via systemd |  | |  |  |  | |  |  | | |
| Route Flow counters (based on generic counters) |  | |  |  |  | |  |  | | |
| hostcfgd Redesign-split hostcfgd into multiple services |  | |  |  |  | |  |  | | |
| Password Hardening |  | |  |  |  | |  |  | | |
| Queue statistics based on queue configurations and not max |  | |  |  |  | |  |  | | |
| Add system date row to ‘show version’ |  | |  |  |  | |  |  | | |
| Command for showing specific MAC from DB |  | |  |  |  | |  |  | | |
| Event-mgmt Infra <br> ***Deferred from 202111*** |  | |  |  |  | |  |  | | |
| Klish CLI for show-tech support <br> ***Deferred from 202111*** |  | |  |  |  | |  |  | | |
| Storm Control (BUM) <br> ***Deferred from 202111*** |  | |  |  |  | |  |  | | |
| CMIS Diagnostics <br> ***Deferred from 202111*** |  | |  |  |  | |  |  | | |
| System Ready Enhancements <br> ***Deferred from 202111*** |  | |  |  |  | |  |  | | |
| SONiC fanout support <br> ***Deferred from 202111*** |  | |  |  |  | |  |  | | |
| 100% SONiC YANG model <br> ***Deferred from 202111*** |  | |  |  |  | |  |  | | |
| Deprecating Python2 from platform daemons <br> ***Deferred from 202111*** |  | |  |  |  | |  |  | | |
| SONiC management repo  Python3 compliance |  | |  |  |  | |  |  | | |
| MACSEC enhancement: primary & fallback case <br> ***Deferred from 202111*** |  | |  |  |  | |  |  | | |
| Active Active ToRs |  | |  |  |  | |  |  | | |
| Vxlan enhancement |  | |  |  |  | |  |  | | |
| BGP config incremental update |  | |  |  |  | |  |  | | |
| Symcrypt integration with OpenSSL |  | |  |  |  | |  |  | | |
| Sorted next hop ECMP |  | |  |  |  | |  |  | | |
| 400G DR support |  | |  |  |  | |  |  | | |
| ACL UDF  |  | |  |  |  | |  |  | | |
| Streaming Telemetry support for Syslog |  | |  |  |  | |  |  | | |
| FRR version update from 7.5 to 8.1 |  | |  |  |  | |  |  | | |
| ACMS and Restful API for Arista 7060 |  | |  |  |  | |  |  | | |
| PINS enhancement |  | |  |  |  | |  |  | | |
| Static Anycast Gateway (SAG) <br> ***Deferred from 202111*** |  | |  |  |  | |  |  | | |
| L2 Dot1Q tunneling support |  | |  |  |  | |  |  | | |
| VLAN Stacking |  | |  |  |  | |  |  | | |
| Config Reload Enhancement: Introduce the Transaction Mechanism |  | |  |  |  | |  |  | | |
| EVPN-MH Phase #1 |  | |  |  |  | |  |  | | |
| Further extensions and uses of application extension framework |  | |  |  |  | |  |  | | |
| MPLS scalability enhancement in SAI and SWSS |  | |  |  |  | |  |  | | |
| Global setting to allow IPv6 link-local neighbours to always be programmed |  | |  |  |  | |  |  | | |
| Docker image on Bulleyes |  | |  |  |  | |  |  | | |
| Platform support for Edgecore AS4630 |  | |  |  |  | |  |  | | |
| Platform support for Edgecore AS7326 |  | |  |  |  | |  |  | | |
| Platform support for Edgecore AS7816 |  | |  |  |  | |  |  | | |
| Platform support for Edgecore AS5835 |  | |  |  |  | |  |  | | |


									
		
 										
