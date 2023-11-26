This page describes how heartbeats are sent, received, and how node death is detected.

There are two aspects of heartbeats: sending and expecting (receiving).
Although they are currently symmetric, there is nothing in the nanoprobe design which requires that
they be symmetric, or that the nanoprobe knows what the topology of the network is, or why
it should be exchanging heartbeats with a particular system.

Heartbeats are formatted using the AssimilationProtocol wire format, but never have a sequence number frame.
The "C" heartbeats were not cryptographically signed or encrypted.
It would be possible for them to be cryptographically signed, or encrypted, though
encryption would not add value, and would make attacking the keys easier since
the heartbeats always follow a known pattern and there are lots of them.

Doing it like it was done in the original version seems reasonable, as its more robust
in the presence of key rotation.

Heartbeat listeners are told what address to listen for, the "deadtime" value (when the peer agent should be declared dead),
and a "warntime" value when a late heartbeat should be logged.

