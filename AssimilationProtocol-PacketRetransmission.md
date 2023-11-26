This page will eventually describe how packet retransmission works in the Assimilation protocol, including an explanation of how replay attacks are prevented. The code to do this in `C` can be found in [clientlib/fsprotocol.c](https://github.com/assimilation/assimilation-official/blob/rel_2_dev/clientlib/fsprotocol.c)

## Sequence Numbers
Packet sequence numbers in the AssimilationProtocol consist of three fields as shown in the table below:

Field Name | Type | Purpose
---- | ---- | ----
RequestId | uint64 | The sequence number relative to the current SessionId
SessionId | uint64 | The session id. Incremented each time the current endpoint restarts. Persisted to a file.
QueueId | uint16 | support for different communication paths. Unsure if it's used, and *I can no longer remember why it exists*.

The ordering of sequence numbers is (SessionId, RequestId), where SessionId is the most significant in comparision.
In other words (SessionId:2, RequestId:1) is greater than (SessionId:1, RequestId:2).

## About Replay Attacks
Replaying an old packet in the current session id, is simply ignored, since it represents a packet which has already been seen.
This happens occasionally in an unreliable communication environment.
Replaying an old packet from a previous session id, is logged as a possible replay attack.
It is presumed to occur only rarely under normal circumstances.
Saving the SessionId to persistent storage by all endpoints when they restart makes replay attacks impossible.

## Protocol Parameters
This protocol has a small window size (**2**), since high performance is not a goal,
and normally only a few packets are sent at a time.
Unacknowledged packets are retransmitted every **two seconds**, with a ACK timeout being triggered after **two minutes** (120 seconds).
Protocol Parameter | Value
---- | ----
Window Size | 2 packets
Retransmit Delay | 2 seconds
ACK timeout | 120 seconds

The sender will retransmit the oldest unacknowledged packet every 2 seconds, until an acknowledgement is received, or the ACK timeout is reached.
When a receiver receives the next packet in sequence from the other side, it will send an ACK packet.
The phrase "next packet in sequence" means either the next RequestId for the current SessionId, or any higher SessionId, accompanied by a RequestId
of 1.


## Unsequenced Packets
Heartbeats have no sequence numbers, as does the initial startup packet from a nanoprobe.
Nanoprobes will retransmit the unsequenced startup packet indefinitely, until it hears from the CMA.
There is no ACK timeout in this case.

* Is a replay attack on the startup packet possible? What would the consequence be?
* If the CMA's packet is signed with the "wrong" digital signature, this would cause the nanoprobe to keep resending the result forever
  screwing up logs, and whatnot with noise. _I've had this happen in testing._

