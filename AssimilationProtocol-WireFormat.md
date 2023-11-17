# AssimilationProtocol Frame Formats

In the AssimilationProtocol, packets are built from sets of frames, which are then concatenated to produce packets.
Frames are all built as [Type-Length-Value](https://en.wikipedia.org/wiki/Type%E2%80%93length%E2%80%93value) (TLV) frames (similar to LLDP and others).
Each frame has an integer type, an integer length, and a variable size value, whose format is determined by the frame type.
In the Assimilation TLV protocol, the type field is 2 bytes, the size integer is 4 bytes (both in network byte order).
An individual frame, then looks like this on the wire:

Type | Length  |Value...
--|----|-------
bb|bbbb|b...    

Packets consist of a series of these frames laid out together head-to-tail, without additional padding or concern for alignment.

## Basic TLV frame types

* **SignFrame** - [Digital Signature](https://en.wikipedia.org/wiki/Digital_signature) (**not** optional) - not authenticated. It indicates the type of signature and provides the signature data. It's essentially a checksum of the following data (i.e., the whole packet).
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
* **CstringFrame** - a NUL-terminated C-style string
* **IntFrame** - an integer (2, 3, 4 or 8 byte integers)
* **IpPortFrame** - an [IP address](https://en.wikipedia.org/wiki/IP_address) with a port number. The address can be either an IPv4 an IPv6 address.

## Additional Frame Types
All other frame types are effectively one of these formats with a different FrameType, indicating more specifically how this data is used, while being based one of these basic formats above.
_**There are more types than this. Need to add them here**_