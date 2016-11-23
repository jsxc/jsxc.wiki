### Get the code
__a) Packed version__

Download the latest version from [releases](https://github.com/jsxc/jsxc.sogo/releases) and extract it to <code>/usr/lib/GNUstep/SOGo/WebServerResources/</code>.

__b) Nightly version__
```
cd /opt
git clone https://github.com/sualko/jsxc.sogo sjsxc
cd sjsxc
git submodule update --init --recursive
ln -s /opt/sjsxc /usr/lib/GNUstep/SOGo/WebServerResources/
```

### Configuration
Rename <code>sjsxc/js/sjsxc.config.sample.js</code> to <code>sjsxc/js/sjsxc.config.js</code> and adjust the values for xmpp server, bosh url and xmpp domain and the values for webrtc in <code>sjsxc/ajax/getturncredentials.php</code>.

### Include the files
Add <code>SOGoUIAdditionalJSFiles</code> to your sogo config (<code>/etc/sogo/sogo.conf</code>).

__a) Packed version:__
```
{
    [...]

    SOGoUIAdditionalJSFiles = (
        "sjsxc/js/jsxc/lib/jquery.min.js", // only SOGo v3
        "sjsxc/js/lib/jquery.ui.min.js",
        "sjsxc/js/jsxc/lib/jquery.slimscroll.js",
        "sjsxc/js/jsxc/lib/jquery.fullscreen.js",
        "sjsxc/js/jsxc/lib/jsxc.dep.min.js",
        "sjsxc/js/jsxc/jsxc.min.js",
        "sjsxc/js/sjsxc.config.js",
        "sjsxc/js/sjsxc.js"
    );
    
    [...]
}
```

__b) Nightly version:__
```
{
    [...]

    SOGoUIAdditionalJSFiles = (
        "sjsxc/js/jsxc/lib/jquery.min.js", // only SOGo v3
        "sjsxc/js/lib/jquery.ui.min.js",
        "sjsxc/js/jsxc/dev/lib/jquery.slimscroll.js",
        "sjsxc/js/jsxc/dev/lib/jquery.fullscreen.js",
        "sjsxc/js/jsxc/dev/lib/jsxc.dep.js",
        "sjsxc/js/jsxc/dev/jsxc.js",
        "sjsxc/js/sjsxc.config.js",
        "sjsxc/js/sjsxc.js"
    );
    
    [...]
}
```

### Restart sogo service
```
sudo service sogo restart
```