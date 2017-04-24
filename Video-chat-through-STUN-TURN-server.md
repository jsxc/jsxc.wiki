## Setup private STUN/TURN Server
Please follow [our WebRTC how to](https://github.com/jsxc/jsxc/wiki/WebRTC-how-to) to install your own private STUN/TURN server.

## Configure sjsxc for STUN / TURN
**This part of the wiki is focused on JSXC plugin for SOGo (sjsxc) because default script to generate ephemeral credentials in jsxc is in PHP, which is perfect for Owncloud/ Nextcloud, but not so much for SOGo.**

Please follow [this project](https://gitlab.nomagic.fr/popi/jsxc-rtcpeerconfig) (github mirror [here](https://github.com/popindavibe/jsxc-rtcpeerconfig)) for a full howto to get **sjsxc** working with **uwsgi** and a python script in order to obtain the proper JSON output for an RTCPeerConfig that can use STUN or authenticate against a TURN's server API to use the relay.



