# Technical Spec:
## Performance:
 1. IPC: around 1.5ms/per echo request for debug version, and 0.6ms/per echo request with O2 optimization on an i7-7700Hq laptop. There should be big space for performance improvement.
 2. RPC: around 5 ms/per echo request for debug version.

## Memory usage: 
 Average of 10MB resident memory and 70MB virtual memory, with 7 threads ( 8MB stack per thread ). It can be configured to shrink to 4 threads when necessary.

## Tested Architecture:
*    Intel i386, 32bit
*    Intel X86_64, 64bit

## Architectures to support:
*    ArmV7, 32bit & 64bit


## Platforms to support:
*    Linux
*    Windows

