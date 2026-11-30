Routing table showing ECMP entries (2 next-hops per remote leaf subnet):

-$ docker exec -it clab-spine-leaf-bgp-leaf1 sr_cli "show network-instance default route-table ipv4-unicast summary"
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
IPv4 unicast route table of network instance default
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+----------------------------------------+-------+------------+----------------------+----------+----------+---------+------------+-------------------------+-------------------------+-------------------------+---------------------------------------------------+
|                 Prefix                 |  ID   | Route Type |     Route Owner      |  Active  |  Origin  | Metric  |    Pref    |     Next-hop (Type)     |   Next-hop Interface    | Backup Next-hop (Type)  |             Backup Next-hop Interface             |
|                                        |       |            |                      |          | Network  |         |            |                         |                         |                         |                                                   |
|                                        |       |            |                      |          | Instance |         |            |                         |                         |                         |                                                   |
+========================================+=======+============+======================+==========+==========+=========+============+=========================+=========================+=========================+===================================================+
| 10.10.1.0/31                           | 3     | local      | net_inst_mgr         | True     | default  | 0       | 0          | 10.10.1.1 (direct)      | ethernet-1/49.0         |                         |                                                   |
| 10.10.1.1/32                           | 3     | host       | net_inst_mgr         | True     | default  | 0       | 0          | None (extract)          | None                    |                         |                                                   |
| 10.10.2.0/31                           | 4     | local      | net_inst_mgr         | True     | default  | 0       | 0          | 10.10.2.1 (direct)      | ethernet-1/50.0         |                         |                                                   |
| 10.10.2.1/32                           | 4     | host       | net_inst_mgr         | True     | default  | 0       | 0          | None (extract)          | None                    |                         |                                                   |
| 10.20.1.0/24                           | 2     | local      | net_inst_mgr         | True     | default  | 0       | 0          | 10.20.1.1 (direct)      | ethernet-1/1.0          |                         |                                                   |
| 10.20.1.1/32                           | 2     | host       | net_inst_mgr         | True     | default  | 0       | 0          | None (extract)          | None                    |                         |                                                   |
| 10.20.1.255/32                         | 2     | host       | net_inst_mgr         | True     | default  | 0       | 0          | None (broadcast)        |                         |                         |                                                   |
| 10.20.2.0/24                           | 0     | bgp        | bgp_mgr              | True     | default  | 0       | 170        | 10.10.1.0/31            | ethernet-1/49.0         |                         |                                                   |
|                                        |       |            |                      |          |          |         |            | (indirect/local)        | ethernet-1/50.0         |                         |                                                   |
|                                        |       |            |                      |          |          |         |            | 10.10.2.0/31            |                         |                         |                                                   |
|                                        |       |            |                      |          |          |         |            | (indirect/local)        |                         |                         |                                                   |
| 10.20.3.0/24                           | 0     | bgp        | bgp_mgr              | True     | default  | 0       | 170        | 10.10.1.0/31            | ethernet-1/49.0         |                         |                                                   |
|                                        |       |            |                      |          |          |         |            | (indirect/local)        | ethernet-1/50.0         |                         |                                                   |
|                                        |       |            |                      |          |          |         |            | 10.10.2.0/31            |                         |                         |                                                   |
|                                        |       |            |                      |          |          |         |            | (indirect/local)        |                         |                         |                                                   |
| 10.20.4.0/24                           | 0     | bgp        | bgp_mgr              | True     | default  | 0       | 170        | 10.10.1.0/31            | ethernet-1/49.0         |                         |                                                   |
|                                        |       |            |                      |          |          |         |            | (indirect/local)        | ethernet-1/50.0         |                         |                                                   |
|                                        |       |            |                      |          |          |         |            | 10.10.2.0/31            |                         |                         |                                                   |
|                                        |       |            |                      |          |          |         |            | (indirect/local)        |                         |                         |                                                   |
+----------------------------------------+-------+------------+----------------------+----------+----------+---------+------------+-------------------------+-------------------------+-------------------------+---------------------------------------------------+
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
IPv4 routes total                    : 10
IPv4 prefixes with active routes     : 10
IPv4 prefixes with active ECMP routes: 3
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Traceroute output from multiple runs:
$ docker exec clab-spine-leaf-bgp-host1 traceroute -n -w 2 10.20.4.2
traceroute to 10.20.4.2 (10.20.4.2), 30 hops max, 60 byte packets
 1  10.20.1.1  1.240 ms  1.204 ms  1.191 ms
 2  10.10.1.0  1.802 ms  1.800 ms 10.10.2.0  1.358 ms
 3  10.10.1.7  2.349 ms 10.10.2.7  1.674 ms  1.670 ms
 4  10.20.4.2  1.080 ms  1.100 ms *
14:42:08 ✔ tuxedo:~/work/kubecraft/lessons/clab/05-spine-leaf-bgp/exercises
$ docker exec clab-spine-leaf-bgp-host1 traceroute -n -w 2 10.20.4.2
traceroute to 10.20.4.2 (10.20.4.2), 30 hops max, 60 byte packets
 1  10.20.1.1  0.638 ms  0.612 ms  0.606 ms
 2  10.10.2.0  0.954 ms 10.10.1.0  1.370 ms 10.10.2.0  0.953 ms
 3  10.10.2.7  1.703 ms 10.10.1.7  0.974 ms  0.971 ms
 4  10.20.4.2  0.774 ms  0.820 ms  0.837 ms

How many hops between any two hosts?
4. See above

How many equal-cost paths exist between any two leaves?
2 equal-cost paths.

What happens to bandwidth if you add a third spine?
There will be 3 equal-cost paths not 2. Bandwidth grows by 50%.

