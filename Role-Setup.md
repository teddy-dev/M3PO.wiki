# Role Setup

_This page does not show a prefix, you will need to prefix your own servers prefix to these commands._

In order to begin, create a channel and send a message like:

```markdown
We have an automated role assignment system. You can assign the following roles to yourself:

**Describe your roles here.**

If you add or remove a reaction it'll toggle your role. So, to get a role you don't have just tap the existing reaction.
```

You'll want to disable the permssion `Add Reactions` this won't prevent them from reacting to existing reactions, but will stop them from adding new ones to clutter up the reactions.

Next, set the channel up as the roles channel by using `roles channel [#mention channel]`. Now that you've done this, you can add your roles in the order you'd like them to appear using `roles add [Role Name]`. If you mess up, you can easily remove a role or if you no longer want the role assignable use `roles remove [Role Name]`