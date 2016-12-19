# WebRTC How To

## Public STUN/TURN Servers

* **stun.stunprotocol.org** (STUN only) is used by default in JSXC. Is known to be [prone to DDoS attacks](https://groups.google.com/forum/#!topic/stunprotocol/7b7i6jlAVTs).<br>
_Warning!_ For Russia and parts of Ukraine, this server resolves to 127.0.0.1 (probably as a result of anti-DDoS actions taken by server maintainers). If you experience problems with WebRTC connectivity in JSXC, first of all check the STUN server availability.<br>
URL: `stun:stun.stunprotocol.org`
* **Google STUN server** (STUN only)<br>
URL: `stun:stun.l.google.com:19302`
* **numb.viagenie.ca** (STUN/TURN) is a public STUN/TURN server. Requires registration.<br>
_Warning!_ This server is known not to work with Firefox (fails to collect srflx and relay entries).<br>
URL: `turn:numb.viagenie.ca`

## Resources
* [Trickle ICE](https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/) can be used to check general STUN/TURN server availability and functioning.
* [NAT-Analyzer](http://nattest.net.in.tum.de/) is a tool to check your NAT type (full cone, symmetric etc.) Requires Java.