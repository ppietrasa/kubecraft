BGP neighbor output from a leaf

$ docker exec -it clab-spine-leaf-bgp-leaf1 sr_cli "show network-instance default protocols bgp neighbor"
------------------------------------------------------------------------------------------------
BGP neighbor summary for network-instance "default"
Flags: S static, D dynamic, L discovered by LLDP, B BFD enabled, - disabled, * slow
------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------
+---------+---------+---------+---------+---------+---------+---------+---------+---------+
|  Net-   |  Peer   |  Group  |  Flags  | Peer-AS |  State  | Uptime  | AFI/SAF | [Rx/Act |
|  Inst   |         |         |         |         |         |         |    I    | ive/Tx] |
+=========+=========+=========+=========+=========+=========+=========+=========+=========+
| default | 10.10.1 | spines  | S       | 65000   | establi | 0d:1h:1 | ipv4-   | [3/3/1] |
|         | .0      |         |         |         | shed    | 1m:20s  | unicast |         |
| default | 10.10.2 | spines  | S       | 65000   | establi | 0d:1h:1 | ipv4-   | [3/3/4] |
|         | .0      |         |         |         | shed    | 1m:20s  | unicast |         |
+---------+---------+---------+---------+---------+---------+---------+---------+---------+
------------------------------------------------------------------------------------------------
Summary:
2 configured neighbors, 2 configured sessions are established, 0 disabled peers
0 dynamic peers


BGP neighbor output from a spine (showing 4 established sessions):
    $ docker exec -it clab-spine-leaf-bgp-spine1 sr_cli "show network-instance default protocols bgp neighbor"
------------------------------------------------------------------------------------------------
BGP neighbor summary for network-instance "default"
Flags: S static, D dynamic, L discovered by LLDP, B BFD enabled, - disabled, * slow
------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------
+---------+---------+---------+---------+---------+---------+---------+---------+---------+
|  Net-   |  Peer   |  Group  |  Flags  | Peer-AS |  State  | Uptime  | AFI/SAF | [Rx/Act |
|  Inst   |         |         |         |         |         |         |    I    | ive/Tx] |
+=========+=========+=========+=========+=========+=========+=========+=========+=========+
| default | 10.10.1 | leaves  | S       | 65001   | establi | 0d:1h:1 | ipv4-   | [1/1/3] |
|         | .1      |         |         |         | shed    | 1m:57s  | unicast |         |
| default | 10.10.1 | leaves  | S       | 65002   | establi | 0d:1h:1 | ipv4-   | [1/1/3] |
|         | .3      |         |         |         | shed    | 1m:53s  | unicast |         |
| default | 10.10.1 | leaves  | S       | 65003   | establi | 0d:1h:1 | ipv4-   | [1/1/3] |
|         | .5      |         |         |         | shed    | 1m:49s  | unicast |         |
| default | 10.10.1 | leaves  | S       | 65004   | establi | 0d:1h:1 | ipv4-   | [1/1/3] |
|         | .7      |         |         |         | shed    | 1m:43s  | unicast |         |
+---------+---------+---------+---------+---------+---------+---------+---------+---------+
------------------------------------------------------------------------------------------------
Summary:
4 configured neighbors, 4 configured sessions are established, 0 disabled peers
0 dynamic peers



