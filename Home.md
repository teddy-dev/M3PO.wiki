Welcome to the Lana-bot wiki!

Lana-bot is the working title for the bot. A release name will be available at a later time. The bot is currently undergoing a closed beta phase with a public beta phase expected to occur at a later soonish date, probably.

### FAQs

These questions are not specific to any feature of the bot.

**How do I mention channels?**  
You can mention a channel just as you would in another user in Discord, to do this rather than starting with `@` to mention person, start with `#` and begin typing out the channel name. As you type, an auto-complete should be available.

**How do I mention users not in the channel?**  
You do not actually need a user to be in a channel to mention them. You can force Discord to mention the user anyways by typing `@Name#Tag`. For example, I am `Teddy#0001` and can be force mentioned by using `@Teddy#0001`. Don't worry, if they can't access the channel, they won't be notified or aware in anyway they've been mentioned. 

Another way to do this, is get the ID of a user by following [this guide](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-). Once you have the id, in chat send `<@ID>`. For example, my ID is `98789613388177408` so I could be mentioned using `<@98789613388177408>`.

**What is the best way to setup permissions for Staff after adding this bot?**  
Remove the permission `Kick Members` and `Ban Members` from your admins. _Why?_ Discord's Kick Members persmission enables access to Prune which can mass remove members very easily, with no way to prevent abuse. The permission for kick and ban is reworked as `Manage Roles` and the bot itself will actually handle the kicking and banning. Don't worry, in the audit log reason the admin who issued a ban along with the reason will appear.