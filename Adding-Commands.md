To begin adding commands you'll need to ensure you have a commands folder designated.

By default this is either the `commandsDir`, or a "commands" folder within the `botDir`, specified when constructing a new [BotClient](https://github.com/definitive-networks/discord-bot/wiki/BotClient).

Feel free to create subfolders within your commands' folder if you wish to better organize your commands.

The name of a subfolder isn't relevant, however the exported `group` property for a command can be used if needed.

---

**Create a new .js file within your commands folder.**
   - The name of the file isn't relevant, however the exported `name` property will be.

**Define your command within the new file.**
   - This is done by exporting a module containing the parameters to pass to the `Command` class.
```js
module.exports = {
  name: 'ping',
  description: 'Ping the bot!', // Optional (Default: `${this.Name} Command`)
  guildOnly: true, // Optional (Default: false)
  permissions: { // Optional
    member: ['BOT_OWNER'],
  },
  aliases: ['ms'],
  execute(message, args, client, guildDb) {
    message.reply('Pong!');
  },
  SlashCommand: {
    execute(interaction, args, client, guildDb) {
      interaction.reply('Pong!');
    }
  }
}
```
- If `guildOnly` is set to false and the `SlashCommand` property has been specified, the slash command will be registered globally.
  - Global commands can take an hour to update, so for development purposes, it can be useful to set `guildOnly` to true.