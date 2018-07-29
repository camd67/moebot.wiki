**Welcome to Moebot's Wiki!**

Please check the sidebar to find links to every command and feature.

If you find something is missing or incorrect please file a [bug report by clicking this](https://github.com/camd67/moebot/issues/new?template=bug_report.md) and we'll make sure to fix it!

If you'd like to request something be added to moebot file a [feature request by clicking this](https://github.com/camd67/moebot/issues/new?template=feature_request.md) and we'll take a look at it.

If you're a developer check out the [developer](https://github.com/camd67/moebot/wiki/developer) page for information on getting started developing with moebot. We're welcome to pull requests from anyone, although not all feature changes will get in.

## Command documentation is as follows:
* `[]` - Anything within brackets are optional for the command. These usually have some sort of default, but not always.
    * Example: `.moe sub [<type>]` means that `type` is optional
* `<>` - Anything within angle brackets denote something you should replace with text of your choice. **Don't include the `<>`**
    * Example: `.moe groupset -name <group name> ...` means that you should replace `<group name>` with something like `.moe groupset -name My Group`
* `-` - Anything prefixed with a `-` usually means it's a tag for the command. These **should** include the `-` in them and whatever comes after the `-` will be tied to the tag
    * Example: `.moe roleset -role <role name> -trigger <trigger>` will tie anything after `-role` and before the next `-` to the role. So `.moe roleset -role A cool role -trigger acr` will result in `role = "A cool role"` and `trigger = "acr"`