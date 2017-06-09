# CarrotShop Reports

One can generate a report for shops he owns using the `/carrotshopreport` command or an alias

### Command aliases
- `carrotshopreport`
- `shopreport`
- `carrotreport`
- `cr"`
- `sr`
- `creport`
- `sreport`

### About the data
Full shop logs is stored in the config folder on the server and is exported when a player types the command to a firebase database (Google) and will be deleted after 24h (each command generate a new report).

Exhaustive list of data exported:
- Server MOTD
- Server default currency details (symbol & name)
- Shop owner username and UUID
- Buyer username and UUID
- Items names, quantity and price
- The 4 lines written on the signs and their location in world
- Timestamps of transactions and report generation