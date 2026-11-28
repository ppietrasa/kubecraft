Ping doesn't show loss nor recovery it simply works. Maybe slight
timing difference, but hard to notice. This is contrary to what the
exercise expects. Both srl1, and srl2 now of an alternative
route. Perhaps disabling the interface quickly trigers the faulty
route to be withdrawn..but then how quickly.. in previous
exercises the static route remained..hmm..

The traceroute before and after shows the difference.
After reestablishing the link the traceroute needs seconds to
adjust and show packets flowing thrugh the restored route.

Traceroute after:

$ docker exec clab-dynamic-routing-bgp-host1 traceroute -n -w 2 10.1.5.2
traceroute to 10.1.5.2 (10.1.5.2), 30 hops max, 60 byte packets
 1  10.1.1.1  1.276 ms  1.239 ms  1.226 ms
 2  10.1.2.2  1.316 ms  1.309 ms  1.308 ms
 3  10.1.6.2  1.306 ms  1.305 ms  1.308 ms
 4  10.1.5.2  0.532 ms  0.535 ms  0.526 ms


Traceroute after restoring the link:
$ docker exec clab-dynamic-routing-bgp-host1 traceroute -n -w 2 10.1.5.2

traceroute to 10.1.5.2 (10.1.5.2), 30 hops max, 60 byte packets
 1  10.1.1.1  0.913 ms  0.868 ms  0.849 ms
 2  10.1.3.2  0.921 ms  0.916 ms  0.909 ms
 3  10.1.5.2  0.289 ms  0.292 ms  0.288 ms


 BGB convergence is the process by which routers exchange
 updates about topology changes, such as link going down, or
 a new one being activated. Eventually routers reach a
 consistent view of the new topology.
