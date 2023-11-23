# The Assimilation Communications Protocol
This protocol was outlined in the [Assimilation Systems blog](http://assimilationsystems.com/reliable-no-news-is-good-news-protocol/) back a number of years ago, where it was described a reliable no news is good news (RNNIGN) protocol. An [even earlier article](https://techthoughts.typepad.com/managing_computers/2013/07/assimilation-packet-formats.html) provides details on Assimilation message formats.

## General Protocol Characteristics

This protocol is designed to support an essentially unlimited number of nanoprobes (hundreds of thousands or more) connected to a central system - the CMA. This communication must have the following characteristics:
* **Reliable**: Requests sent to a nanoprobe must be received unless the nanoprobe restarts.
  Reports from nanoprobes to the CMA must be received unless the nanoprobe restarts.
* **Scalable**: the CMA must allow simultaneous communication with all its essentially unlimited number of clients.
* **Secure**: Communication must be Confidential, Authenticated, and Authorized.
  The commands given to nanoprobes are run under very high levels of privilege, and the results are security-sensitive in many cases.
* **Infrequent**: After initial startup, nanoprobes only need to report changes in status, which are designed to be infrequent, commonly not changing for days or months.
* **Quiet on the network**: because of the scalability goals, excess verbosity on the network cannot be tolerated.

The _infrequent_, _quiet_, and _scalable_ criteria work together to eliminate TCP as the bottom level transport mechanism.
The _reliable_ and _secure_ criteria implies that raw UDP cannot be used by itself.
As a result, we built a custom protocol on top of UDP, incorporating these criteria.

As seems clear, these are a daunting and challenging set of criteria.
The protocol that supports these criteria is detailed in the subsequent section and associated articles.

## Protocol Details
The following sections (wiki pages) describe various aspects of this protocol.
* [**WireFormat**](https://github.com/Alan-R/rust-nanoprobe/wiki/AssimilationProtocol-WireFormat) - a frame-level view of the format of frames within packets.
* [**Marshalling/DeMarshalling**](https://github.com/Alan-R/rust-nanoprobe/wiki/AssimilationProtocol-Marshalling-DeMarshalling) - how packets are assembled from frames.
* [**Heartbeats**](https://github.com/Alan-R/rust-nanoprobe/wiki/AssimilationProtocol-Heartbeats) - how heartbeats are used to determine agent (node) death
* [**PacketRetransmission**](https://github.com/Alan-R/rust-nanoprobe/wiki/AssimilationProtocol-PacketRetransmission) - description of how packet retransmision works in the protocol.
* [**ProtocolStateDiagram**](https://github.com/Alan-R/rust-nanoprobe/wiki/AssimilationProtocol-ProtocolStateDiagram) - the various states that the protocol goes through, including protocol startup, and node death.
* [**SecurityConsiderations**](https://github.com/Alan-R/rust-nanoprobe/wiki/AssimilationProtocol-SecurityConsiderations) - how communication is secured to provide confidentiality, authentication and authorization.

***
# Left Over Stuff - make sure this is all eventually incorporated into the various sections
Some of the most important properties of this protocol are listed below:
* It is authenticated and encrypted using elliptic curve public key cryptography (using libsodium), without relying on an external PKI infrastructure.
* It is very quiet on the network. An established communication channel can remain idle for weeks at a time with no packets exchanged.
* Nanoprobe death is detected by a unique _O(1)_ heartbeat system.
* Agent death detection has no single point of failure
* Packet compression is provided by zlib
* Uses SHA256 to provide strong guarantees of data integrity.
* The CMA is authenticated through pre-distributed public keys.
* Nanoprobes are authenticated using the [TOFU](https://en.wikipedia.org/wiki/Trust_on_first_use) (trust on first use) methodology
* Low level packet format data encoding uses a binary type-length-value (TLV) format.