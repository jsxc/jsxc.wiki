I'm not going to go in full details yet on how to fully setup each point.

I will assume for the most part you do have some knowledge and experience with IIS, php, MySQL, permissions, configuration files, and etc...

My setup:
* OS: Windows Server 2016 Data Center (Can be used with any OS that supports IIS);
* WWW Server: IIS 10 (Assumed installed);
* * IIS [Web Platform Installer](https://www.microsoft.com/web/downloads/platform.aspx) v5 so you can install next two easy;
* * IIS [Application Request Routing](https://www.iis.net/downloads/microsoft/application-request-routing) for reverse proxy;
* * IIS [URL ReWrite](https://www.iis.net/downloads/microsoft/url-rewrite) for reverse proxy;
* DNS Server: [BIND9](https://www.isc.org/downloads/bind/) to create internal domains (Assumed installed);;
* php: [v7.2.2](http://windows.php.net/download) for Windows (Assumed installed);;
* XMPP Server: [ejabberd](https://www.ejabberd.im) v18.01;
* DB: [MySQL](https://www.mysql.com/downloads/) Community Edition (Assumed installed);;

***

**# Step 1**

Make sure your OS, IIS, php, MySQL, Web Application Platform, Application Request Routing, and URL ReWrite module are installed, configured, and working. If you plan on actually testing this outside of localhost, don't forget to open your firewall ports on the server, port forwarding in the router, and to actually get a domain instead of making make internal ones local to the server using BIND9 DNS server or any other DNS server or even just using the host file.

Install ejabberd XMPP Server on the same machine, just follow the steps in the installer, once it ask you for host name you can put domain.com or wtv domain you plan on using for testing.

**# Step 2**

Make a folder called www on any drive outside Inetpub. This will make your life more easy for editing instead of having to be in admin mode all the time, security, and backing up.

![WWW-Location](https://s25.postimg.org/94ccfdien/www-location.png)

Change security permissions to allow the user IIS_IURS Read and Execute permissions, depending on what you are doing some subfolders or files might need write access to.

![WWW-Permissions](https://s25.postimg.org/byfhstsan/www-permissions.png)

***

**# Step 3**

Decide now if you want JSXC to be a domain or subdomain. Just to be clean I name my folders like domain.com for a folder/domain or sub.domain.com for a folder/subdomain. I'll be using domain.com for the example.

Create a folder call domain.com in your www folder.