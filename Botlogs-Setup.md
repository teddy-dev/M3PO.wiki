# Botlogs Setup

_This page does not show a prefix, you will need to prefix your own servers prefix to these commands._

You can have the bot log when certain events occur within your server for effective moderation and response. The following events are logged:
```md
User join/leave
Message edited (includes old and new text)
Message deleted (includes deleted text)
User changed username
User changed nickname
User changed avatar
```

To use botlogs, you'll want to create a channel that only your admins can see. Then, use the command `botlogs channel [#mention channel]`. Now that you have your channel set all you need to do is use `botlogs enable` to start seeing logs. You can disable this again at anypoint by using `botlogs disable`.