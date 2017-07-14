This description is based on the [Sunxi Mainline Kernel Howto](https://linux-sunxi.org/Mainline_Kernel_Howto) Another good source of information is [How to build the mainline kernel](http://www.cubieforums.com/index.php/topic,2841.msg18806.html?PHPSESSID=94i3ilgu1js759nqve3ae1hc02#msg18806).

## Creating bootable SD card

This description is based on [Sunxi Bootable SD Card](https://linux-sunxi.org/Bootable_SD_card) description.

Insert SD card in the system. To see what partitions are available:
<pre>
cat /proc/partitions
</pre>

My system looks followings:
<pre>
root@cubietruck:/usr/src# cat /proc/partitions
major minor  #blocks  name

  93        0    7520256 nand
  93        1      65536 nanda
  93        2    7340032 nandb
  93        3      98304 nandc
   8        0  976762584 sda
   8        1   20971520 sda1
   8        2  955790040 sda2
 179        0   15622144 mmcblk0
 179        1      16384 mmcblk0p1
 179        2   15604736 mmcblk0p2
   8       16 1953512448 sdb
   8       17 1953511424 sdb1
</pre>

My SDCard is mmcblk0 and has 2 partiotions mmcblk0p1 and mmcblk0p2.

### Cleaning the SD card

If you wish to clear the card with keeping the partition table use this command:
<pre>
dd if=/dev/zero of=/dev/mmcblk0 bs=1k count=1023 seek=1
</pre>

In case you want to erase the whole card including the partition table use this one:
<pre>
dd if=/dev/zero of=/dev/mmcblk0 bs=1M count=1
</pre>

### Partitioning

Partition the card with a 16MB boot partition starting at 1MB, and the rest as root partition with sfdisk 2.25.2.
<pre>
sfdisk -R /dev/mmcblk0
cat &lt;&lt;EOT | sfdisk --in-order -L -uM /dev/mmcblk0
1,16,c
,,L
EOT
</pre>
Or other alternative for this with sfdisk version 2.26 or above (I did not check):
<pre>
blockdev --rereadpt /dev/mmcblk0
cat &lt;&lt;EOT | sfdisk /dev/mmcblk0
1M,16M,c
,,L
EOT
</pre>

Formatting the card:
<pre>
mkfs.vfat /dev/mmcblk0p1
mkfs.ext4 /dev/mmcblk0p2
</pre>

## Compiling u-boot

First of all let's install dtc (devicd tree compiler), that is needed for u-boot and clone the u-boot repository.
<pre>apt-get install device-tree-compiler
cd /usr/src
git clone git://git.denx.de/u-boot.git
cd u-boot
</pre>

Configure compilation for our board and make the target:
<pre>
make Cubieboard2_defconfig
make
</pre> 

I tried the same for Cubietruck, but got an error:
<pre>
make Cubietruck_defconfig
make
<...>
ld.bfd: u-boot-spl section `.rodata' will not fit in region `.sram'
ld.bfd: region `.sram' overflowed by 1132 bytes
scripts/Makefile.spl:254: recipe for target 'spl/u-boot-spl' failed
make[1]: *** [spl/u-boot-spl] Error 1
Makefile:1334: recipe for target 'spl/u-boot-spl' failed
make: *** [spl/u-boot-spl] Error 2
</pre>

I donwloaded the latest released version of u-boot and surprise-surprise with that it worked:
<pre>
wget ftp://ftp.denx.de/pub/u-boot/u-boot-2016.05.tar.bz2
bzip2 -d u-boot-2016.05.tar.bz2
tar xf u-boot-2016.05.tar
cd u-boot-2016.05
make Cubietruck_defconfig
make
</pre>

### Installing bootloader (u-boot)

This command will write the previously compiled <i>u-boot-sunxi-with-spl.bin</i> to the SD Card. Please note that you will need different version of this for Cubietruck and Cubieboard2, so you need to compile u-boot for all boards separately.

<pre>
dd if=/usr/src/u-boot/u-boot-sunxi-with-spl.bin of=/dev/mmcblk0 bs=1024 seek=8
</pre>

### Creating boot.scr

Boot.scr is made from boot.cmd, so first lets create the file boot.cmd on the boot partition with the followings. In case you want to use the SD Card's second partition as root, then use root=/dev/mmcblk0p2 instead of root=/dev/sda1. In case of CubieBoard2 you should replace sun7i-a20-cubietruck.dtb with sun7i-a20-cubieboard2.dtb.

For me both settings were working with my CubieTruck:

<pre>
setenv bootargs console=ttyS0,115200 earlyprintk root=/dev/sda1 rootwait panic=10
load mmc 0:1 0x43000000 sun7i-a20-cubietruck.dtb
load mmc 0:1 0x42000000 zImage
bootz 0x42000000 - 0x43000000
</pre>

<pre>
fatload mmc 0 0x46000000 zImage
fatload mmc 0 0x49000000 sun7i-a20-cubietruck.dtb
setenv bootargs console=ttyS0,115200  root=/dev/sda1 rootwait panic=10 ${extra}
bootz 0x46000000 - 0x49000000
</pre>

Earlyprintk is for debugging purposes, if everything goes fine you can leave it out from boot.cmd.

Creating the boot.scr:
<pre>
mkimage -C none -A arm -T script -d boot.cmd boot.scr
</pre>

## Compiling the latest kernel
Download latest mainline kernel, configure it, play with menuconfig if you want::
<pre>
cd /usr/src
wget https://cdn.kernel.org/pub/linux/kernel/v4.x/linux-4.6.tar.xz
xz -d linux-4.6.tar.xz
tar xf linux-4.6.tarcd linux-4.6
make ARCH=arm sunxi_defconfig
make menuconfig
</pre>

Compile kernel, dtbs and modules and install modules
<pre>
make zImage dtbs modules modules_install
</pre>

It complained about missing bc, with an error message similar to this:
<pre>
/bin/sh: 1: bc: not found
make[2]: *** [kernel/timeconst.h]
</pre>

So I installed bc and re-run make:
<pre>
apt-get install bc
make zImage dtbs modules modules_install
</pre>

## Creating rootfs

TBD based on [Sunxi manual for bootable SD card](https://linux-sunxi.org/Bootable_SD_card#Rootfs). I used the rootfs on my SATA HDD, so I just us SDCard for booting.

## Final steps

We need to copy both the kernel and the dtb file to the boot partition (in case of cubietruck please copy sun7i-a20-cubietruck.dtb instead):

<pre>
mount /dev/mmcblk0p1 /mnt/sd1
cp /usr/src/linux-4.6/arch/arm/boot/zImage /mnt/sd1
cp /usr/src/linux-4.6/arch/arm/boot/dts/sun7i-a20-cubieboard2.dtb /mnt/sd1
</pre>

So if everything went fine, then you should have the followings in your boot partition:

<pre>
root@cubietruck:/mnt/sd1# dir
total 3392
drwxr-xr-x 2 root root   16384 May 29 14:38 .
drwxr-xr-x 8 root root    4096 Dec 25 10:51 ..
-rwxr-xr-x 1 root root     192 May 29 11:13 boot.cmd
-rwxr-xr-x 1 root root     264 May 29 11:14 boot.scr
-rwxr-xr-x 1 root root   30801 May 29 08:44 sun7i-a20-cubietruck.dtb
-rwxr-xr-x 1 root root 3415160 May 29 12:51 zImage
</pre>

And now try to boot from your SD Card, good luck :)
