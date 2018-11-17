# Groupset Command
## `.moe groupset -name <name> -type <type> [-delete <name>]`
## Min permission level: `Mod`
Creates a new group for roles to be assigned to. Each role assigned to this group will follow a specific assignment convention based on the `type` set. Roles can be assigned to any number of groups and will inherit the rules for each group they are in.


## Arguments
* `-name <name>` - The name of the group. Can be anything and is not tied to any Discord resource.
* `-type <type>` - The type of the group. Possible choices include:
    * `ANY` - (Any) User can assign any role, with as many roles as they want.
    * `EXC` - (Exclusive) User can assign any role, but only have one role at any given time. Conflicting roles will be auto-removed.
    * `ENR` - (Exclusive - No remove) Same as EXC but the roles from this group cannot be removed.
    * `NOM` - (No multiples) Same as exclusive, but if you have the role from another group it won't be added.
* `-delete <name>` - Pass this in with the name of the group in order to delete that group.