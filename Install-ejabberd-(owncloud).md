This manual guides throw the installation and configuration of ejabberd as xmpp server without an ldap server.

All settings are tested under Ubuntu 12.04 with Apache 2.2.*.

Install ejabberd via apt:
```
sudo apt-get install ejabberd
```
We need access to the apache document root:
```
sudo adduser ejabberd www-data
sudo chmod -R g+w /var/www/OWNCLOUD_DIR
```
Now copy the <code>ejabberd_check_oc.php</code> to <code>/etc/ejabberd/</code> and adjust owner and permission.
```
sudo mv ejabberd_check_oc.php /etc/ejabberd/
sudo chown ejabberd:ejabberd /etc/ejabberd/ejabberd_check_oc.php
sudo chmod +x ejabberd_check_oc.php
```
Now change the authentication method from internal to our external script and activate bosh:
```
vim /etc/ejabberd/ejabberd.cfg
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
{extauth_program, "/etc/ejabberd/ejabberd_check_oc.php"}.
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
Restart ejabberd:
```
sudo service ejabberd restart
```
Finished!