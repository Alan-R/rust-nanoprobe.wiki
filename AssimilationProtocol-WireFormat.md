This describes the format of packets on the wire.

## TLV frame types

* **SignFrame** - [Digital Signature](https://en.wikipedia.org/wiki/Digital_signature)(optional) - currently not cryptographically secure.  This Frame is not optional.  It indicates the type of signature and provides the signature data.
* **CryptFrame** - Encryption Frame (optional)- indicating what type of encryption was used to encrypt the frame.
* **CompressFrame** - Compression Frame (optional) - indicating what kind of compression was used to compress the frame.
* **SeqnoFrame** - a sequence number frame (used by the reliable protocol)
* **AddrFrame** - a network address (any one of several types)
* **CstringFrame** - a NUL-terminated C-style string
* **IntFrame** - an integer (2, 3, 4 or 8 byte integers)
* **IpPortFrame** - an [IP address](https://en.wikipedia.org/wiki/IP_address) with a port number. The address can be either an IPv4 an IPv6 address.

_**There are more types than this. Need to add them here**_