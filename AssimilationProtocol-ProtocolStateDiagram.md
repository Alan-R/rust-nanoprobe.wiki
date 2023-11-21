This page describes the states that the protocol goes through, including connection initialization, and recovery of system outages.
Most of the things discussed in this page are found in more detail in the file [clientlib/fsprotocol.c](https://github.com/assimilation/assimilation-official/blob/rel_2_dev/clientlib/fsprotocol.c) in the original `C` code.

# Connection FSA
The connection startup and shutdown procedures are governed by a finite state automaton (FSA) or machine.

## FSA States

State Name | Significance
----- | -----
NONE | Initial state before anything has happened
INIT | Initializing the connection (starting to open it)
UP| Connection is fully open
SHUT1 | Got REQSHUTDOWN message No OUTDONE input, or CONNSHUT message yet
SHUT2 | Got CONNSHUT message, Waiting for OUTDONE
SHUT3 | Got OUTDONE input, waiting for CONNSHUT message

## FSA Inputs
Input name | meaning
-------- | ------
GOTSTART | Initializing queues to start up this connection
REQSEND | Got a request to send a packet from our side
NAK | Got a NAK on this connection from other end
REQSHUTDOWN | Got a local request to shut down this connection
RCVSHUTDOWN | Got a remote request to shut down this connection
ACKTIMEOUT | Got an ACK timeout after sending a packet
OUTALLDONE | All output is complete - none pending
SHUT_TO | Got a shutdown timeout

## FSA Actions
Action name | What it does
---- | ----
ACKTO | Log that we timed out waiting for an ACK that never came
SNDNAK | send a NACK to our wannabe peer (not used?)
ACKME | ACK our peer through the current packet's sequence number
SNDSHUT | send a CONNSHUT packet to our peer (generates a recursive call to the FSA)
NOSHUT | flush the pending un-acked CONNSHUT packet ([reference](https://trello.com/c/mLIA2fXJ))
TIMER | Start the shutdown timer
NOTIME | Cancel the shutdown timer
DEBUG | Insert extra debugging into the logs - added in by other actions, not in the FSA.
OOPS | Something bad (illegal) occurred
CLOSE | Begin the process of closing the connection

The FSA specification used by the C code supports multiple actions for a given transition.
The table above is ordered in which the actions would be taken, when multiple actions are specified.

## FSA Next State Diagram
STATE| START | REQSEND| NAK | REQSHUT | RCVSHUT | ACKTIMEOUT | ALLOUTDONE | SHUT_TO
---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ----
NONE | UP | INIT| NONE | NONE | SHUT2 | NONE | NONE | NONE
INIT | INIT | INIT| INIT | SHUT1 | SHUT2 | NONE | NONE | NONE
UP | UP | UP| NONE | SHUT1 | SHUT2 | UP | UP | UP
SHUT1 | SHUT1 | SHUT1 | NONE | SHUT1 |  SHUT2 | NONE | SHUT3 | NONE
SHUT2 | SHUT2 | SHUT2 | NONE | SHUT2 | SHUT2 | NONE | NONE | NONE
SHUT3 | SHUT3 | SHUT3| NONE | SHUT3 | NONE | NONE | SHUT3 | NONE