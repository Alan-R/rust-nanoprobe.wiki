This page describes the states that the protocol goes through, including connection initialization, and recovery of system outages.
Most of the things discussed in this page are found in more detail in the file [clientlib/fsprotocol.c](https://github.com/assimilation/assimilation-official/blob/rel_2_dev/clientlib/fsprotocol.c) in the original `C` code.

# Nanoprobe join actions
Having a nanoprobe join the collective is relatively straightforward, and is controlled largely by the CMA.
The process looks something like this:

1. Nanoprobe boots up.
1. Nanoprobe fetches its copy of the CMA's public key, and it's own public and private keys.
1. Nanoprobe performs known required discovery actions (what OS and version is it running, basic network topology)
1. Nanoprobe initializes the protocol to either the configured CMA address, or the reserved multicast address, if none configured.
1. Nanoprobe sends its identification and required discovery results to the CMA.
1. CMA determines which node(s) will be its heartbeat partners (if any)
1. CMA sends appropriate heartbeat connection notices to start heartbeats for all the affected nodes
1. CMA sends "stop listening" notifications to the formerly connected nodes
1. CMA sends "start expecting" notifications to the all the affected nodes
   It is important that the other actions are performed first, so that the heartbeat processes have time
   to start up, so that false initial death notifications are avoided.
1. CMA sends initial discovery actions to the new nanoprobe
1. CMA responds to discovery results, following up with discovery operations and/or monitoring actions as a result of the discovery results.
   This general idea of sending more commands based on the results of the previous commands continues indefinitely.

# Nanoprobe death actions
Once a nanoprobe is declared dead by its heartbeat partners, the following process is carried out by the CMA:
1. CMA sends commands to its former partners telling them to stop expecting heartbeats from dead node
1. CMA sends commands to its former partners telling them to start sending to and expecting heartbeats from each other

# Connection FSA
The protocol startup and shutdown procedures are governed by a finite state automaton (FSA) or machine.
This behavior is described by the following tables:
* FSA Action List - list of actions the FSA is prepared to take
* FSA Input List - list of possible inputs to the FSA
* FSA State List - list of states that the connection process (and this FSA) can be in.
* FSA action matrix - the actions to take when a new input arrives.
* FSA state transition matrix - the next state to take when a new input arrives, after performing the required actions.

The state transaction and action matrices are both sized (_#States_ **x** _#Inputs_).
Those matrices effectively describe how the protocol behaves when connecting and disconnecting.
This FSA does **not** track the management of the routine management of the reliable protocol.
Things like management of sequence numbers and retransmission are handled inline by the code.

## FSA Actions
Action name | What it does
---- | ----
ACKTO | Log that we timed out waiting for an ACK that never came
SNDNAK | send a NACK to our wannabe peer _(not used?)_
ACKME | ACK our peer through the current packet's sequence number
SNDSHUT | send a CONNSHUT packet to our peer (generates a recursive call to the FSA)
NOSHUT | flush the pending un-acked CONNSHUT packet ([reference](https://trello.com/c/mLIA2fXJ))
TIMER | Start the shutdown timer
NOTIME | Cancel the shutdown timer
DEBUG | Insert extra debugging into the logs - added in by other actions, not in the FSA.
OOPS | Something bad (illegal) occurred
CLOSE | Begin the process of closing the connection

The FSA specification used by the `C` code supports multiple actions for a given transition.
The table above is ordered in which the actions would be taken, when multiple actions are specified.
To understand this in detail (like when writing the new code, referencing the existing `C` code will be required).

## FSA Inputs
Input name | meaning
-------- | ------
GOTSTART | Got a request to communicate with the far side.
REQSEND | Got a request to send a packet from our side.
NAK | Got a NAK on this connection from other end. _(Is this used?)_
REQSHUTDOWN | Got a local request to shut down this connection.
RCVSHUTDOWN | Got a remote request to shut down this connection.
ACKTIMEOUT | Got an ACK timeout after sending a packet.
OUTALLDONE | All output is complete - none is currently pending.
SHUT_TO | Got a timeout waiting for shutdown to complete.

During graceful shutdowns, the endpoint requesting the shutdown sends a
REQSHUTDOWN message to the other side to shut down the connection.
The other side then shuts down its side and queues a RCVSHUTDOWN message to the requesting side.

Once both local and remote shutdown has occurred, the connection is torn down by
both sides.


## FSA States
State Name | Significance
----- | -----
NONE | Initial state before the connection has started up.
INIT | Initializing the connection (starting to open it).
UP| Connection is fully open.
SHUT1 | Got REQSHUTDOWN message No OUTDONE input, or CONNSHUT message yet.
SHUT2 | Got CONNSHUT message, Waiting for OUTDONE.
SHUT3 | Got OUTDONE input, waiting for CONNSHUT message.


## FSA Next State Diagram
When writing the Rust code, please reference the code, not this table,
since it was just copied from the code, and may contain undetected errors.

STATE| START | REQSEND| NAK | REQSHUT | RCVSHUT | ACKTIMEOUT | ALLOUTDONE | SHUT_TO
---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ----
NONE | UP | INIT| NONE | NONE | SHUT2 | NONE | NONE | NONE
INIT | INIT | INIT| INIT | SHUT1 | SHUT2 | NONE | NONE | NONE
UP | UP | UP| NONE | SHUT1 | SHUT2 | UP | UP | UP
SHUT1 | SHUT1 | SHUT1 | NONE | SHUT1 |  SHUT2 | NONE | SHUT3 | NONE
SHUT2 | SHUT2 | SHUT2 | NONE | SHUT2 | SHUT2 | NONE | NONE | NONE
SHUT3 | SHUT3 | SHUT3| NONE | SHUT3 | NONE | NONE | SHUT3 | NONE

## FSA Action Diagram
For the FSA action diagram, please consult the code, as this is a rather complex table,
with many entries having multiple actions.