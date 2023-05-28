## Notes

All values are encoded in little-endian order

## Header

A PFV file starts with a header of the following format:

```
struct {
    magic: [u8;8], // PFVIDEO\0
    version: u32,   // 102
    width: u16,
    height: u16,
    framerate: u16,
    samplerate: u16,
    channels: u16,
    num_qtable: u16,
    qtables: [[u16:64];num_qtable],
}
```

## Packets

Immediately following the header are a series of packets. Each packet has the following structure:

```
struct PFV_Packet {
    packet_type: u8,
    packet_len: u32,
    payload: [u8;packet_len],
}
```

Packet type indicates how to interpret the packet payload. Valid packet types are:
- 0: End-of-file marker
- 1: I-Frame | Drop Frame
- 2: P-Frame
- 3: Audio

Other arbitrary packet types may be written by custom encoders - a conforming decoder should skip any packet types it does not recognize.

### EOF

Indicates no further packets to be read.

### I-Frame | Drop Frame

A packet with the type 1 may be either an i-frame or a drop frame. A payload length of 0 indicates a drop frame (which indicates a frame that is unchanged since the previous frame).

Otherwise, the packet contains an encoded frame. Packet payload is a tightly packed bit stream and read as follows:

- First, read 16 bytes from stream. Each 8 bits is a normalized probability for one of 16 tokens. A huffman tree is constructed from this table.
- Read 3 bytes from stream. Each 8 bits is an index into the q-table array defined in the header. This indicates the q-table to use for decoding the Y, U, and V planes respectively.
- For each plane (Y, U, and V):
  - For each 16x16 macroblock in plane:
    - Read 256 run-length-encoded coefficients from bit stream

### P-Frame

Contains a frame which is encoded as a delta since the previous frame. As with i-frames, the packet payload is a tightly packed bit stream and read as follows:

- First, read 16 bytes from stream. Each 8 bits is a normalized probability for one of 16 tokens. A huffman tree is constructed from this table.
- Read 3 bytes from stream. Each 8 bits is an index into the q-table array defined in the header. This indicates the q-table to use for decoding the Y, U, and V planes respectively.
- For each 16x16 macroblock in all three planes:
  - Read 1 bit indicating whether block has non-zero motion vectors
  - Read 1 bit indicating whether block has coefficients
  - If block has non-zero motion vectors:
    - Read pair of signed 7-bit values indicating X/Y pixel offset for this block
- For each plane (Y, U, and V):
  - For each 16x16 macroblock in plane:
    - If corresponding block header indicates block has coefficients:
      - Read 256 run-length-encoded coefficients from bitstream
    - Otherwise, you may either skip decoding DCT coefficients for this macroblock (simply copying block pixels from the previous frame), OR you may simply set all of the coefficients for each subblock to 0 (when decoded, this will result in a 16x16 block filled with the value 128, which when expanded in the -255..255 delta range will become a 0 delta). The latter option may be useful in a GPU decoder to avoid branching per block, for instance.

### Audio

Audio packets are heavily based on the QOA audio format, except that data is little endian instead of big endian. Audio packets are decoded as follows:

- Read u16 total number of samples per channel in audio packet.
- Until total number of samples have been read:
  - Read u16 number of samples per channel in frame
  - Read u16 number of slices in frame
  - For each channel:
    - Read LMS state (i16 x 4 history, i16 x 4 weight)
  - For each slice in frame:
    - Read u64 slice
    - Decode up to 20 samples from slice according to [QOA spec](https://phoboslab.org/log/2023/04/qoa-specification)

## Run-length Encoding

I-Frame and P-Frame packets both make use of run length encoding to compress subblock DCT coefficients. Using the constructed huffman tree, this is performed as follows:

- Until target coefficient buffer is filled:
  - Read huffman-coded zero run length. This indicates number of zeroes to place into target buffer.
  - Read huffman-coded bit size. This indicates the bit size of the coefficient value which follows.
  - If coefficient bit length is >0:
    - Read signed coefficient given by previous number of bits & sign-extend to i16, place into target buffer. Note that this is NOT huffman-coded.