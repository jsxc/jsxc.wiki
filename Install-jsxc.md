You find a working example at [jsxc/example/](https://github.com/jsxc/jsxc/blob/master/example/).

## 0 Preparation and Requirements
Obviously you need a running [web server](http://www.webdevelopersnotes.com/hosting/list_of_web_servers.php3) (e.g. Apache) and a [XMPP server](http://xmpp.org/xmpp-software/servers/) with BOSH support (e.g. ejabberd). Next you have to configure your XMPP server, maybe activate your BOSH module and to make sure, that your BOSH Server is reachable by your website. If your XMPP server supports [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS) everything should be fine, otherwise you have to create a proxy (see [prepare apache](https://github.com/jsxc/jsxc/wiki/Prepare-apache)).

1. Install web server, xmpp server, (bosh server)
2. Download and extract [jsxc](https://github.com/jsxc/jsxc/releases) to a folder of your choice (e.g. jsxc.example)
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
<script src="jsxc.example/jsxc/lib/jquery.slimscroll.js"></script>
<script src="jsxc.example/jsxc/lib/jquery.fullscreen.js"></script>

<script src="jsxc.example/jsxc/lib/jsxc.dep.js"></script>
<script src="jsxc.example/jsxc/jsxc.js"></script>

<script src="jsxc.example/js/jsxc.example.js"></script>

<!-- Stylesheets -->
<link href="jsxc.example/jsxc/lib/jquery-ui.min.css" media="all" rel="stylesheet" type="text/css" />
<link href="jsxc.example/jsxc/lib/jquery.mCustomScrollbar.css" media="all" rel="stylesheet" type="text/css" />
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
      root: '/jsxc.example/',
      xmpp: {
         url: 'http://localhost:5280/http-bind/',
         domain: 'localhost',
         resource: 'example'
      }
   });
});
```

Adjust the values according to your application. For example, if your login form has no id, but his container does, set <code>loginForm.form</code> to <code>#container > form</code>. Check out our [options](https://github.com/jsxc/jsxc/wiki/Options) for more cool stuff.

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