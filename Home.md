Welcome to the notes wiki!

## Boards
[[RZ/G2L SMARC Boot]]

[[RZ/G2UL SMARC Boot]]

[[RZ/G2H HiHope Boot]]

[[RZ/V2L Avnet Boot]]

[[RZ/V2H EVK Boot]]

[[RZ/G3S SMARC Boot]]

[[Mainline]]

## SoC IDs
[[SoC ID]]

## Profile
[[profile]]

## eMMC Setup
[[eMMC]]

## BSP Builds
* [[VLP/G v3.0.6-update3 for RZ/G2H]]
* [[VLP/G v3.0.6-update3 for RZ/G2L]]


**General Notes**

xxx


**TFTP**
Allow TFTP uploads from board to host
<pre>
sudo vi /etc/default/tftpd-hpa


</pre>


<pre>
# TFTP PC -> board    (make sure file in /var/lib/tftpboot  has group read set, chmod +x xxxx)

$ tftp -g -r desktop-shell.so 10.10.10.30

$ tftp 10.10.10.30 -c get devmem2

    ### note, if devmem2 was built with Yocto, devmem2 will want to look in /lib64 for the libraries (so just copy the form /lib to /lib64, or make a symlink)

$ tftp 10.10.10.30 -c put /tmp/link_reg.txt
                      put localfile remotefile

systemctl status tftpd-hpa.service


</pre>

## devmem2 read multiple
read.sh
<pre>
#!/bin/bash

# Starting address
start_address=0x10860000

# Number of registers to read
num_registers=4096

# Size of each register (in bytes)
register_size=4

for (( i=0; i<$num_registers; i++ )); do
    address=$((start_address + i * register_size))
    value=$(devmem2 $address l | grep Read)
    echo "Register at 0x$address: $value"
done
</pre>
<pre>
./read.sh > /tmp/link_reg.txt
</pre>





