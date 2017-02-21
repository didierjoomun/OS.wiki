# Booting the x86

## Entering 16-bit Real mode 

When powering the PC (cold boot), the BIOS, Basic Input/Output System performs a series of test called Power On Self-Test (POST). BIOS runs INT 19h to start the boot process. The x86 processor starts in 16-bit Real mode.

INT 19h then loads the bootloader found in the boot device (HDD,Floppy,USB). The boot loader is found in the Master Boot Record, MBR. Once it's found, BIOS loads it in RAM at address 0x0000:07C00 only if the boot signature, 0x55AA / 0xAA55 is found at byte 500 depending whether the system is big endian or little endian. In the case of x86, it's little-endian. 

##  Entering the boot loader