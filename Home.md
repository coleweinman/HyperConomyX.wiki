Welcome to the HyperConomyX wiki!

**Single Object Info Signs**

The following info signs display information for a single item, account, or tax rate. The first line is the sign type. The other three lines are three different parameters. See the examples below.

| Name                   | Sign Type (Line 1) | Parameter 1 (Line 2) | Parameter 2 (Line 3) | Parameter 3 (Line 4)     |
|------------------------|--------------------|----------------------|----------------------|--------------------------|
| Item Price Change      | OBJCHANGE          | Object Name          | Object Name          | Time Period              |
| Buy Price              | BUY                | Object Name          | Object Name          | Quantity OR Enchant Type |
| Sell Price             | SELL               | Object Name          | Object Name          | Quantity OR Enchant Type |
| Stock Level            | STOCK              | Object Name          | Object Name          |                          |
| Total Stock Level      | TOTALSTOCK         | Object Name          | Object Name          |                          |
| Object Value           | VALUE              | Object Name          | Object Name          |                          |
| Object Status          | STATUS             | Object Name          | Object Name          |                          |
| Static Price           | STATICPRICE        | Object Name          | Object Name          |                          |
| Start Price            | STARTPRICE         | Object Name          | Object Name          |                          |
| Stock Median           | MEDIAN             | Object Name          | Object Name          |                          |
| Tax Amount             | PRODUCTTAX         | Object Name          | Object Name          | Quantity OR Enchant Type |
| Sell & Buy Price       | SB                 | Object Name          | Object Name          | Quantity OR Enchant Type |
| Tax Rate               | TAXRATE            | Tax Type             |                      |                          |
| Balance                | BALANCE            | Account Name         | Account Name         |                          |
| Account Balance Change | ACTCHANGE          | Account Name         | Account Name         |                          |

**Scrollable, Multi-Object Info Signs**

These signs can show many different objects.
For all these signs, the first line is still the sign type, but the second line is either the place for the sign to show or "scroll" to enable sign scrolling. For signs displaying items, the third line is either "ALL", "ENCHANTS", or an item category prefixed with a "C:<category>". For signs displaying accounts, the third line is either "ALL", "PLAYERS," or "BANKS". For the Top Price Changes and Top Object Price Changes, the fourth line is the time period.

| Name                    | Sign Type (Line 1) |
|-------------------------|--------------------|
| Top Stock               | TOPSTOCK           |
| Top Total Stock         | TOPTOTALSTOCK      |
| Top Value               | TOPVALUE           |
| Top Buy                 | TOPBUY             |
| Top Sell                | TOPSELL            |
| Top Product Tax         | TOPPRODUCTTAX      |
| Top Median              | TOPMEDIAN          |
| Top Static Price        | TOPSTATICPRICE     |
| Top Start Price         | TOPSTARTPRICE      |
| Top Object Price Changes | TOPOBJCHANGE      |
| Top Account Balances    | TOPBALANCE         |
| Top Account Changes     | TOPACTCHANGE       |

**Examples**

| Line 1 | BUY    |
|--------|--------------|
| Line 2 | NETHER |
| Line 3 | STAR   |
| Line 4 | 5      |

| Line 1 | TOPSTOCK |
|--------|--------------|
| Line 2 | scroll   |
| Line 3 | C:FOOD   |
| Line 4 |          |

| Line 1 | TOPBUY   |
|--------|--------------|
| Line 2 | 1        |
| Line 3 | ENCHANTS |
| Line 4 |          |

| Line 1 | TOPOBJCHANGE |
|--------|--------------|
| Line 2 | scroll       |
| Line 3 | ALL          |
| Line 4 | 1h           |

