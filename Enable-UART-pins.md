### 1. Go to /boot.

> cd /boot

### 2. Backup the uEnv.txt file.

> sudo cp uEnv.txt uEnv.txt.backup

### 3. Open uEnv.txt with sudo privileges.

> sudo nano uEnv.txt

### 4. Point a specific library from /lib/firmware as overlay address. The part of a final version of uEnv.txt which enables UART4:

...<br>
> ###U-Boot Overlays###<br>
> ###Documentation: http://elinux.org/Beagleboard:BeagleBoneBlack_Debian#U-Boot_Overlays<br>
> ###Master Enable<br>
> enable_uboot_overlays=1<br>
> \# UART 4<br>
> uboot_overlay_addr0=/lib/firmware/BB-UART4-00A0.dtbo

...

### 5. Save and reboot BBB
