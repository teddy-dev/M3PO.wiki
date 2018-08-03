# Welcome Setup

_This page does not show a prefix, you will need to prefix your own servers prefix to these commands._

Getting your welcome channel setup is easy, in most cases the bot can automatically figure out what channel you have intended for welcome messages. **Note**: If you are using Discord's welcome messages, keep them enabled before using the `auto` mode and it'll detect this for you.

**Automatic Mode**  
In order to use automatic mode, simply use the `welcome auto` command. If you're using Discord's welcome messages you'll need to go disable these manually. If you simply had a channel designated for welcomes, you should be allset. The bot will let you know. Do note, by default both join and leave messages are enabled. See Disabling Either below on how to disable them.

**Manual Mode**  
This will require just a few extra steps, first use `welcome channel [#mention channel]` to set a channel as the designated welcome channel. Once you've done this you'll want to use `welcome join enable` to enable join messages and `welcome leave enable` if you also want leave messages.

**Disabling Either**  
You can disable join and leave messages by using `welcome join disable` and `welcome leave disable` respectively.

**Custom Messages**  
At the current time, this is not a feature of the bot. The join messages have a large selection of Star Wars related Discord-like welcome messages. The leave message is also static. This is a feature intended for the future.