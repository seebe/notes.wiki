# RZ G3S SMARC Boot

## Boot from USB
<pre>

On Board:
=> usb start
=> usb info
=> fatload usb 0:1 0x4C000000 rzg2_initramfs.cpio.gz
=> fatload usb 0:1 0x48080000 Image-smarc-rzg3s.bin
=> fatload usb 0:1 0x48000000 Image-r9a08g045s33-smarc.dtb
=> setenv bootargs 'initrd=0x4C000000,32M'
=> booti 0x48080000 - 0x48000000


</pre>