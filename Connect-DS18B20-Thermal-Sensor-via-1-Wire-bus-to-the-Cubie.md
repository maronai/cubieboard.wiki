First read the article about <a title="Connect DS18B20 Thermal Sensor via 1-wire bus" href="http://docs.cubieboard.org/tutorials/cb1/customization/ds18b20_via_1-wire" target="_blank">connecting the thermal sensor to your Cubie</a>. You can read more about the sensor here: <a title="DS18B20 Data Sheet" href="http://datasheets.maximintegrated.com/en/ds/DS18B20.pdf" target="_blank">DS18B20 Data Sheet</a>. The<a title="Cubieboard expansion ports" href="http://docs.cubieboard.org/products/a10_cubieboard/expansion_ports" target="_blank"> Cubie's expansion ports</a> description can be found here.
<h2>Configuring and compiling the kernel</h2>
My guide is based on the instructions on <a title="Cimpiling kernel for Cubies" href="http://linux-sunxi.org/Linux_Kernel" target="_blank">how to compile kernel for Cubieboards</a>.

Installing kernel source files:
<pre>apt-get install linux-source-3.4.79-sun7i</pre>
Unpacking the kernel source:
<pre>cd /usr/src
7z x linux-source-3.4.79-sun7i.tar.7z
tar xf linux-source-3.4.79-sun7i.tar</pre>

To configure the kernel we can run make menuconfig in the kernel source folder. First let's copy the current system's config file to the kernel source folder. Menuconfig needs ncurses-devel, so we have to install it:

<pre>apt-get install libncurses5-dev
cp /boot/config-3.4.79-sun7i /usr/src/linux-source-3.4.79-sun7i
cd /usr/src/linux-source-3.4.79-sun7i
make menuconfig</pre>
Configure the followings:
<pre>Device Drivers  ---&gt;
    [*] GPIO Support  ---&gt;
        &lt;*&gt;   GPIO Support for sunxi platform 
    &lt;*&gt; Dallas's 1-wire support  ---&gt;
        &lt;*&gt; 1-wire sunxi support
        1-wire Bus Masters  ---&gt;
            &lt;*&gt; GPIO 1-wire busmaster
        1-wire Slaves  ---&gt;
            &lt;*&gt; Thermal family implementation
    &lt;*&gt; Generic Thermal SysFs driver
</pre>
After the first trial to build the kernel I realized that there were 2 files missing for a module (rtxxx7x), so I had to curl these files from GitHub:
<pre>apt-get install curl

curl https://raw.githubusercontent.com/mmplayer/cubian-packages/master/linux-image-3.4.79-headless-sun7i/lib/firmware/3.4.79-sun7i/rtxx7x/RT2870STA.dat &gt;RT2870STA.dat

curl https://raw.githubusercontent.com/mmplayer/cubian-packages/master/linux-image-3.4.79-headless-sun7i/lib/firmware/3.4.79-sun7i/rtxx7x/RT2870STACard.dat &gt;RT2870STACard.dat
</pre>
After this we need to build and install the kernel with as many jobs as many processors there are in the system. Just for fun add date to see how much time was spent with the compilation:
<pre>date; make -j$(nproc) ARCH=arm uImage modules; date
make modules_install</pre>
We have to copy the uImage to nanda so that it is loaded at boot time:
<pre>mount /dev/nanda /mnt/a
mv /mnt/a/uImage /mnt/a/uImage.orig
cp /usr/src/linux-source-3.4.79-sun7i/arch/arm/boot/uImage /mnt/a/uImage</pre>
<h3>Cross compiling the kernel (optional)</h3>
Compiling the kernel on your laptop may be more convenient and might be faster. In order to do that we have to install arm-linux-gnueabihf if you are using Ubuntu, otherwise check out the <a title="Toolchains for Cubie cross compilation" href="http://linux-sunxi.org/Toolchain" target="_blank">needed toolchains</a>.
<pre># apt-get install arm-linux-gnueabihf
# make -j$(nproc) ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- uImage modules

# make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- INSTALL_MOD_PATH=output  modules_install
</pre>
We have to copy uImage and the modules to the destination system.
<pre>arch/arm/boot/uImage to /dev/nanda/uImage
output/lib/modules/3.4.XXX/* to /lib/modules/3.4.XXX/*
</pre>
<h3>Configuring boot options</h3>
We have to edit script.bin, so that the proper GPIO is activated for 1-wire. First we need to convert script.bin to a text file we can edit:
<pre>bin2fex /mnt/a/script.bin &gt; /mnt/a/script.fex
</pre>
We should add or edit 2 sections in script.fex to look something like this if your 1-wire device(s) are connected to PH7 which is port 37 on the cubie:
<pre>[gpio_para]
gpio_used = 1
gpio_num = 2
gpio_pin_1 = port:PB11
gpio_pin_2 = port:PH7

[w1_para]
w1_used = 1
gpio = 2
</pre>
When we are ready we have to create script.bin from script.fex:
<pre>mv /mnt/a/script.bin /mnt/a/script.bin.orig
fex2bin /mnt/a/script.fex &gt; /mnt/a/script.bin
</pre>
Finally restart your cubie and pray you did not screw up anything ;)
<h3>Testing</h3>
To check whether your own kernel is running:
<pre>cat /proc/version</pre>
If you get the followings then it's not your kernel:
<pre>root@cubietruck:/mnt/a# cat /proc/version
Linux version 3.4.79 (aaron@cubietech) (gcc version 4.6.3 (Ubuntu/Linaro 4.6.3-1ubuntu5) ) #1 SMP PREEMPT Thu Dec 25 09:30:25 CST 2014
</pre>
Your's should look similar to the followings:
<pre>&lt;hawai@cubietruck:~$ cat /proc/version
Linux version 3.4.79-sun7i (root@cubietruck) (gcc version 4.9.2 (Debian 4.9.2-10) ) #2 SMP PREEMPT Thu Dec 24 10:41:03 CET 2015
</pre>
Check what you can find in the /sys/bus/w1/devices directory. You should see something like this:
<pre>hawai@koszegcubie:~/cubieboard/temperature$ dir /sys/bus/w1/devices/
total 0
drwxr-xr-x 2 root root 0 Jan  7 14:10 .
drwxr-xr-x 4 root root 0 Jan  7 14:10 ..
lrwxrwxrwx 1 root root 0 Jan  7 14:18 28-000004bf5892 -&gt; ../../../devices/w1_bus_master1/28-000004bf5892
lrwxrwxrwx 1 root root 0 Jan  7 14:18 28-000004cd5159 -&gt; ../../../devices/w1_bus_master1/28-000004cd5159
lrwxrwxrwx 1 root root 0 Jan  7 14:10 w1_bus_master1 -&gt; ../../../devices/w1_bus_master1
hawai@koszegcubie:~/cubieboard/temperature$
</pre>
<h3>Reading scripts</h3>
You can find all my scripts I use to read and visualize measurements on <a title="Hawai's Cubieboard project on GitHub" href="https://github.com/maronai/cubieboard" target="_blank">github </a>including some other files that may be useful for you, e.g., .config, script.fex and uImage.

Enjoy ;)