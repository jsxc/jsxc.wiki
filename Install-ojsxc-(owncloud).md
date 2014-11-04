### 1) Prepare system
* [Apache](https://github.com/sualko/jsxc/wiki/Prepare-apache)
* [Install ejabberd](https://github.com/sualko/jsxc/wiki/Install-ejabberd-(owncloud))

### 2) Get it
**Stable:** [http://apps.owncloud.com/](http://apps.owncloud.com/content/show.php/JavaScript+XMPP+Chat?content=162257)<br />
Download and extract <code>ojsxc/</code> to your apps directory (e.g. /var/www/owncloud/apps/).

**Nightly:** [https://github.com/sualko/ojsxc/](https://github.com/sualko/ojsxc/archive/master.zip)<br />
Download and extract to <code>ojsxc/</code> and move it to your apps directory (e.g. /var/www/owncloud/apps/). **You have to enable owncloud debugging!**

### 3) Enable it
Go to your owncloud apps page (e.g. http://localhost/owncloud/index.php/settings/apps?installed), select <code>JavaScript XMPP Chat</code> and click on <code>enable</code>.

### 4) Configure it
Go to the owncloud admin page:

<dl>
	<dt>BOSH url</dt>
	<dd>The url to your bosh server (e.g. <code>/http-bind/</code>). Please beware of the same-origin-policy. If your XMPP server doesn't reside on the same host as your OwnCloud, use the Apache ProxyRequest (preferred method) or modify the CSP by defining 'custom_csp_policy' in OwnCloud's config.php (BOSH test will fail, see #93).
	<b>Example:</b>
<pre><code>/* Custom CSP policy, changing this will overwrite the standard policy */	
"custom_csp_policy" => "default-src 'self' https://your.xmpp.server.com:PORT; script-src 'self' 'unsafe-eval'; 
	style-src 'self' 'unsafe-inline'; frame-src *; img-src *; font-src 'self' data:; media-src *",</code></pre>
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