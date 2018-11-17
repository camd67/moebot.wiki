To start with, just to setup some basic roles:
1. Make some roles within `discord` that you want users to assign themselves. Let's call them `A` and `B`. Do this via the discord UI
2. Create a group within `moebot` to group those roles under. Let's call it `Main` and give it an `EXC` type so users can only have one or the other. Create that with `.moe groupset -name Main -type EXC`
3. Create a role within `moebot` for each role within `discord` so users can assign them. Let's given them a trigger of their role name plus a number.
3.1. Create a role for `A` with `.moe roleset -role A -group Main -trigger a1`
3.2. Create a role for `B` with `.moe roleset -role B -group Main -trigger b1`
4. List out all the roles with `.moe role`.  You should see something like `Group (Main): a1, b1` plus some other output
5. Test out your new commands with `.moe role a1` or `.moe role b1` and verify you can assign them correctly

**NOTE**  If moebot cannot assign your role verify that her rank in the `discord` role list is higher than the roles you want to assign. Unfortunately discord doesn't report this to moebot when it fails...