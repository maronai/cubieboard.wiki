I did the followings to install samba.

<pre>apt-get install samba
mkdir /mnt/2/storage
chgrp sambashare /mnt/2/storage
chmod g+w /mnt/2/sambashare
smbpasswd -a myuser
</pre>

After this the config file has to be fixed, you can find an example in the system folder of this repository.

I also edited <code>/etc/groups</code> and added myuser to the sambashare group.
