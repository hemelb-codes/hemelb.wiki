h2. Error 503 

If you encounter 503 errors when accessing Jenkins, try restarting the application server in pauli. Note that although the command returns control quite quickly, the server is booting up in the background and may take 5-10 minutes for Jenkins to accept connections. Your user needs to be in the sudo list.
<pre><code>
sudo /etc/init.d/tomcat6 restart
</code></pre>

You may need to also restart apache
<pre><code>
sudo /etc/init.d/apache2 restart
</code></pre>

h2. Broken build e-mails 

Jenkins is currently configured to use UCL's SMTP server to send build errors as me (Miguel), go to Jenkins->Manage Jenkins->Configure System to configure a different user, change password, etc.


h2. Remote builds 

* The file `/usr/share/tomcat6/machines_user.yml` contains the fabric configuration (usernames, budgets, etc) used for remote builds.
* The ssh key used by fabric is stored in `/usr/share/tomcat6/.ssh`. I have created and installed a generic hemelb ssh key pair (no passphrase, attached) to be used for summiting jobs through fabric.
* We have created a `hemelb` user account in hector, password `approachingadequacy`

h2. Multiple executors (experimetnal) 

* Alternative to having to use Fabric to launch jobs remotely.
* "Can't connect to window server" Java error, fix in https://issues.jenkins-ci.org/browse/JENKINS-15627
