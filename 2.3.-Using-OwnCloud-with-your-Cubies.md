## Installing OwnCloud

First you need to install mysql, apache and owncloud with apt-get:
<pre>
apt-get install mysql-server
apt-get install apache2
apt-get install owncloud
</pre>

After installation connect to your installation with a browser (e.g., http://10.1.1.20/owncloud/) and create your admin user. Check [OwnCloud installation](https://doc.owncloud.org/server/9.0/admin_manual/installation/source_installation.html) for details.

Based on the manual I tun the following commands too (for me only headers were not set):
<pre>
a2enmod rewrite
a2enmod headers
a2enmod env
a2enmod dir
a2enmod mime
service apache2 restart
</pre>

To enable ssl run the followings:
<pre>
a2enmod ssl
a2ensite default-ssl
service apache2 reload
</pre>

Now reload the admin page with https in your browser, e.g., https://10.1.1.20/owncloud/index.php/settings/admin#. Set the upload file size limit to 2GB if you wish in the File handling section and turn-on Enforce HTTPS in the security section.
