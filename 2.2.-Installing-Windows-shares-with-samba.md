I did the followings to install samba. First I installed samba and added the first user with <code>smbpasswd</code>, created a linux partition on <code>/dev/sda2</code> with <code>fdisk</code>, set up <code>storage</code> folder after formatting the partition and set proper permissions for the folder. Samba requires some settings in the <code>fstab</code> for the partition it uses. You can find an example <code>fstab</code> in the repo.

<pre>
apt-get install samba
smbpasswd -a myuser
mkfs.ext4 /dev/sda2
mount /mnt/2
mkdir /mnt/2/storage
chgrp sambashare /mnt/2/storage
chmod g+w /mnt/2/sambashare
</pre>

After this the <code>/etc/samba/smb.conf</code> needs to be set up properly, you can find an example in the system folder of this repository. A more detailed description is available <a target="_blank" href="https://www.samba.org/samba/docs/using_samba/appa.html">here</a>. Don't forget to restart the server:

<pre>
/etc/init.d/samba restart
</pre>

I also edited <code>/etc/group</code> and added <code>myuser</code> to the <code>sambashare</code> group.

Testing samba:
<pre>
apt-get install smbclient
smbclient -L myserver -U myuser
</pre>

I got a problem with one of my users and whatever I did I got the following error: <code>session setup failed: NT_STATUS_LOGON_FAILURE</code>. In the logfile I found the followings:
<pre>
[2016/01/24 18:35:47.705089,  0] ../source3/smbd/smbXsrv_session.c:1265(smbXsrv_session_update)
  smbXsrv_session_update: global_id (0xff9bee98) store failed - NT_STATUS_INVALID_PARAMETER
[2016/01/24 18:35:47.705611,  0] ../source3/smbd/sesssetup.c:374(reply_sesssetup_and_X_spnego)
  smb1: Failed to update session for vuid=17145 - NT_STATUS_INVALID_PARAMETER
</pre>

I ended up using a different username, as nothing else helped to fix the problem.

If everything is fine <code>smbclient -L myserver -U myuser</code> should produce something similar to the following output:
<pre>
Domain=[ETERNAL] OS=[Unix] Server=[Samba 4.1.17-Debian]

        Sharename       Type      Comment
        ---------       ----      -------
        IPC$            IPC       IPC Service (Samba 4.1.17-Debian)
        Storage         Disk      Storage place
Domain=[ETERNAL] OS=[Unix] Server=[Samba 4.1.17-Debian]

        Server               Comment
        ---------            -------
        CUBIETRUCK           Samba 4.1.17-Debian

        Workgroup            Master
        ---------            -------
        ETERNAL              CUBIETRUCK
</pre>

If you want to check what users are in the smbpasswd database you can run <code>pdbedit -L -v</code>.
