# How do Ardent's core systems work?
Like many bots, we use a CommandFactory for registering commands and parsing received messages. 

To support multiple languages easily, we use `Command` and `Subcommand` classes, along with `CommandModel`, `SubcommandModel`, and `TranslationModel` when refreshing translations to deserialize the rethinkdb JSON. In the `Language` class, translations are updated every 15 minutes using a `ScheduledExecutorService`.

To register subcommands and commands, we need to extend the `Command` class. Let's use the ping command as an example. Here is the full class, and explanations will be commented in.
```java
public class Ping extends Command {
    public Ping(CommandSettings commandSettings) {
        super(commandSettings); // Used for easy registration of commands - look at the Shard class for details
    }

    // This will always be called, because there are no subcommands registered
    @Override
    public void noArgs(Guild guild, MessageChannel channel, User user, Message message, String[] args, Language language) throws Exception {
        long currentTime = System.currentTimeMillis();
        try {
            channel.sendMessage("*" + getTranslation("ping", language, "calculating").getTranslation() + "*" /* Get the translation from the cache of translations */).queue(message1 -> {
                long responseTime = System.currentTimeMillis() - currentTime;
                try {
                    message1.editMessage(getTranslation("ping", language, "ping").getTranslation().replace("{0}", Long.toString(responseTime))).queue(); 
                    // Unknown values are incremented starting at {0}, then {1}, etc.

                }
                catch (Exception e) {
                    new BotException(e); // Log any exception to our console
                }
            });
        }
        catch (PermissionException e) {
            sendFailed(user, false); /* Tell the user that it couldn't send the message because of a lack of permission, and that it was a regular message, not an embed */
        }
    }

    @Override
    public void setupSubcommands() {
    /* No subcommands are registered, but they are registered by using subcommands.register(new Subcommand(this (the command instance), "name") {...}
    }
}
```