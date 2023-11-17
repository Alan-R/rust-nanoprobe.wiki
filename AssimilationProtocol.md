# The Assimilation Communications Protocol
This protocol was outlined in the [Assimilation Systems blog](http://assimilationsystems.com/reliable-no-news-is-good-news-protocol/) back a number of years ago, where it was described a reliable no news is good news (RNNIGN) protocol. An [even earlier article](https://techthoughts.typepad.com/managing_computers/2013/07/assimilation-packet-formats.html) provides details on Assimilation message formats.

## General Protocol Characteristics
_**Need to take a higher level view on why this is necessary at all, and go from there including philosophy, and enough details so that continued reading is encouraged...**_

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

## Protocol Details
The following sections (wiki pages) describe various aspects of this protocol.
* [**WireFormat**](https://github.com/Alan-R/rust-nanoprobe/wiki/AssimilationProtocol-WireFormat) - a frame-level view of the format of packets on the wire.
* [**Marshalling/DeMarshalling**](https://github.com/Alan-R/rust-nanoprobe/wiki/AssimilationProtocol-Marshalling-DeMarshalling) - how packets are assembled from frames.
* [**Heartbeats**](https://github.com/Alan-R/rust-nanoprobe/wiki/AssimilationProtocol-Heartbeats) - how heartbeats are used to determine agent (node) death
* [**ProtocolStateDiagram**](https://github.com/Alan-R/rust-nanoprobe/wiki/AssimilationProtocol-ProtocolStateDiagram) - the various states that the protocol goes through, including protocol startup, and node death.
* [**SecurityConsiderations**](https://github.com/Alan-R/rust-nanoprobe/wiki/AssimilationProtocol-SecurityConsiderations) - how communication is secured