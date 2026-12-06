# Olivetti M4 Version ba2054 2.03 11/15/93 BIOS reverse engineering
Quick disassembly of [Olivetti M4-4X/M4-6X/PCS4XX T.1](https://theretroweb.com/motherboards/s/olivetti-m4-4x-m4-6x-pcs4xx-t-1) BIOS out of curiosity.

# Quirks
- It can take Boot Sector over SERIAL PORT 😮 at B482 it sends lone letter 't' (maybe for Trasmissione?) to first Serial port, receives 512 bytes into 7C00 <- standard bootsector loading address and size, and executes it. Neato!
- it does output some debug info 049F over first serial port. Too lazy to trace how to trigger it, but when engaged it expects * to output current error number and after that * executes CPU test while g continues doing something?
- Dead code: Keyboard Controller takes custom commands I dont know (A8).
- Dead code: EA78 Keyboard Controller test function has a minor bug, it writes wrong error status, but ~mostly works.
- Dead code: F177 totally broken Keyboard test function that 1 disables Keybaord clock so no data will come back and 2 doesnt wait for command ACK (FA). WTF is this 😀 thankfully its all in dead (as far as I can tell) unused code.
- finally real Keyboard test 9DA6. Returns status code between 0 and 8.

# ba2054 BIOS 2.03 source code
Dissasemble progress ~80%, annotation ~40%. [Listing](https://github.com/raszpl/Olivetti_BIOS/blob/main/ba2054.bin.lst), [IDA C style Header file](https://github.com/raszpl/Olivetti_BIOS/blob/main/ba2054.bin.h), [IDA 9.3 Free i64 database](https://github.com/raszpl/Olivetti_BIOS/raw/main/ba2054.bin.i64).
