# The Assimilation Communications Protocol
This protocol was outlined in the [Assimilation Systems blog](http://assimilationsystems.com
/reliable-no-news-is-good-news-protocol/) back a number of years ago, where it was described a reliable no news is good news (RNNIGN) protocol. An [even earlier article](https://techthoughts.typepad.com/managing_computers/2013/07/assimilation-packet-formats.html) also provides background.

## General Protocol Characteristics
Some of the most important properties of this protocol are listed below:
* It is authenticated and encrypted using elliptic curve public key cryptography (using libsodium), without relying on an external PKI infrastructure.
* It is very quiet on the network. An established communication channel can remain idle for weeks at a time with no packets exchanged.
* Nanoprobe death is detected by a unique _O(1)_ heartbeat system.
* Agent death detection has no single point of failure
* Packet compression is provided by zlib
* Uses SHA256 to provide strong guarantees of data integrity.
* The CMA is authenticated through pre-distributed public keys.
* Nanoprobes are authenticated using the TOFU (trust on first use) methodology
* Low level packet format data encoding uses a binary type-length-value format.


