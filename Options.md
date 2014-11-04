```
/** name of container application (e.g. owncloud or SOGo) */
app_name: 'web applications',

/** Timeout for the keepalive signal */
timeout: 3000,

/** Timeout for the keepalive signal if the master is busy */
busyTimeout: 15000,

/** OTR options (see [2]) */
otr: {
   ERROR_START_AKE: true
},

/** xmpp options (see [1]) */
xmpp: {
   url: null,
   jid: null,
   password: null,
   overwrite: false,
   onlogin: true
},

/** default xmpp priorities */
priority: {
   online: 0,
   chat: 0,
   away: 0,
   xa: 0,
   dnd: 0
},

/** If all 3 properties are set, the login form is used */
loginForm: {
   /** jquery object from form */
   form: null,

   /** jquery object from input element which contains the jid */
   jid: null,

   /** jquery object from input element which contains the password */
   pass: null,

   /** manipulate JID from input element */
   preJid: function(jid) {
       return jid;
   }
},

/** jquery object from logout element */
logoutElement: null,

/** How many messages should be logged? */
numberOfMsg: 10,

/** Default language */
defaultLang: 'en',

/** auto language detection */
autoLang: true,

/** Place for roster */
rosterAppend: 'body',

/** Should we use the HTML5 notification API? */
notification: true,

/** duration for notification */
popupDuration: 6000,

/** Absolute path root of JSXC installation */
root: '',

/** Timeout for restore in ms */
loginTimeout: 1000 * 60 * 10,

/**
 * This function decides wether the roster will be displayed or not if no
 * connection is found.
 */
displayRosterMinimized: function() {
   return false;
},

/** Set to true if you want to hide offline buddies. */
hideOffline: false,

/** Mute notification sound? */
muteNotification: false,

/**
 * If no avatar is found, this function is called.
 * 
 * @param jid Jid of that user.
 * @this {jQuery} Elements to update with probable .jsxc_avatar elements
 */
defaultAvatar: function() {

},

/**
 * Returns permanent saved settings.
 * 
 * @memberOf jsxc.options
 * @param username String username
 * @param password String password
 * @returns {object literal} at least xmpp.url
 */
loadSettings: function() {

},

/**
 * Call this function to save user settings permanent.
 * 
 * @memberOf jsxc.options
 * @param data Holds all data as {key: value}
 */
saveSettinsPermanent: function() {

}
```