Welcome to the notes wiki!


[[RZ/G2L SMARC Boot]]

[[RZ/G2UL SMARC Boot]]

[[RZ/G2H HiHope Boot]]

[[RZ/V2L Avnet Boot]]

[[RZ/G3S SMARC Boot]]

## Profile
[[profile]]

## eMMC Setup
[[eMMC]]

## BSP Builds
* [[VLP/G v3.0.6-update3 for RZ/G2H]]
* [[VLP/G v3.0.6-update3 for RZ/G2L]]


**General Notes**

<pre>
# TFTP PC -> board    (make sure file in /var/lib/tftpboot  has group read set, chmod +x xxxx)

$ tftp -g -r desktop-shell.so 10.10.10.30

$ tftp 10.10.10.30 -c get devmem2

</pre>

