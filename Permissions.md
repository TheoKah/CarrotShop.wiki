# CarrotShop Full Permissions list

## Those permissions are generally enough for players
`carrotshop.create` & `carrotshop.report.self`

### If you are using multiple currencies and want to allow your players to change the currency of their signs
`carrotshop.setup.currency`

### If you are using GriefPrevention and your players cannot use the shops
- `/cf interact-block-primary minecraft:wall_sign true`
- `/cf interact-block-primary minecraft:standing_sign true`
- `/cf interact-block-secondary minecraft:wall_sign true`
- `/cf interact-block-secondary minecraft:standing_sign true`

## Full permission list
`carrotshop.create` create Buy, Sell and Trade signs

`carrotshop.create.buy` create Buy signs

`carrotshop.create.sell` create Sell signs

`carrotshop.create.trade` create Trade signs

`carrotshop.create.device` create DeviceOn, DeviceOff and Toggle signs

`carrotshop.create.bank` create Bank signs

`carrotshop.setup.currency` use the stick to change a sign currency

`carrotshop.report` generate reports for self and other players

`carrotshop.report.self` generate reports for self

`carrotshop.report.other` generate reports for others players

`carrotshop.admin` grand all admin sub permissions

`carrotshop.admin.override` destroy shops of other players

`carrotshop.admin.ibuy` create iBuy signs

`carrotshop.admin.isell` create iSell signs

`carrotshop.admin.itrade` create iTrade signs

`carrotshop.admin.abuy` create aBuy signs

`carrotshop.admin.asell` create aSell signs

`carrotshop.admin.atrade` create aTrade signs

`carrotshop.admin.heal` create Heal signs

`carrotshop.admin.cmd` create Cmd signs

`carrotshop.config.currency` change default currency

`carrotshop.config.reload` reload the config
