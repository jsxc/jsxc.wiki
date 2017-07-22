:warning: JSXC assumes that you are using the same credentials for your *cloud and XMPP server.

### 1) Prepare system
* [Apache](https://github.com/jsxc/jsxc/wiki/Prepare-apache)
* [Install ejabberd on Ubuntu 12.04](https://github.com/jsxc/jsxc/wiki/Install-ejabberd-(owncloud)-%7C-Ubuntu-12.04)
* [Install ejabberd on ArchLinux](https://github.com/jsxc/jsxc/wiki/Install-ejabberd-(owncloud)-%7C-ArchLinux)

### 2) Get it
[http://apps.owncloud.com/](http://apps.owncloud.com/content/show.php/JavaScript+XMPP+Chat?content=162257)<br />
Download and extract <code>ojsxc/</code> to your apps directory (e.g. /var/www/owncloud/apps/).

### 3) Enable it
Go to your owncloud apps page (e.g. http://localhost/owncloud/index.php/settings/apps?installed), select <code>JavaScript XMPP Chat</code> and click on <code>enable</code>.

### 4) Configure it
Go to the owncloud admin page:

<dl>
	<dt>BOSH URL</dt>
	<dd>The URL to your bosh server (e.g. <code>/http-bind/</code>). Please be aware of the same-origin-policy. If your XMPP server doesn't reside on the same host as your OwnCloud, use the Apache ProxyRequest as described in our <a href="https://github.com/jsxc/jsxc/wiki/Prepare-apache">prepare Apache guide</a>.
	</dd>

	<dt>XMPP domain</dt>
	<dd>The domain of your Jabber ID.</dd>

	<dt>XMPP resource</dt>
	<dd>The resource of your JID. If you leaf this field blank a random resource is generated.</dd>

	<dt>TURN url</dt>
	<dd>The url to your TURN server. You get a free account on http://numb.viagenie.ca</dd>

	<dt>TURN username</dt>
	<dd>If no username is set, the TURN REST API is used.</dd>

	<dt>TURN credential</dt>
	<dd>If no credential is set, the TURN REST API is used.</dd>

	<dt>TURN secret</dt>
	<dd>Secret for TURN REST API.</dd>

	<dt>TURN ttl</dt>
	<dd>Lifetime of credentials.</dd>
</dl>

#### Internal JSXC XMPP server

OJSXC implements a minimal XMPP server, just enough such that JSXC works. It is meant as a starting point, as long as you only run JSXC on ownCloud. As soon as you require more features (external clients, server-to-server communications, …) you should install a full-fledged XMPP server (they are pretty easy to install).