## Download the plugin

Select the most recent version of the plugin .jar from the [release page](https://github.com/trinitrotoluene/mcmirror/releases).

## Configure MC Mirror

Configuration is done via the configuration file found in `plugins/McMirror/config.yml`.

Should you accidentally delete the default configuration file, a copy can be found [here](https://github.com/trinitrotoluene/mcmirror/blob/master/src/main/resources/config.yml).

All options are documented below:

| Key                                  | Description                                                  |
| ------------------------------------ | ------------------------------------------------------------ |
| guild_id                             | the ID of the guild to use when resolving #channel, @user and @role mentions in Discord messages. |
| bot.token                            | the bot token to use when connecting to Discord.             |
| bot.status                           | the format string to be used when setting bot status. Available variables: %motd%, %online%, %maxonline%, %version% |
| bot.modules.remote-execution         | enable or disable the remote-execution module.               |
| format.minecraft.user                | the format string to use for Discord messages mirrored to Minecraft. Available variables: %user%, %message% |
| format.discord.user                  | the format string to use for Minecraft messages mirrored to Discord. Available variables: %message% |
| format.discord.system                | the format string to use for Minecraft system messages mirrored to Discord. Available variables: %message% |
| webhook.urls                         | list of webhook URLs to rotate through when sending messages to Discord. |
| webhook.appearance.system.name       | the author name of system messages                           |
| webhook.apperance.system.avatar      | the avatar URL of system messages                            |
| webhook.appearance.user.name         | the author name of user messages. Available variables: %user% |
| webhook.appearance.user.avatar       | the avatar URL of user messages. Available variables: %user% |
| whitelist.users                      | list of user IDs to whitelist for mirroring- all users permitted if none are listed. |
| whitelist.roles                      | list of role ids to whitelist for mirroring- all roles permitted if none are listed. |
| whitelist.channels                   | list of channel ids to listen for messages on. Applied before checking `user` or `role` whitelists. |
| remote-execution.prefix              | prefix to use for commands that should be passed to the Minecraft server. |
| remote-execution.op_role_id          | role ID for which all commands will be executed as op.       |
| remote-execution.permissions.default | list of permissions to grant all users by default.           |

