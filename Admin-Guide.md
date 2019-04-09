# CarrotShop Admin Guide

This guide is for server administrators that want to create shops that are not linked to real accounts or items

You will need [special permissions](https://github.com/TheoKah/CarrotShop/wiki/Permissions) to be allowed to create those shops

## Infinite and Admin shops

The process is [exactly the same as for users](https://github.com/TheoKah/CarrotShop/wiki/User-Guide) except that:
- you need to use `[aBuy]`, `[aSell]`, `[aTrade]`, `[aDeviceOn]`, `[aDeviceOff]` or `[aToggle]` on the 1st line of the sign for admin shops
- you need to use `[iBuy]`, `[iSell]` or `[iTrade]` on the 1st line of the sign for infinite shops
- You can destroy the chests after you setup the infinite shops

Admin shops work the same as player shops except they are not linked to an account in the economy plugin. They still need items and chests.

You can change the default currency using `/cs config currency`

## Command shops

Command shops allow server owners to execute console commands when a player click a shop sign

You will need 2 items before you can setup a command shop:
- some redstone dust
- a sign

1. Put the sign down and setup it _(see below)_
2. Punch the sign with the redstone
3. Populate the shop file with commands _(see below)_

### Write the sign

- 1st line **must** be `[Cmd]` (case insensitive)
- 2nd & 3rd lines can be whatever you want.
- 4th line **can** be the price for executing the command

### Write the command file

Console command files are created in the plugin's config folder, in the `cmds` directory
You can find the name of the file to edit in chat or in console after you punched the sign

Open the file with a text editor and add the command you want executed. One per line
Type commands without `/` prefix, as you would do in console

:ok_hand: You can use placeholders `%uuid%` and `%username%` in this file. Will be replaced by the player that triggered the sign before execution