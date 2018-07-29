# Server Command
## `.moe server [<configName> <configValue>]`
## Min permission level: `Mod`
Sets a configuration value for this current server. Note that `configName` needs to be one word. Providing no arguments will list all current configurations for this server, as well as any misconfigurations that would break things.

[Finding discord IDs](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)

[Common configurations and scenarios](#configurations)

## Arguments
* `WelcomeMessage` - A message that is displayed to users when they join the server. Max length of 1900 characters.
* `WelcomeChannel` - A channel ID to send `WelcomeMessage` to. If not set then `WelcomeMessage` will be sent via a DM.
* `VeteranRank` - A number which is the rank required to reach veteran status. See [the veteran wiki page](https://github.com/camd67/moebot/wiki/veteran) for more information on veteran status. Requires `VeteranRole` and `BotChannel` to be set as well.
* `VeteranRole` - A role ID to assign when the user reaches `VeteranRank`. See [the veteran wiki page](https://github.com/camd67/moebot/wiki/veteran) for more information on veteran status.
* `BotChannel` - A channel ID to send any bot related messages to that aren't triggered by a user such as veteran status or misconfigurations for automated actions. Required for many parts of moebot and should be set as soon as inviting moebot to your server.
* `RuleAgreement` - Message a new user must type in order to be "accepted" into the server. This will give them `BaseRole` **IF** they also have `StarterRole` as one of their roles. Max length of 1900
* `StarterRole` - Role ID for the role that a user will get when they first join the server.
* `BaseRole` - Role ID for the role that a user will get when they type in the `RuleAgreement`. Requires both `RuleAgreement` and `StarterRole` to be set.
* `Enabled` - boolean (true or false) flag to enable or disable **ALL** of moebot in this server. Note that even if moebot is disabled the server owner can still run any command.

# Configurations
## Setting up a veteran status system
You'll need to set both `VeteranRank` to a number and `VeteranRole` to a valid discord role ID.
## Setting up an automated role assignment when a user joins a server
Set `StarterRole` to a valid role ID
## Setting up a gated server where you must read the rules
Set `StarterRole` to a valid role ID, which will be assigned when a user first joins the server. Then set `BaseRole` to a role ID you want to assign AFTER the user reads the rules. Then set `RuleAgreement` which will be matched against any text that user enters into the server until they lose `StarterRole`. Note that all spaces and punctuation are removed from the message before checking for equality.
## Turning off all moebot features without removing her from the server
`.moe server enabled false`