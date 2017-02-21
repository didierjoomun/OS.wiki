# Booting the x86

## Entering 16-bit Real mode 

When powering the PC (cold boot), the BIOS, Basic Input/Output System performs a series of test called Power On Self-Test (POST). BIOS runs INT 19h to start the boot process. The x86 processor starts in 16-bit Real mode.

INT 19h then loads the bootloader found in the boot device (HDD,Floppy,USB). The boot loader is found in the Master Boot Record, MBR. Once it's found, BIOS loads it in RAM at address 0x0000:07C00 only if the boot signature, 0x55AA / 0xAA55 is found at byte 500 depending whether the system is big endian or little endian. In the case of x86, it's little-endian. 

##  Entering the boot loader

We can now start by creating a small bootable(x55AA signature) but without any boot code.

boot.asm : 
```  
    BITS 16

start:

    times 510-($-$$) db 0   ; Pad code with zero
    dw  0xAA55              ; Boot signature
```

This file can be assembled with nasm : 

```
nasm boot.asm
```

Once assembled, we can have a look at the output file called boot using a HEX viewer : 
```
$ xxd boot
0000000: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000010: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000020: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000030: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000040: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000050: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000060: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000070: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000080: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000090: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000a0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000b0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000c0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000d0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000e0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000f0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000100: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000110: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000120: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000130: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000140: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000150: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000160: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000170: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000180: 0000 0000 0000 0000 0000 0000 0000 0000  ................
0000190: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00001a0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00001b0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00001c0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00001d0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00001e0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00001f0: 0000 0000 0000 0000 0000 0000 0000 55aa  ..............U.

```

We can now bot our computer with QEMU using the file boot as our disk : 

```
$ qemu-system-i386 -curses -hda boot
SeaBIOS (version 1.9.1-5.el7_3.1)

iPXE (http://ipxe.org) 00:03.0 C980 PCI2.10 PnP PMM+07F97830+07EF7830 C980

Booting from Hard Disk...

```

We can see that QEMU detects the hard disk as bootable but nothing happens as there is useful code in the MBR.

## Calling BIOS functions

Now, as we have our bootable disk, we can start putting some code in the MBR. 

We will start by printing a simple character on the screen.

```
$ cat boot.asm
    BITS 16

start:
    mov ah,0x0e             ; Print a character
    mov al,'D'              ;
    int 0x10                ; print call
loop:
    jmp loop

print_str:
    times 510-($-$$) db 0   ; Pad code with zero
    dw  0xAA55              ; Boot signature
```

Running QEMU again will give the following output : 

```
 SeaBIOS (version 1.9.1-5.el7_3.1)

iPXE (http://ipxe.org) 00:03.0 C980 PCI2.10 PnP PMM+07F97830+07EF7830 C980

Booting from Hard Disk...
D

```

As we can see, the have a character 'D' printed on QEMU !