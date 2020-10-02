# CarrotShop Reports

One can generate a report for shops he owns using the `/carrotshopreport` command or an alias

### Command aliases
- `carrotshopreport`
- `shopreport`
- `carrotreport`
- `cr`
- `sr`

### About the data
Full shop logs is stored in the config folder on the server and is exported when a player types the command.

Before v1.19, data was stored to a firebase database (Google) and was deleted after 24h.

Since v1.19, data is stored to a semi-public database. Anyone can retrieve the data as long as they know the ID. Data is deleted after 2h.

Exhaustive list of data exported:
- Server MOTD
- Server currencies details (symbol & name)
- Shop owner username and UUID
- Buyer username and UUID
- Items names, quantity and price
- The 4 lines written on the signs and their location in world
- Timestamps of transactions and report generation

### About the report page
Since v1.19, you can use the language file to redirect the players to your own report website.

From this website, you can get raw report data as json using a simple GET request on `https://carrotshop.xyz/<ID>.json`

Would you choose to make your own report page, please consider those points:
- It would be nice of you to credit the CarrotShop project (ore / github / discord / whatever fits your community & design) but I won't hunt you if you don't.
- If you think your design deserve to replace the default one, do contact me on <https://discord.gg/3ZSt2cq> and I would be more than happy to improve the current one.
