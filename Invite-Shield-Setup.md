_This page does not show a prefix, you will need to prefix your own servers prefix to these commands._

The invite shield is designed to stop users from sending Discord invite links within your server. It's highly recommended you enable this. It'll check new messages, edited messages, new user's usernames, nickname changes. If the offending content is a message, it'll be deleted. If it's a new user, they'll be kicked. If it's a nickname change, it'll be reverted.

In order to enable the Invite Shield, you simply need to use `inviteshield enable` (and respectively `inviteshield disable` to disable it. 

If you would like to whitelist a channel for invites, say your testing or staff channel, you can use `inviteshield channel [#mention channel]`. It'll automatically toggle the scanning of messages against this channel.