# Technical Spec:
## Performance:
 1. IPC: around 1.5ms/per echo request for debug version, and 125us/per echo request with O2 optimization on an i7-7700Hq laptop. There should be big space for performance improvement.
 2. RPC: around 1.5ms/per echo request for release version, 500ms/per echo request for built-in-router version.
 3. stream over RPC: about 1700 msg/sec in async mode, and about 1000 msg/sec in sync mode, 2000msg/sec for built-in-router version.

## Memory usage: 
 Average of 10MB resident memory and 70MB virtual memory, with 7 threads ( 8MB stack per thread ). It can be configured to shrink to 3 threads when necessary.

## Tested Architecture:
*    Intel i386, 32bit
*    Intel X86_64, 64bit
*    ArmV7, 32bit ( Raspberry PI/2 )

## Architectures to test:
*    AArch64

## Platforms supported:
*    Linux

## Platforms to support:
*    Windows

