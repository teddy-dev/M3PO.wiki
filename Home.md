M3PO is the public version of RE-88, the bot used in [r/SWTOR's Discord server](https://discord.gg/swtor). This bot contains some features RE-88 doesn't as well as some toned down versions of RE-88's features to fit a multi-server setup. It's developed with the intention of providing access to some of the powerful features RE-88 offers to the teams that use it as well as the communities it's featured in.

You can invite the bot using the following [link](https://discordapp.com/oauth2/authorize?client_id=477853601088274442&scope=bot&permissions=8).

To get started, you should begin by reading [Server Configuration](https://github.com/TheMrT3ddy/M3PO/wiki/Server-Configuration). Not setting up a server but want to know what M-3PO can do? Checkout the [commands page](https://github.com/TheMrT3ddy/M3PO/wiki/Commands).

### Upcoming Changes

- Migrating global leveling system to per-server leveling system. 
- Adding per-level role assignment system per-server.
- Adding new role-reaction system allowing multiple reactions per embed.

### FAQs

These cover some general concepts used in this guide.

**How do I mention channels?**  
You can mention a channel just as you would in another user in Discord, to do this rather than starting with `@` to mention person, start with `#` and begin typing out the channel name. As you type, an auto-complete should be available.

**How do I mention users not in the channel?**  
You do not actually need a user to be in a channel to mention them. You can force Discord to mention the user anyways by typing `@Name#Tag`. For example, I am `Teddy#0001` and can be force mentioned by using `@Teddy#0001`. Don't worry, if they can't access the channel, they won't be notified or aware in anyway they've been mentioned. 

Another way to do this, is get the ID of a user by following [this guide](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-). Once you have the id, in chat send `<@ID>`. For example, my ID is `98789613388177408` so I could be mentioned using `<@98789613388177408>`.

**What is the best way to setup permissions for Staff after adding this bot?**  
Remove the permission `Kick Members` and `Ban Members` from your admins. _Why?_ Discord's Kick Members persmission enables access to Prune which can mass remove members very easily, with no way to prevent abuse. The permission for kick and ban is reworked as `Manage Roles` and the bot itself will actually handle the kicking and banning. Don't worry, in the audit log reason the admin who issued a ban along with the reason will appear.

### Support

If you ever need assistance you can reach out to me on the [Support Discord](https://swtorbot.xyz/ai/to/support).