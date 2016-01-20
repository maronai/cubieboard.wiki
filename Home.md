Installing CubieTruck

Installing the NAND image

As a first step I downloaded Cubieez NAND image for CubieTruck from cubieboard.org.

Then I pushed the FEL button on CubieTruck and connected it to my machine while keeping the FEL button pushed at least 10 sec after plugged in.

I am using Windows so I installed PhoenixSuit 1.0.7 by running its installer PhoenixInstall.exe and also PhoenixDrvInstall.exe. After running PhoenixSuit.exe first it offered an immediate update to version 1.0.10, but it did not recognize the CubieTruck ven after restarting the laptop. Therefore in Windows Device Manager I installed the driver for the non-recognized USB device with Update Driver Software from the folder PhoenixSuit\Drivers.

In PhoenixSuit I choose the NAND image and after connecting the CubieTruck again with FEL button pushed PhoenixSuit automatically started the install procedure. It took ~10 minutes to finish, so be patient. After finishing CubieTruck rebooted and the OS was up and running. The initial username is cubie and the password cubieboard.

First steps on the new system

I used to install the joe text editor and also like to use locate, to find things easier on the filesystem. Before using locate updatedb should be run first.

apt-get install joe
apt-get install locate
updatedb
It is highly recommended to create your own userid and disable the default cubie user. To disable the user edit /etc/passwd and change in the cubie’s row the /bin/bash to /bin/false.

adduser hawai
joe /etc/passwd
You also need to add your user to the /etc/sudoers file. I simply have overwritten cubie with my username.

joe /etc/sudoers
You can change the hostname in /etc/hostname if you wish. You also need to add the new name the name to /etc/hosts

joe /etc/hostname
joe /etc/hosts
My /etc/hosts looks followings:

127.0.0.1       localhost
127.0.1.1       cubieboard2
127.0.2.1       hawaiscubie
I used to create alias for ls and for dir like this:

joe /etc/bash.bashrc
I usually add the followings to the end of the file:

alias ls='ls --color'
alias dir='ls -la'
Configuring the base system

Below there are some stuff I found useful for my system.

Ethernet problem (CubieTruck only)

The first problem I faced is that after connecting to the Truck with ssh, it was lagging, slow-ish and finally it hang. It was very easy to reproduce this problem after running top or couple of ls -l /. Unfortunately I do not remember anymore where I found the solution for this, but the problem is with the Gigabit ethernet adapter and after setting it to 100Mbit this problem disappears.

To solve this issue we can install ethtool:

apt-get install ethtool
And run the command:

ethtool -s eth0 speed 100 duplex full
Finally I added this line to /etc/init.d/networking right before exit 0, so that it will run automatically after reboot.

Setting up fix IP address

After this the next step was to set a fix IP address for my CubieTruck. So I edited /etc/network/interfaces in the following way:

#iface eth0 inet dhcp
iface eth0 inet static
address 10.1.1.30
netmask 255.255.255.0
gateway 10.1.1.1
Setting timezone

It is always good to have proper time data, so let’s set the timezone:

dpkg-reconfigure tzdata
Updating the base system

Updating and upgrading the system is also a good idea:

apt-get update
apt-get upgrade
apt-get autoremove
I had some problems with keyrings:

W: There is no public key available for the following key IDs:
9D6D8F6BC857C906
W: There is no public key available for the following key IDs:
7638D0442B90D010
W: There is no public key available for the following key IDs:
7638D0442B90D010
 NO_PUBKEY CBF8D6FD518E17E1
So I installed the folowings and debian-archive-keyring solved the problem:

apt-get install debian-keyring debian-archive-keyring
Setting up fstab

To reach NAND and SATA HDD easily I added them to /etc/fstab:

/dev/sda1        /mnt/1     ext4 defaults 0 0
/dev/sda2        /mnt/2     auto defaults 0 0
/dev/nanda       /mnt/a     auto defaults 0 0
/dev/nandb       /mnt/b     auto defaults 0 0
/dev/mmcblk0p1   /mnt/sd1   auto defaults 0 0
/dev/mmcblk0p2   /mnt/sd2   auto defaults 0 0


And created mount points:

cd /mnt
mkdir 1 2 a b
Moving the base system to the SATA drive

I find it a good idea to run the system not from the NAND but rather from a SATA drive. Of course it depends always on the use-case we you are applying your Cubie. I need it for sensor readings, wordpress, home automation and storage. On SATA HDD the Cubie runs faster too. Running from SDCard can be problematic, as it is not that fast either and the many read/writes can kill the SDCard pretty soon.

So first of let’s mount the NAND and SATA partitions:

mount /mnt/1
mount /mnt/a
After that I copied the everything from the root filesystem to the SATA drive. I used cp with option -a (same as -dpR) for archiving and -x to stay on one filesystem.

cp -ax / /mnt/1
The next step is to tell the Cubie where to boot from, so I edited uEnv.txt which can be found on /dev/nanda partition. This partition in general is used to set all kinds of boot options. My uEnv.txt has 3 lines and looks followings:

<pre>
console=tty0
extraargs=console=ttyS0,115200 hdmi.audio=EDID:0 \     
      disp.screen0_output_mode=EDID:1280x720p50 rootwait panic=10 \     
      rootfstype=ext4 rootflags=discard
nand_root=/dev/sda1
</pre>

Everything should be fine now and after a reboot the OS should come up from the SATA drive – fingers crossed :)