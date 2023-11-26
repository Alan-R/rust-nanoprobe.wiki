This page describes how heartbeats are sent, received, and how node death is detected.

There are two aspects of heartbeats: sending and expecting (receiving).
Although they are currently symmetric, there is nothing in the nanoprobe design which requires that
they be symmetric, or that the nanoprobe knows what the topology of the network is, or why
it should be exchanging heartbeats with a particular system.

Heartbeats are formatted using the AssimilationProtocol wire format, but never have a sequence number frame.
The "C" heartbeats were not cryptographically signed or encrypted.
It would be possible for them to be cryptographically signed, or encrypted, though
encryption would be a mistake, and would make attacking the keys easier since
the heartbeats always follow a known pattern and there are lots of them.

Doing it like it was done in the original version seems reasonable, as its more robust
in the presence of key rotation.

Heartbeat listeners are told what address to listen for, the "deadtime" value (when the peer agent should be declared dead),
and a "warntime" value when a late heartbeat should be logged.

# Heartbeat Topology
Nanoprobes are unaware of heartbeat topology, as the topology of heartbeats is controlled by the CMA
as it assigns systems to send and expect heartbeats.
The CMA normally assigns heartbeat partners to form one or more rings of communicating systems to cover the entire infrastructure.
Each system sends heartbeats to two or more systems, and expects heartbeats from these same systems.
Because of this, there is no single point of failure in the heartbeat topology.

Here are several possible heartbeat ring topologies. All but the first are network topology sensitive:
* A single ring for all systems
* A ring for each node on a switch, with one node in each switch forming a ring of all switches on a subnet,
with one node nominated from each subnet to create a ring for a site, and a ring connecting all sites.
* Create rings for each Kubernetes cluster
* Create rings for each VLAN.
* _etc_.

