I'm not going to go in full details yet on how to fully setup each point.

My setup:
* OS: Windows Server 2016 Data Center (Can be used with any OS that supports IIS);
* WWW Server: IIS 10 (I will assume you already have it installed;
* * IIS [Web Platform Installer](https://www.microsoft.com/web/downloads/platform.aspx) v5 so you can install next two easy;
* * IIS [Application Request Routing](https://www.iis.net/downloads/microsoft/application-request-routing) for reverse proxy;
* * IIS [URL ReWrite](https://www.iis.net/downloads/microsoft/url-rewrite) for reverse proxy;
* DNS Server: [BIND9](https://www.isc.org/downloads/bind/) to create internal domains;
* php: [v7.2.2](http://windows.php.net/download) for Windows;
* XMPP Server: [ejabberd](https://www.ejabberd.im) v18.01;
* DB: [MySQL](https://www.mysql.com/downloads/) Community Edition;

***

**# Step 1**

Make a folder called www on any drive outside Inetpub. This will make your life more easy for editing instead of having to be in admin mode all the time, security, and backing up.

![WWW-Location](https://s25.postimg.org/94ccfdien/www-location.png)

Change security permissions to allow the user IIS_IURS Read and Execute permissions, depending on what you are doing some subfolders or files might need write access to.

![WWW-Permissions](https://s25.postimg.org/byfhstsan/www-permissions.png)

***

**# Step 2**