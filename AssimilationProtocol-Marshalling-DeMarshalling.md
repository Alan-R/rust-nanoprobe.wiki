# Marshalling/DeMarshalling Packets in the AssimilationProtocol
This describes how frames are assembled into a packet, and conversely taken from wire format to a sequence of frames.
## Marshalling
The C code used this methodology to marshal data for transmission:
1. Walk through all the frames, computing the total size of all frames together
2. Allocate enough memory for a packet large enough to contain all the frames (ignoring shrinking from compression)
3. From the last frame to the first frame, put the contents of each frame into the last unused space in the allocated packet buffer
4. For a compression frame, or an encryption frame, replace the contents of the portion of the packet currently constructed with the compressed or encrypted version of the packet, keeping track of the "true" size of the packet-so-far.
5. When the first frame (always a signature frame) is completed, the process is complete - return the constructed packet.

Note that the code validates the content of each frame before constructing the result

## De-Marshaling
This is the methodology that the C code uses for this task.
1. Walk through the frames from the first to the last, tracking the offset as you go.
2. Determine the type of the frame from the current offset inside the packet.
4. Call the raw frame constructor for the frame type, which will return a pointer to a Frame object.
5. Raw frame constructors always validates the data which is being passed to it to ensure its validity.
6. For the encryption frame type, it replaces the remaining portion of the packet buffer with the decrypted contents.
7. For the compression frame type, it replaces the remaining portion of the packet buffer with the uncompressed data.
   Note that this requires allocating enough space for the decompressed data, which can be dramatically larger than the compressed data.
   This implies that the API for calling these raw frame constructors has to permit this reallocation process.
8. The packet size should be exactly big enough for the frames, with no space left over at the end.
   Once the end is reached, the process is complete, and the list of Frames is returned.

This abstract process should work nicely in Rust, although the API will likely need to take into account Rust's memory safety rules.

