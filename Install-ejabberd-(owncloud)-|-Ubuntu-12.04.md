:warning: **This manual is outdated!** :warning: 

Check [*ejabberd-cloud-auth*](https://github.com/jsxc/ejabberd-cloud-auth/wiki) or [Modern *ejabberd* configuration](https://netfuture.ch/2017/09/modern-ejabberd-configuration/) instead.

---

This manual guides throw the installation and configuration of ejabberd as xmpp server without an ldap server.

All settings are tested under Ubuntu 12.04 with Apache 2.2.*.

Install ejabberd via apt:
```
sudo apt-get update
sudo apt-get install ejabberd
```
We need access to the apache document root:
```
sudo adduser ejabberd www-data
sudo chmod -R g+w /var/www/OWNCLOUD_DIR
```
**Attention!** Owncloud resets permission of <code>OWNCLOUD_DIR/config/config.php</code> back to <code>640</code> after every update.

Now copy the <code>auth_ejabberd_oc.php</code> and <code>auth_oc_user.php</code> from [ojsxc](https://github.com/sualko/ojsxc) to <code>/etc/ejabberd/</code> and adjust owner and permission.
```
sudo mv auth_ejabberd_oc.php /etc/ejabberd/
sudo mv auth_oc_user.php /etc/ejabberd/

cd /etc/ejabberd/

sudo chown ejabberd:ejabberd auth_ejabberd_oc.php
sudo chown ejabberd:ejabberd auth_oc_user.php

sudo chmod u+x auth_ejabberd_oc.php
sudo chmod u+x auth_oc_user.php
```

If your Owncloud root is different to <code>/var/www/owncloud/</code> you have to adjust <code>$oc_root</code> in <code>auth_ejabberd_oc.php</code>.

You can check the above with the following:
```
su ejabberd -c /etc/ejabberd/auth_ejabberd_oc.php
```
If you see no errors, everything works fine. Abort with Ctrl+C.

Now change the authentication method from internal to our external script and activate bosh:
```
vim /etc/ejabberd/ejabberd.cfg (ejabberd < 13.10; Ubuntu 12.04)
vim /etc/ejabberd/ejabberd.yml (ejabberd >= 13.10; Ubuntu 16.04)
```
```
%%%   ==============
%%%   AUTHENTICATION

%%
%% auth_method: Method used to authenticate the users.
%% The default method is the internal.
%% If you want to use a different method,
%% comment this line and enable the correct ones.
%%
%% {auth_method, internal}.

%%
%% Authentication using external script
%% Make sure the script is executable by ejabberd.
%%
{auth_method, external}.
{extauth_program, "/etc/ejabberd/auth_ejabberd_oc.php"}.
```
Add <code>mod_http_bind</code> to the modules section:
```
%%%   =======
%%%   MODULES

%%
%% Modules enabled in all ejabberd virtual hosts.
%%
{modules,
 [
  {mod_http_bind, []},
```
Make sure you added your domain to the hosts section (some users reported that they needed to add localhost ip to there config to get bosh working):
```
{hosts, ["localhost", "127.0.0.1", "YOUR_DOMAIN"]}.
```
Restart ejabberd:
```
sudo service ejabberd restart
```
Finished!

__Note:__
- php errors and authentication failures will be logged to <code>/var/log/ejabberd/oc.log</code>
- If you enable debugging, the messages will go to <code>/var/log/messages</code>