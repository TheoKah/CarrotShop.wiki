# CarrotShop User Guide

This guide is for players using CarrotShop for the first time.
There are multiple types of signs
1. **Shops** Allows players to exchange items
2. **Devices** Allows players to trigger levers
3. **Miscellaneous** Other kind of signs

## Shops

There are 3 kinds of shops
1. **Buy** Allows other players to buy items from you
2. **Sell** Allows other players to sell items to you
3. **Trade** Allows other players to trade items with you for other items

You will need 4 items before you can setup a shop:
- some redstone dust
- a chest or a trapped chest _- two if you setup a trade sign_
- a sign
- the items you want to sell, buy or trade _- duh_

1. Put the chest down with the items you want to exchange in one transaction in it
2. Put the sign down and setup it _(see below)_
3. Punch the chest then the sign with the redstone
4. Supply the chest with more items in case this is a buy or trade sign


:exclamation: The shop will not work correctly with double chests

:+1: You can alternate chests and trapped chests as they won't connect and will take less room

:ok_hand: Trade signs will work even with no economy plugin installed

## How to setup the sign

### For Buy and Sell signs

- 1st line **must** be `[Buy]` or `[Sell]` (case insensitive)
- 2nd & 3rd lines can be whatever you want.
- 4th line **can** be the price for the items

### For Trade signs

- 1st line **must** be `[Trade]` (case insensitive)
- 2nd, 3rd & 4th lines can be whatever you want.

## Devices

There are 3 kinds of devices
1. **DeviceOn** Allows other players to switch a lever on
2. **DeviceOff** Allows other players to switch a lever off
3. **Toggle** Allows other players to switch a lever on, then off again after 2 seconds

:ok_hand: Device signs will work even with no economy plugin installed

You will need 3 items before you can setup a device sign:
- some redstone dust
- a lever
- a sign

1. Put the lever down
2. Put the sign down and setup it _(see below)_
3. Punch the lever then the sign with the redstone

### For sign setup

- 1st line **must** be `[DeviceOn]`, `[DeviceOff]` or `[Toggle]` (case insensitive)
- 2nd & 3rd lines can be whatever you want.
- 4th line **can** be the price for toggling the lever

## Miscellaneous

There are 2 kinds of miscellaneous signs
1. **Heal** Will heal a player
2. **Bank** Will display the bank balance of the player

:+1: Bank signs are useful if you are using multiple currencies

You will need 2 items before you can setup a misc sign:
- some redstone dust
- a sign

1. Put the sign down and setup it _(see below)_
2. Punch the lever then the sign with the redstone

### For sign setup

- 1st line **must** be `[Heal]` or `[Bank]` (case insensitive)
- 2nd & 3rd lines can be whatever you want.
- 4th line **can** be the price for performing the action

:ok_hand: Bank signs are always free to use

## Currencies

If your server has multiple currencies and you have the correct permission, you can change your shop currency by clicking it with a stick

## Use Shops

Left-click a sign to have info about items involved
Right-click a sign to perform the transaction

## Destroying a Shop

You can destroy the shop breaking the sign or the chest. If you are in creative mode, you need to destroy it with bedrock

## Hide chat messages when someone uses your shops

You can toggle ON/OFF the messages with `/hideshopchat`.
aliases: `shophide`, `carrothide`, `shide`, `chide`, `sh`, `ch`