Chatting between users can be limited when using the internal backend of the Nextcloud JSXC.
When enabled the following restrcitions will be applied:
 - `Exclude groups from sharing` to prevent members of specific groups from chatting. 
 - `Restrict users to only share with users in their groups` to confine sharing within group memberships.
These settings can be found under `Sharing` section in the admin settings of Nextcloud.

## Current state

```
 $ php occ ojsxc:server_sharing
This feature is currently disabled
```

## Enable
Run 
```
 $ php occ ojsxc:server_sharing --enable 
Successfully enabled.
```

## Disable
```
 $ php occ ojsxc:server_sharing --disable
Successfully disabled.
```