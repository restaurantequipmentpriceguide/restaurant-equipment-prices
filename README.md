# Used restaurant equipment prices: auction sold prices by model

What used commercial kitchen equipment actually sells for at auction: the median hammer price per unit, per make and model,
and a monthly price index by equipment category. Published by [Restaurant Equipment Price Guide](https://restaurantequipmentpriceguide.com/), which shows the
same figures page by page and updates them every day. This repository is refreshed once a month.

Data date: 2026-12-09. Rows: 496 in `data/values.csv` (models with a current price: 329 used, 167 new;
156 makes, 11 categories, out of 3065 models on the site), 275 in
`data/price-index.csv` (25 months, 2024-02 to 2026-11), 280 in `data/price-index-models.csv`.

## Files

### `data/values.csv`

One row per model with a current price: the median hammer price of the last 12 months (365 days), once the model
has at least 5 sales of one condition. Used comes first; a model with at least 5 new
sales and fewer than 5 used ones gets its new median, labelled `new`. Used and new sales are never mixed
in one figure. A model with fewer sales in the last 12 months is not listed, even when the site shows an older "last known
price" for it.

| Column | Meaning |
|---|---|
| `id` | the model's id on the site (`make/model`) |
| `make` | the make's id |
| `make_name` | the make as written |
| `model` | the model number as the site shows it |
| `category` | the equipment category's id (`cooking`, `refrigeration`, `warewashing`...) |
| `category_name` | the category as written |
| `name` | the model's name on the site |
| `url` | its page, with every sale behind the price |
| `condition` | `used`, or `new` (brand new, or scratch and dent) |
| `median_usd` | the median hammer price per unit, US dollars, whole dollars, without the buyer's premium |
| `sales_12m` | the number of sales of that condition the median is taken from |
| `value_date` | the date of the price |

### `data/price-index.csv`

One row per month and category. A model is compared when it sold used at least 3 times in both the
month and the month before; its change is the change in its median price. The category's `change` is the median of those
changes, left empty when fewer than 5 models could be compared. Only used sales count. A month is
published on the 8th of the following month and never changes afterwards. Columns: `month`,
`category`, `category_name`, `change` (a fraction: `0.0370` is +3.70%), `compared`, `rose`, `fell`, `unchanged`,
`category_sales` (all the category's used sales that month), `published_date`, `url` (the month's page).

### `data/price-index-models.csv`

The models behind each figure: `month`, `category`, `id`, `name`, `prev_sales`, `prev_median_usd`, `sales`, `median_usd`,
`change`.

## How the prices are collected

Ended lots from the public auction sources PCI Auctions and Restaurant Auction Company are read every day; only lots that sold count. A price is the hammer
price per unit, without the buyer's premium: a lot of several identical units counts once, at the price per unit. Each lot is
matched to one make and model. Smallwares, furniture, vehicles, parts and accessories, mixed lots, unsold lots and
placeholder sales (not real prices: any sale under $1, a sale under $5 that is less than 5% of the median of the same
model's other sales in the same condition, a sale under $5 that is the model's only sale in that condition, and a model's sales in a condition over the last 12 months, or before them, when all of them are under $5) are left out. Details: [how the prices are worked out](https://restaurantequipmentpriceguide.com/methodology/) and [the price index](https://restaurantequipmentpriceguide.com/price-index/).

## Licence and citation

[CC BY 4.0](LICENSE): free to share and adapt, also commercially, with attribution and a link to https://restaurantequipmentpriceguide.com/.

Cite as: Restaurant Equipment Price Guide, restaurantequipmentpriceguide.com, December 2026.
