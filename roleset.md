# Roleset Command
## `.moe roleset -role <role name> -group <group name> [-trigger <trigger> -confirm <confirmation message> -security <security code>]`
## Min permission level: `Mod`
Creates a new moebot role that is tied to a discord role. Check out the [permit command](https://github.com/camd67/moebot/wiki/permit) for information on permissions. This role can be added by anyone as long as they type in the trigger using `.moe role`. The group determines how the role can be added and removed.

## Arguments
* `-trigger <trigger>` - The trigger used with `.moe role` to self assign this role. Max length of 100 characters.
* `-confirm <confirmation message>` - The confirmation message a user receives via DM in order to assign this role. Must be less than 1900 characters. By setting this you can make a role assignable only after a user reads through the message provided here. Note that at the end of the confirmation message `Your confirmation code -123456` will be appended to the end of your confirmation message automatically.
* `-security <security code>` - Security code to append on the end of the confirmation message. User must provide this code (prefixed with `-`) along with their custom user code in order to self assign this role if set.
* `-group <group name>` - group to associate this role with. The group must already exist, see [`groupset`](https://github.com/camd67/moebot/wiki/groupset) for more information.