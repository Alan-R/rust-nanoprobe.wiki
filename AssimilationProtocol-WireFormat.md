# AssimilationProtocol Frame Formats

In the AssimilationProtocol, packets are built from sets of frames, which are then concatenated to produce packets.
Frames are all built as [Type-Length-Value](https://en.wikipedia.org/wiki/Type%E2%80%93length%E2%80%93value) (TLV) frames (similar to [LLDP](https://en.wikipedia.org/wiki/Link_Layer_Discovery_Protocol) and others).
Each frame has an integer type, an integer length, and a variable size value, whose format is determined by the frame type.
In the Assimilation TLV protocol, the type field is 2 bytes, the size integer is 4 bytes (both in network byte order).
An individual frame, then looks like this on the wire:

Type | Length  |Value...
--|----|-------
bb|bbbb|b...    

Packets consist of a series of these frames laid out together head-to-tail, without additional padding or concern for alignment.

## Basic TLV frame types

* **SignFrame** - [Digital Signature](https://en.wikipedia.org/wiki/Digital_signature) (mandatory) - not authenticated.
                  It indicates the type of signature and provides the signature data.
                  It's essentially a checksum of the following data (i.e., the whole packet).
                  The current implementation uses [SHA256](https://en.wikipedia.org/wiki/SHA-2) for these checksums.
* **CryptFrame** - Encryption Frame (optional)- indicating what type of encryption was used to encrypt the frame.
                   Its content field contains the encryption type, followed by the encrypted data.
                   When marshalling, it consumes all frames past it in the packet, and replaces them with itself (with encrypted content).
                   When de-marshalling, it expands the encrypted content into the original set of frames.
* **CompressFrame** - Compression Frame (optional) - indicating what kind of compression was used to compress the frame.
                      Similar to the CryptFrame, it consumes all frames past itself in the packet, and replaces them with itself.

Only SignFrame is required by the protocol, but these must be the first frames in a packet, and must be present in this order (if they're present).
Other frames can occur in any order. Because of the way marshaling works, this means we encrypt compressed frames - which is much better than trying to compress encrypted frames.

* **SeqnoFrame** - a sequence number frame (used by the reliable protocol)
* **AddrFrame** - a network address (any one of several types)
* **CstringFrame** - a NUL-terminated `C`-style string
* **IntFrame** - an integer (2, 3, 4 or 8 byte integers)
* **SeqnoFrame** - an protocol sequence number - consisting of a 64-bit request id, a 32-bit session id, and a 16 bit queue id.
* **IpPortFrame** - an [IP address](https://en.wikipedia.org/wiki/IP_address) with a port number. The address can be either an IPv4 or an IPv6 address.

## Additional Frame Types
All other frame types are effectively one of these formats with a different FrameType, indicating more specifically how this data is used, while being based one of these basic formats above.
* **WallClockFrame** a 64-bit local time in microseconds relative to the UNIX epoch.
* **IPAddrFrame** an IPv4 or IPv6 address expressed in binary.
* **MacAddrFrame** a 6 or 8 byte MAC address frame
* **DiscoverName** the name of a discovery action
* **DiscoverJSON** Detailed information on a discovery action in [JSON](https://en.wikipedia.org/wiki/JSON) format.
* **JPDiscoverFrame** JSON-formatted output from a discovery process.
* **ConfigJSONFrame** JSON nanoprobe configuration from the CMA as a NUL-terminated C string.
* **KeyIDFrame** provides the name of a key id
* **PubCurve25519PubKeyFrame** Raw bytes of a [Curve25519](https://en.wikipedia.org/wiki/Curve25519) Public key.

These are most (but not all) of the packets for communication between the CMA and the nanoprobe from the original design.
In the original design, certain things were sent as individual fields, accompanying JSON,
when JSON with the appropriate JSON-schema would have been a better choice.
It would probably be a good idea to rectify that oversight.
_**There are more types than this. Need to add them here, or decide to eliminate them**_

## Types of JSON messages if things were done like they should be
Each of these would have its own JSON schema definition for validation.
In addition, extra validation of the data is likely warranted.

* Initial startup nanoprobe information (to CMA)
* Initial nanoprobe configuration (ConfigJSONFrame above - from CMA)
* Start sending heartbeats to address (sign them with nanoprobe's private key??) (from CMA)
* Stop sending heartbeats to address (from CMA)
* Start expecting heartbeats from address (validate using peer nanoprobe's public key??) (from CMA)
* Stop expecting heartbeats from address (from CMA)
* Initiate Discovery request (from CMA)
* Terminate Discovery request (from CMA)
* Discovery result changes (to CMA)
* Initiate Monitoring request (from CMA)
* Terminate Monitoring request (from CMA)
* Monitoring result changes (to CMA)