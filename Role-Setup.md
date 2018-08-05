_This page does not show a prefix, you will need to prefix your own servers prefix to these commands._

### Embed-based Reaction System

In order to begin, create a channel and send a message like:

```markdown
We have an automated role assignment system. You can assign the following roles to yourself:

**Describe your roles here.**

If you add or remove a reaction it'll toggle your role. So, to get a role you don't have just tap the existing reaction.
```

You'll want to disable the permssion `Add Reactions` this won't prevent them from reacting to existing reactions, but will stop them from adding new ones to clutter up the reactions.

Next, set the channel up as the roles channel by using `roles channel [#mention channel]`. Now that you've done this, you can add your roles in the order you'd like them to appear using `roles add [Role Name]`. If you mess up, you can easily remove a role or if you no longer want the role assignable use `roles remove [Role Name]`

### Legacy Role System

Don't want to use the new and flashy reaction based automatic role assignment system? You can use the legacy, command based system easily. 

To begin, as you would before create a channel where the roles command should be used. Once you have this, use the `roles channel [#mention channel]` command as you would normally. Before adding roles, enable the Legacy system be using `roles legacy`. Once you've done this, you should get a confirmation that the legacy system is enabled. You can now add and remove as needed.

**Want to upgrade from legacy?**  
Ready to go modern? Empty the channel you have setup for roles, and send a message from the original directions. Disable the legacy system by retyping the command `roles legacy`. After this, use the command `roles rebuild` and the bot will "rebuild" the roles channel with the embeds.


### Roles FAQ

**I deleted a role reaction, how can I get it re-added??**  
You can use the command `roles rebuild` and all missing messages will be recreated.

**How can I use Custom Emotes for the reactions?**  
It's best if you do this right after setting up the role as you'll have to manually clear the reactions.
1) Open the message window by clicking the three dots on the embed.
2) Clear all reactions, by manually dismissing them.
3) Add the reaction you want.  
_Note: there are plans to use a command for this process_

**Can I change the color and/or message used in the embed?**  
At the current time you cannot, the text in the description is predefined and the color assumes the color of the role. I may introduce the ability to change this later.

**The bot isn't giving some roles!**  
The most common cause of this would be Discord's role hierarchy. The bot cannot give a role that is higher on the role list than it's own. To fix this, adjust the bot's role to be higher than any role you intend to be handed out by the bot.