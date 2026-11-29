Here again the exercise expect the ping through srls2 to tail.

docker exec clab-dynamic-routing-bgp-host2 ping -c 3 -W 5 10.1.1.2

This continious to work.

The BGP neighbor output is, however, showing the non-esablished
stsate as expected:

$ docker exec -it clab-dynamic-routing-bgp-srl2 sr_cli "show network-instance default protocols bgp neighbor"
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
BGP neighbor summary for network-instance "default"
Flags: S static, D dynamic, L discovered by LLDP, B BFD enabled, - disabled, * slow
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+-------------------+----------------------------+-------------------+-------+----------+----------------+----------------+--------------+----------------------------+
|     Net-Inst      |            Peer            |       Group       | Flags | Peer-AS  |     State      |     Uptime     |   AFI/SAFI   |       [Rx/Active/Tx]       |
+===================+============================+===================+=======+==========+================+================+==============+============================+
| default           | 10.1.2.1                   | ebgp-peers        | S     | 65099    | active         | -              |              |                            |
| default           | 10.1.6.2                   | ebgp-peers        | S     | 65003    | established    | 0d:0h:52m:27s  | ipv4-unicast | [5/3/3]                    |
+-------------------+----------------------------+-------------------+-------+----------+----------------+----------------+--------------+----------------------------+

After thinking about it, we broke how we advertise ourselves to
srl1 (10.1.2.1). However, another valid route goes through srl3
(10.1.6.2) and the exercise did not change how we advertise
ourselves to srl3. The `traceroute` shows traffic going though
srl3.  Perhaps the exercise assummed that this route is not
active (it got activated after Exercise 2). Alternatively, we
can make the exercise work by improving the "break step", so:

```
enter candidate
set / network-instance default protocols bgp neighbor 10.1.2.1 peer-as 65099
set / network-instance default protocols bgp neighbor 10.1.6.2 peer-as 65099
commit now
```

and fixing the repair step so:
```
enter candidate
set / network-instance default protocols bgp neighbor 10.1.2.1 peer-as 65001
set / network-instance default protocols bgp neighbor 10.1.6.2 peer-as 65003
commit now
```

then the traffic does collapse.
