To have a mail delivery system exim4 can be installed and configured as smarthost. I used this description on <a target="_blank" href="http://askubuntu.com/questions/167043/how-do-i-configure-exim4-to-send-mail-through-a-password-protected-ssl-smtp-mail">stackoverflow</a>.

<pre>
apt-get install exim4
dpkg-reconfigure exim4-config
</pre>

* General type of mail configuration: mail sent by smarthost; received via SMTP or fetchmail
* System mail name: \<your hostname\>
* IP-address to listen on for incoming SMTP connections: 127.0.0.1
* Other destinations for which mail is accepted: \<your hostname\>
* Machines to relay mail for: \<leave this blank\>
* IP address or host name of the outgoing smarthost: mail.example.com::587
* Hide local mail name in outgoing mail?
    * Yes - all outgoing mail will appear to come from your gmail account
    * No - mail sent with a valid sender name header will keep the sender’s name
* Keep number of DNS-queries minimal (Dial-on-Demand)? No
* Delivery method for local mail: \<choose the one you prefer\>
* Split configuration file into small files? Yes (you need to edit one of the files next)

Edit <code>/etc/exim4/passwd.client</code> and add your account details:
<pre>mail.example.com:email address:password
</pre>

Restart exim with the followings:

<pre>update-exim4.conf
/etc/init.d/exim4 restart
</pre>


For testing just simply echo something and pipe in a mail and check what happens in the logs:

<pre>echo "test" | mail youremail@address.com
tail -f /var/log/exim4/mainlog
</pre>