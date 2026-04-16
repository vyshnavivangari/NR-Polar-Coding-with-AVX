# NR-Polar-Coding-with-AVX
Polar Encoding/Decoding for control channel in NR with use of Intel's AVX intrinsics to reduce latency

Polar codes nature of having lengths in terms of 2^n suits absolutely to use AVX intrinsics to process them in 128 bits or 256 bits or 512 bits at a time instead of processing them 32 bits at a time with u32. 

Lets say when Polar encoder input length N = 512 bits, in conventional C coding using u32, it requires 16 times processing to complete the encoding/decoding of 512-length input sequence. Whereas using the AVX intrinsics, it takes 2 times (with 256 bit vector extension intrinsic) processing only reducing the processing by 80% and there by decreasing the latency of Encoder or Decoder in NR PHY layer processing.
