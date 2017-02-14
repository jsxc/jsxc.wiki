:warning: **This manual is outdated!** :warning: 

We are working on a more stable solution. To keep track of the development subscribe to [jsxc/ejabberd-cloud-auth](https://github.com/jsxc/ejabberd-cloud-auth).

---
This manual guides throw the installation and configuration of ejabberd as xmpp server without an ldap server.

All settings are tested under ArchLinux with Nginx 1.9.7.

Install ejabberd via pacman:
```
sudo -i
pacman -Syu
pacman -S ejabberd wget
```
We need access to the nginx document root:
```
sudo usermod -a -G http ejabberd
sudo chmod -R g+w /usr/share/webapps/owncloud
```
**Attention!** Owncloud resets permission of OWNCLOUD_DIR/config/config.php back to 640 after every update.

Now copy the <code>auth_ejabberd_oc.php</code> and <code>auth_oc_user.php</code> from [ojsxc](https://github.com/owncloud/jsxc.chat) to <code>/etc/ejabberd/</code> and adjust owner and permission.
```
cd /etc/ejabberd/
wget https://raw.githubusercontent.com/owncloud/jsxc.chat/master/auth_ejabberd_oc.php
wget https://raw.githubusercontent.com/owncloud/jsxc.chat/master/auth_oc_user.php

chown ejabberd:ejabberd auth_ejabberd_oc.php
chown ejabberd:ejabberd auth_oc_user.php

sudo chmod u+x auth_ejabberd_oc.php
sudo chmod u+x auth_oc_user.php
```

According to your Owncloud root location, you have to adjust <code>$oc_root</code> in <code>auth_ejabberd_oc.php</code>.


You can check the above with the following:
```
sudo -u ejabberd /etc/ejabberd/auth_ejabberd_oc.php
```
If you see no errors, everything works fine. Abort with Ctrl+C.

But if `open_basedir` is enabled in `/etc/php/php.ini`, please add `/var/log/ejabberd` to it.

Now change the authentication method from internal to our external script and activate bosh:
```
vim /etc/ejabberd/ejabberd.yml
```
```
###.  ==============
###'  AUTHENTICATION

##
## auth_method: Method used to authenticate the users.
## The default method is the internal.
## If you want to use a different method,
## comment this line and enable the correct ones.
##
## auth_method: internal

##
## Store the plain passwords or hashed for SCRAM:
## auth_password_format: plain
## auth_password_format: scram
##
## Define the FQDN if ejabberd doesn't detect it:
## fqdn: "server3.example.com"

##
## Authentication using external script
## Make sure the script is executable by ejabberd.
##
auth_method: external
extauth_program: "/etc/ejabberd/auth_ejabberd_oc.php"
```
If not already added, please add <code>mod_http_bind</code> to the modules section:
```
###.  =======
###'  MODULES

##
## Modules enabled in all ejabberd virtual hosts.
##
modules:
  mod_http_bind: {}
```
Make sure you added your domain to the hosts section (some users reported that they needed to add localhost ip to there config to get bosh working):
```
###.  ================
###'  SERVED HOSTNAMES

##
## hosts: Domains served by ejabberd.
## You can define one or several, for example:
## hosts:
##   - "example.net"
##   - "example.com"
##   - "example.org"
##
hosts:
  - "localhost"
  - "127.0.0.1"
  - "example.com"

```
Start ejabberd:
```
systemctl enable ejabberd
systemctl start ejabberd
```
Finished!

__Note:__
- php errors and authentication failures will be logged to <code>/var/log/ejabberd/oc.log</code>