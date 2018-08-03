Welcome to the Lana-bot wiki!

Lana-bot is the working title for the bot. A release name will be available at a later time.

### FAQs

**How do I securely setup kick and ban?**  
Remove the permission `Kick Members` and `Ban Members` from your admins. The bot will ensure they have permission first, then execute the action itself. _Why?_ Discord's Kick Members persmission enables access to Prune which can mass remove members very easily, with no way to prevent abuse. The permission for kick and ban is reworked as `Manage Roles`.

**I deleted a role reaction, how can I get it re-added??**  
You can use the command `roles rebuild` and all missing messages will be recreated.