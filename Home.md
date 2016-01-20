<h1>Installing CubieBoard and CubieTruck</h1>
Below you can find a description how I installed my CubieBoards and CubieTruck.

<h2>Installing the NAND image</h2>
As a first step I downloaded <a title="Cubieez image" href="http://dl.cubieboard.org/model/cubietruck/Image/Cubieez/cubieez-hdmi/" target="_blank">Cubieez </a>NAND image for CubieTruck from cubieboard.org.

Then I pushed the FEL button on CubieTruck and connected it to my machine while keeping the FEL button pushed at least 10 sec after plugged in.

I am using Windows so I installed <a title="PhoenixSuit 1.0.7" href="http://dl.cubieboard.org/software/tools/livesuit/PhoenixSuit1.0.7.rar" target="_blank">PhoenixSuit</a> 1.0.7 by running its installer PhoenixInstall.exe and also PhoenixDrvInstall.exe. After running PhoenixSuit.exe first it offered an immediate update to version 1.0.10, but it did not recognize the CubieTruck ven after restarting the laptop. Therefore in Windows Device Manager I installed the driver for the non-recognized USB device with Update Driver Software from the folder PhoenixSuit\Drivers.

In PhoenixSuit I choose the NAND image and after connecting the CubieTruck again with FEL button pushed PhoenixSuit automatically started the install procedure. It took ~10 minutes to finish, so be patient. After finishing CubieTruck rebooted and the OS was up and running. The initial username is cubie and the password cubieboard.
<h2>First steps on the new system</h2>
I used to install the joe text editor and also like to use locate, to find things easier on the filesystem. Before using locate updatedb should be run first.
<pre>apt-get install joe
apt-get install locate
updatedb</pre>
It is highly recommended to create your own userid and disable the default cubie user. To disable the user edit /etc/passwd and change in the cubie's row the /bin/bash to /bin/false.
<pre>adduser hawai
joe /etc/passwd</pre>
You also need to add your user to the /etc/sudoers file. I simply have overwritten cubie with my username.
<pre>joe /etc/sudoers</pre>
You can change the hostname in /etc/hostname if you wish. You also need to add the new name the name to /etc/hosts
<pre>joe /etc/hostname
joe /etc/hosts
</pre>
My /etc/hosts looks followings:
<pre>127.0.0.1       localhost
127.0.1.1       cubieboard2
127.0.2.1       hawaiscubie
</pre>
I used to create alias for ls and for dir like this:
<pre>joe /etc/bash.bashrc
</pre>
I usually add the followings to the end of the file:
<pre>alias ls='ls --color'
alias dir='ls -la'
</pre>
<h2>Configuring the base system</h2>
Below there are some stuff I found useful for my system.
<h3>Ethernet problem (CubieTruck only)</h3>
The first problem I faced is that after connecting to the Truck with ssh, it was lagging, slow-ish and finally it hang. It was very easy to reproduce this problem after running top or couple of ls -l /. Unfortunately I do not remember anymore where I found the solution for this, but the problem is with the Gigabit ethernet adapter and after setting it to 100Mbit this problem disappears.

To solve this issue we can install ethtool:
<pre>apt-get install ethtool</pre>
And run the command:
<pre>ethtool -s eth0 speed 100 duplex full</pre>
Finally I added this line to /etc/init.d/networking right before exit 0, so that it will run automatically after reboot.
<h3>Setting up fix IP address</h3>
After this the next step was to set a fix IP address for my CubieTruck. So I edited /etc/network/interfaces in the following way:
<pre>#iface eth0 inet dhcp
iface eth0 inet static
address 10.1.1.30
netmask 255.255.255.0
gateway 10.1.1.1</pre>
<h3>Setting timezone</h3>
It is always good to have proper time data, so let's set the timezone:
<pre>dpkg-reconfigure tzdata</pre>
<h3>Updating the base system</h3>
Updating and upgrading the system is also a good idea:
<pre>apt-get update
apt-get upgrade
apt-get autoremove</pre>
I had some problems with keyrings:
<pre>W: There is no public key available for the following key IDs:
9D6D8F6BC857C906
W: There is no public key available for the following key IDs:
7638D0442B90D010
W: There is no public key available for the following key IDs:
7638D0442B90D010
 NO_PUBKEY CBF8D6FD518E17E1
</pre>
So I installed the folowings and debian-archive-keyring solved the problem:
<pre>apt-get install debian-keyring debian-archive-keyring</pre>
<h3>Setting up fstab</h3>
To reach NAND and SATA HDD easily I added them to /etc/fstab:
<pre>/dev/sda1        /mnt/1     ext4 defaults 0 0
/dev/sda2        /mnt/2     auto defaults 0 0
/dev/nanda       /mnt/a     auto defaults 0 0
/dev/nandb       /mnt/b     auto defaults 0 0
/dev/mmcblk0p1   /mnt/sd1   auto defaults 0 0
/dev/mmcblk0p2   /mnt/sd2   auto defaults 0 0


</pre>
And created mount points:
<pre>cd /mnt
mkdir 1 2 a b</pre>
<h3>Moving the base system to the SATA drive</h3>
I find it a good idea to run the system not from the NAND but rather from a SATA drive. Of course it depends always on the use-case we you are applying your Cubie. I need it for sensor readings, wordpress, home automation and storage. On SATA HDD the Cubie runs faster too. Running from SDCard can be problematic, as it is not that fast either and the many read/writes can kill the SDCard pretty soon.

So first of let's mount the NAND and SATA partitions:
<pre>mount /mnt/1
mount /mnt/a</pre>
After that I copied the everything from the root filesystem to the SATA drive. I used cp with option -a (same as -dpR) for archiving and -x to stay on one filesystem.
<pre>cp -ax / /mnt/1</pre>
The next step is to tell the Cubie where to boot from, so I edited uEnv.txt which can be found on /dev/nanda partition. This partition in general is used to set all kinds of boot options. My uEnv.txt has 3 lines and looks followings:
<pre>console=tty0
extraargs=console=ttyS0,115200 hdmi.audio=EDID:0 \     
      disp.screen0_output_mode=EDID:1280x720p50 rootwait panic=10 \     
      rootfstype=ext4 rootflags=discard
nand_root=/dev/sda1</pre>
Everything should be fine now and after a reboot the OS should come up from the SATA drive - fingers crossed :)
<h2></h2>