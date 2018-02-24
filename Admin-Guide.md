# CarrotShop Admin Guide

This guide is for server administrators that want to create shops that are not linked to real accounts or items

The process is [exactly the same as for users](https://github.com/TheoKah/CarrotShop/wiki/User-Guide) except that:
- you need to use `[aBuy]`, `[aSell]`, `[aTrade]`, `[aDeviceOn]`, `[aDeviceOff]` or `[aToggle]` on the 1st line of the sign for admin shops
- you need to use `[iBuy]`, `[iSell]` or `[iTrade]` on the 1st line of the sign for infinite shops
- You can destroy the chests after you setuped the infinite shops

Admin shops work the same as player shops except they are not linked to an account in the economy plugin. They still need items and chests.

You can change the default currency using `/cs config currency`

You will need [special permissions](https://github.com/TheoKah/CarrotShop/wiki/Permissions) to be allowed to create those shops