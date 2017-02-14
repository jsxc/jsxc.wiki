:warning: **The Ilias version of JSXC is currently unmaintained** :warning: 

---
### Get the code
__a) Packed versions__

Download the latest version from [releases](https://github.com/jsxc/jsxc.ilias/releases) and extract it to <code>ILIAS_DIR/Customizing/global/plugins/Services/UIComponent/UserInterfaceHook/</code>.

__b) Nightly version__
```
cd ILIAS_DIR/Customizing/global/plugins/Services/UIComponent/UserInterfaceHook/
git clone https://github.com/sualko/jsxc.ilias ijsxc
cd ijsxc
git submodule update --init --recursive
```

### Configuration
Rename <code>config.inc.php.sample</code> to <code>config.inc.php</code> and adjust the values for xmpp server, bosh url and xmpp domain and the values for webrtc.
