# Video chat through STUN/TURN server

## Why STUN/TURN?
A STUN (Session Traversal Utilities for NAT) server will allow our two end-nodes to know what their public IP is, as we most often sit behind a router in a LAN with private IP addresses. It is only used for that "getting to know each other" phase used to gather all informations about how (if proven possible) establishing our peer-to-peer WebRTC communication.

A TURN (Traversal Using Relay NAT) server is a relay server used when peer-to-peer connection cannot be established. In that case your only option is to use an external server as a relay. Symmetrical NAT, encountered more often in corporate networks, is typically the kind of NAT for which a TURN server will be used as a workaround to establish communication.

## Install and configure coturn
Coming soon

## Configure sjsxc for STUN
Coming soon

## Configure sjsxc for TURN
Coming soon, see [this project](https://gitlab.nomagic.fr/popi/jsxc-rtcpeerconfig) for a full howto to get sjsxc working with uwsgi and a python script in order to authenticate against a TURN's server API to use the relay.

