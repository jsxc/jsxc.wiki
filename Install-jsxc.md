You find a working example at [jsxc/example/](https://github.com/sualko/jsxc/blob/master/example/).

## 0 Preparation and Requirements
Obviously you need a running [web server](http://www.webdevelopersnotes.com/hosting/list_of_web_servers.php3) (e.g. Apache) and a [XMPP server](http://xmpp.org/xmpp-software/servers/) with BOSH support (e.g. ejabberd). Next you have to configure your XMPP server, maybe activate your BOSH module and to make sure, that your BOSH Server is reachable by your website. If your XMPP server supports [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS) everything should be fine, otherwise you have to create a proxy (see [prepare apache](https://github.com/sualko/jsxc/wiki/Prepare-apache)).

1. Install web server, xmpp server, (bosh server)
2. Download and extract jsxc ([a) stable](https://github.com/sualko/jsxc/releases) / [b) development](https://github.com/sualko/jsxc/)) to a folder of your choice (e.g. jsxc.example)
3. Create three folders in your directory <code>css</code>, <code>ajax</code> and <code>js</code>
4. Create a file in each folder: <code>jsxc.example.css</code> in <code>css</code>, <code>jsxc.example.js</code> in <code>js</code> and <code>getturncredentials.json</code> in <code>ajax</code>
5. Adjust permissions

Your folder structure should now look like:

jsxc.example/
- jsxc/
- css/
 - jsxc.example.css
- ajax/
 - getturncredentials.json
- js/
 - jsxc.example.js

## 1 Include
Now include all these files in your template:

```
<!-- Javascript -->

<script src="jsxc.example/jsxc/lib/jquery.min.js"></script>
<script src="jsxc.example/jsxc/lib/jquery.ui.min.js"></script>
<script src="jsxc.example/jsxc/lib/jquery.colorbox-min.js"></script>
<script src="jsxc.example/jsxc/lib/jquery.slimscroll.js"></script>
<script src="jsxc.example/jsxc/lib/jquery.fullscreen.js"></script>

<!-- b) Nightly/development files:  
<script src="jsxc.example/jsxc/lib/strophe.js"></script>
<script src="jsxc.example/jsxc/lib/strophe.muc.js"></script>
<script src="jsxc.example/jsxc/lib/strophe.disco.js"></script>
<script src="jsxc.example/jsxc/lib/strophe.caps.js"></script>
<script src="jsxc.example/jsxc/lib/strophe.vcard.js"></script>
<script src="jsxc.example/jsxc/lib/strophe.jingle/strophe.jingle.js"></script>
<script src="jsxc.example/jsxc/lib/strophe.jingle/strophe.jingle.session.js"></script>
<script src="jsxc.example/jsxc/lib/strophe.jingle/strophe.jingle.sdp.js"></script>
<script src="jsxc.example/jsxc/lib/strophe.jingle/strophe.jingle.adapter.js"></script>
<script src="jsxc.example/jsxc/lib/otr/build/dep/salsa20.js"></script>
<script src="jsxc.example/jsxc/lib/otr/build/dep/bigint.js"></script>
<script src="jsxc.example/jsxc/lib/otr/build/dep/crypto.js"></script>
<script src="jsxc.example/jsxc/lib/otr/build/dep/eventemitter.js"></script>
<script src="jsxc.example/jsxc/lib/otr/build/otr.js"></script>
<script src="jsxc.example/jsxc/jsxc.lib.js"></script>
<script src="jsxc.example/jsxc/jsxc.lib.webrtc.js"></script> 
-->
	  
<!-- a) Build files: -->
<script src="jsxc.example/jsxc/lib/jsxc.dep.js"></script>
<script src="jsxc.example/jsxc/jsxc.js"></script>

<script src="jsxc.example/js/jsxc.example.js"></script>

<!-- Stylesheets -->
<link href="jsxc.example/jsxc/lib/jquery-ui.min.css" media="all" rel="stylesheet" type="text/css" />
<link href="jsxc.example/jsxc/lib/jquery.mCustomScrollbar.css" media="all" rel="stylesheet" type="text/css" />
<link href="jsxc.example/jsxc/lib/jquery.colorbox.css" media="all" rel="stylesheet" type="text/css" />
<link href="jsxc.example/jsxc/jsxc.css" media="all" rel="stylesheet" type="text/css" />
<link href="jsxc.example/jsxc/jsxc.webrtc.css" media="all" rel="stylesheet" type="text/css" />

<link href="jsxc.example/css/jsxc.example.css" media="all" rel="stylesheet" type="text/css" />
```

## 2 Configure
Add the following lines to our <code>jsxc.example.js</code>.

```
$(function() {
   jsxc.init({
      loginForm: {
         form: '#form',
         jid: '#username',
         pass: '#password'
      },
      logoutElement: $('#logout'),
      rosterAppend: 'body',
      root: '/jsxc.example/',
      turnCredentialsPath: 'ajax/getturncredentials.json',
      loadSettings: function(username, password) {
         return {
            xmpp: {
               url: 'http://localhost:5280/http-bind/',
               domain: 'localhost',
               resource: 'example',
               onlogin: true
            }
         };
      }
   });
});
```

Adjust the values according to your application. For example, if your login form has no id, but his container does, set <code>loginForm.form</code> to <code>#container > form</code>.

## 3 Attach handler

```
$(document).on('ready.roster.jsxc', function(){
   $('#content').css('right', $('#jsxc_roster').outerWidth() + parseFloat($('#jsxc_roster').css('right')));
});
$(document).on('toggle.roster.jsxc', function(event, state, duration){
   $('#content').animate({
      right: ((state === 'shown') ? $('#jsxc_roster').outerWidth() : 0) + 'px'
   }, duration);
});
```

You find more events at [wiki/events](events).

## 4 Customize style

If you don't like the default blue online border, append the following to your <code>css/jsxc.example.css</code>:

```
.jsxc_online {
   border-color: green;
}
```

## 5 Enjoy

Now you should be ready to go.