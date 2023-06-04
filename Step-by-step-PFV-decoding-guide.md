The following document outlines the exact sequential set of steps necessary to decode a PFV video stream into YUV color planes.
It has been written against the 2.1.1 version of the codec.

Note that all data is little-endian

## Decoding headers

1. Read 8-byte magic identifier from stream (should be ASCII encoded "PFVIDEO\0")
2. Read uint32 version from stream (should be 211)
3. Read uint16 width, height, & framerate from stream
4. Read uint16 value indicating number of qtables in file.
5. For each qtable as indicated by previous count:
   1. Read 64 uint16s from stream, forming the row-major components of this q-table

Note: width and height indicate final un-padded size of Y plane. However, internally each color plane will be padded to the nearest multiple of 16 on each axis.

The exact formula used internally for this is:

```c
pad_width = width + (16 - (width % 16)) % 16;
pad_height = height + (16 - (height % 16)) % 16;
```

And is applied to each plane independently. Note that U/V planes will be padded from half the extents of the Y plane (4:2:0 subsampling)

## Decoding packets

1. Read uint8 packet identifier from stream.
2. Read uint32 packet length from stream.
3. Read [packet length] bytes from stream as packet payload.
3. Switch on packet identifier:
   1. 0 = end-of-stream marker (indicates that no further packets follow)
   2. 1 = decode iframe (if packet length > 0) or drop frame (if packet length == 0)
   3. 2 = decode pframe
   4. Other unknown packet types should simply be skipped

## Drop frames

A drop frame simply indicates a frame with no change since the previous frame. There is no payload.

## I-frames

Encodes a key frame with no delta information.  
Treat packet payload as tightly packed bitstream.

1. Read 16 8-bit values from stream. These indicate probability values for each of 16 possible tokens in the huffman coding for this frame.
2. Build a huffman tree from this table.
3. Read three 8-bit values from stream. These indicate q-table indices for Y, U, and V planes respectively (index into qtables read during header parsing)
4. For each Y, U, and V plane:
   1. For each 16x16 macroblock in plane:
      1. Until 256 coefficients have been unpacked:
         1. Read huffman-coded number of zeroes from bitstream.
         2. Read huffman-coded coefficient bit size from bitstream.
         3. Write number of zeroes to output block coefficients
         4. If coefficient bit size > 0:
            1. Read [coefficient bit size] bits (*not* huffman-coded) from bitstream, and sign-extend to i16.
            2. Write coefficient to output block coefficients
      1. For each chunk of 64 coefficients (representing coefficients for each 8x8 subblock)
         1. Decode into 8x8 DCT matrix by scanning zig-zag ordered coefficients, multiplying by corresponding value in q-table for this plane, multiply by DCT scale factors, and then convert to 24.8 fixed point (these can all be rolled into a single multiply).
         2. Perform inverse DCT on each column of the DCT matrix, and then on each row of result.
         3. Convert each element to integer, add 128 & clamp to uint8 to get final pixel values for this subblock.

## P-frames

Encodes an inter-frame as a motion compensated delta since the previous frame.  
Treat packet payload as a tightly packed bitstream.

1. Read 16 8-bit values from stream. These indicate probability values for each of 16 possible tokens in the huffman coding for this frame.
2. Build a huffman tree from this table.
3. Read three 8-bit values from stream. These indicate q-table indices for Y, U, and V planes respectively (index into qtables read during header parsing)
4. For each Y, U, and V plane:
   1. For each 16x16 macroblock in plane:
      1. Read 1 bit indicating whether block has motion vectors.
      2. Read 1 bit indicating whether block has DCT coefficients
      3. If block has motion vectors:
         1. Read a pair of 7-bit signed values indicating X/Y values for motion vector
      4. Otherwise, block motion vectors can be treated as (0, 0)
5. For each Y, U, and V plane:
   1. For each 16x16 macroblock in plane:
      1. Copy macroblock from previous frame at block location plus motion vectors read in previous step
      2. If block has DCT coefficients:
         1. Until 256 coefficients have been unpacked:
            1. Read huffman-coded number of zeroes from bitstream.
            2. Read huffman-coded coefficient bit size from bitstream.
            3. Write number of zeroes to output block coefficients
            4. If coefficient bit size > 0:
               1. Read [coefficient bit size] bits (*not* huffman-coded) from bitstream, and sign-extend to i16.
               2. Write coefficient to output block coefficients
         2. For each chunk of 64 coefficients (representing coefficients for each 8x8 subblock)
            1. Decode into 8x8 DCT matrix by scanning zig-zag ordered coefficients, multiplying by corresponding value in q-table for this plane, multiply by DCT scale factor, and convert to 24.8 fixed point.
            2. Perform inverse DCT on each column of the DCT matrix, and then on each row of result.
            3. Multiply by 2 & convert to integer to get per-pixel delta values for this subblock.
         3. Add delta values to macroblock copied from previous frame and clamp to uint8 to get final pixel values for this macroblock