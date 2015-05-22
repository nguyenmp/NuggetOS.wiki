Initially, we need to set up some registers and "allocate" some space for our bootloader and kernel to run.
````
+--------------------+ 0xFFFF (high memory)
|                    |
|    Free   Space    |
|                    |
|--------------------| (stack pointer initialized here @ 4096)
|                    |
|    Stack  Space    |
|                    |
|                    |
|--------------------| 0x07C0 + 512 bytes + 4096 bytes (stack segment initialized here @ $)
|                    |
|    Disk Buffer     |
|                    |
|--------------------| 0x07C0 + 512 bytes
|  Bootloader  Code  |
|--------------------| 0x07C0 (BIOS loads 512 bytes here) (data segment initialized here)
|                    |
+--------------------+ 0x0000 (low memory)
````