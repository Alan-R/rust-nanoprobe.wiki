This section describes how data security is managed and maintained in the AssimilationProtocol.
In particular, the protocol must ensure
* **Data integrity** - that the data received is exactly the data transmitted
* **Authentication/Authorization** - that packets come from a known, and known to be authentic source
                                     Packets from the CMA (properly authenticated) are always authorized.
* **Confidential** - Packet data sent back and forth cannot be easily eavesdropped
* **Proof against Replay Attacks** - It should be difficult or impossible for a CMA request replayed at a later time to be treated as legitimate
The previously existing C code did a good job of meeting these criteria.

# Data Integrity
All packets have a digital signature Frame (checksum) at the beginning.
In addition, all non-heartbeat packets are encrypted using [libsodium](https://doc.libsodium.org/), using public key encryption methods
which ensures both integrity and authenticity.

# Authentication/Authorization
All packets are encrypted by libsodium.
The CMA's public key is provided to all clients, and its private key is provided to the CMA.
Each nanoprobe has its own public/private key pair.
When a nanoprobe connects to the CMA, it provides its public key in that initial connection method.
Nanoprobes are authenticated on a Trust-On-First-Use (TOFU) basis.

# Confidentiality
Because all non-heartbeat data is encrypted using libsodium, it is naturally confidential.

# Proof Against Replay attacks

**The code did something here, I don't remember what it was. Need to read the code.**

