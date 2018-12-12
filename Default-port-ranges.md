SCION infrastucture elements use assorted well-known ports for communication, either directly on the host's IP stack (e.g. Prometheus monitoring) or via the dispatcher (SCION control plane traffic). To make things more consistent, actual deployments should default to these ports:

## Dispatcher

The dispatcher should always listen on port 30041. It typically has no monitoring port (this may change at some later date).

## Base services (BS, PS, CS etc)

Element|Control Plane|Monitoring
-------|-------------|----------
Beacon|30252|30452
Path|30253|30453
Certificate|30254|30454
SCIONd|30255|30455

## Border Routers

Border routers are more complex, in that they have control plane ports, data plane ports internally and ports for talking to other Border routers. Also, in some cases, more than one BR may be running on a given machine, so BRs use port ranges for different purposes. Deployments should always start with the lowest ports and use them in sequence (no gaps).

Purpose|Port Range
-------|----------
Control Plane|30242 - 30251
Monitoring|30442 - 30451
Data Plane*|30043 - 30052

\* This includes both links to other BRs as well as the AS-internal listening port

## SIG
Purpose|Port
-------|----------
Control Plane|30256
Monitoring|30456
Data Plane*|30053

\* This is the encapsulated traffic between SIGs.