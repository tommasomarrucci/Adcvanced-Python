# Design note

## Architecture

Each module does one job, and only `cli.py` knows about the command line.

```
cli.py         read the command-line words (a list), call the workflow, print, exit code
workflow.py    the steps of each command: validate -> import -> simulate -> save -> export
config.py      read the TOML file, check every section, key, type and value -> Settings
validation.py  read the CSV files and check them -> records + list of problems (no database)
database.py    SQLite schema, import, saving runs, and every SQL summary
policies.py    ReplenishmentPolicy and its two subclasses
simulation.py  Catalogue, Poisson demand, storage allocation and the daily engine (NumPy)
reporting.py   CSV writing, validation_report.txt and report.txt
money.py       euro <-> integer cents
```

Data flows one way: `config` -> `validation` -> `database` -> `simulation` ->
`database` -> `reporting`. The simulation never reads files or the database, so the
tests can give it a hand-made demand array and check the result by hand.

## The meaningful design decision: one demand array, whole-array simulation

`generate_demand` draws the full (60 days x 8 products) Poisson array once with
`np.random.default_rng(seed)`. Every policy and allocation rule runs on that same array,
so a difference in results can only come from the ordering decisions, not from luck.

The engine loops over days, because today's stock depends on yesterday's orders, but
each day handles all products at once with NumPy: `np.minimum(demand[day], stock)` for
sales and the policy's `np.where` mask for orders. Money is worked out after the loop on
whole arrays with broadcasting: `units_sold * price_cents` multiplies a (60, 8) array by
a vector of 8 prices. Totals per product and per scenario are then computed in SQL.

## Inheritance

`ReplenishmentPolicy` holds the threshold and the shared rule "order only when stock is
strictly below the threshold" (`needs_order`). Its `order_quantities` raises
`NotImplementedError`. The two subclasses call `super().__init__` and override only the
part that really differs, how much to order:

- `FixedQuantityPolicy`: `np.where(needs_order, quantity, 0)`
- `OrderUpToPolicy`: `np.where(needs_order, target - stock, 0)`

The engine calls `policy.order_quantities(stock)` and never checks which class it has,
so the daily logic is written once. The constructors check their own parameters, and
`config.py` turns those errors into configuration errors. `ConfigError` itself
inherits from `ValueError`.

## Database

| Table | Primary key | Notes |
|---|---|---|
| `products` | `product_id` | prices and costs in cents, `CHECK` > 0; stock `CHECK` >= 0 |
| `historical_sales` | (`sale_date`, `product_id`) | foreign key to products; the key makes duplicate imports impossible |
| `simulation_runs` | `run_id` | policy and its parameters, allocation rule, capacity, seed, days, RNG method, NumPy version, the full effective configuration as text |
| `daily_results` | (`run_id`, `day`, `product_id`) | foreign keys to runs and products, with checks that sales plus lost sales equal demand and that end stock equals start stock minus sales |

SQL values go through `?` or `:name` parameters. The import checks the stored history
and writes the new records in one transaction. It uses a set of stored product IDs
to choose between `INSERT` and `UPDATE` and a set of stored product-date pairs to
skip repeat sales. If a stored pair is missing from the configured CSV or has a
different quantity, the import fails with a validation report. New datasets can use a
separate database path in TOML. The comparison saves its runs together in a second
transaction. When replacing a run, it deletes the daily rows first and the run second.
Two loops over days and products build the SQLite rows from the NumPy arrays.
The exports query the IDs of the saved runs.
The `runs` command lists the complete history. The CLI closes the connection in a
`finally` block.

SQL computes units and revenue by product, revenue by category (`JOIN`), best
sellers in a date range (parameterised `BETWEEN`), saved runs, and totals by shop
and product (`GROUP BY` over `daily_results`).

## Choice of Python types

- **Integer cents** for every amount: sums are exact, so a total never comes out as
  5517.699999999999. Input such as "1.20" is split at the decimal point and turned into
  1 * 100 + 20 cents, with no float arithmetic; amounts like 1.234 are rejected. Euros
  appear only in output, always with two decimals.
- **Named tuples** (`collections.namedtuple`: `ProductRecord`, `SaleRecord`, `Settings`)
  for fixed records: they are immutable and are already tuples, so `executemany` can
  insert them directly.
- **The command line is a list**: `sys.argv[1:]` holds the words typed after the program
  name. `parse_arguments` removes `--config FILE` (and `--limit N`) from the list, checks
  the command and returns a dictionary; the tests call `main()` with their own lists.
- **Sets** wherever uniqueness matters: seen product ids, (date, product) pairs, and
  missing or unknown config keys (`table.keys() - expected`).
- **Dictionaries** for keyed lookups: the first row of each (date, product) pair, the
  stored quantities when looking for conflicts, and the command name -> function table
  in the CLI.
- **Lists** keep product order fixed, so position i means the same product in every array.
- **NumPy arrays** for everything (days x products) in the simulation.

## Input and command-line tools

The core uses course material including lists, dictionaries, sets, named tuples,
classes, exceptions, `pathlib`, `sqlite3`, NumPy and `assert`. These standard-library
tools handle the input formats and command line.

- `tomllib`: the configuration has to be a TOML file, and this is the standard reader.
- `csv`: reads and writes the CSV files and handles quoting correctly.
- `datetime.date`: checks that dates are real ISO dates (2026-02-30 is rejected) and
  steps through the history day by day to find missing rows.
- `sys.argv`: gives the CLI a list of command-line arguments.

## Modelling assumptions

- Historical sales equal demand: the shop had no stockouts in the past.
- Mean daily demand per product is the average over the whole 90-day window (the same
  window for every product). Future demand is Poisson with that mean, independent across
  days and products. Poisson gives whole numbers >= 0 that vary around the average.
- Daily order: receive yesterday's orders, sell min(demand, stock), lose the rest for
  good, charge holding cost on end-of-day stock, then place orders for tomorrow morning.
- A fixed order cost is charged once per product with a positive order. Orders placed on
  the last day are charged and reported as outstanding, separate from on-hand stock.
- Final inventory value (final stock x purchase cost) is reported separately and never
  subtracted as cost of goods sold.
- Storage: one unit takes one storage unit. Initial stock above capacity is rejected.
  Before ordering, free space = capacity minus end-of-day stock, because all orders arrive
  together the next morning. Space goes to products in priority order, each getting up to
  its full request. Rules: `product_id_ascending` and `unit_margin_descending` (ties by
  product id).

## Limitations

- One seed and one 60-day path. The two best scenarios differ by EUR 4.52 (under 1%),
  so they are practically tied; more seeds would be needed to separate them.
- If there were stockouts in the past, the historical means underestimate demand.
- No trend, weekly pattern or seasonality, and no link between products.
- Historical revenue uses the current catalogue prices for the whole period.
- The greedy allocation never splits space in proportion to need; a product late in
  the priority order can get nothing on busy days.

## AI-use statement

We used ChatGPT to draft an initial version of the application, documentation
and presentation outline. We used Claude Code to help review the draft against the
specification and adapt it to the material covered in class. The review led to
vectorised NumPy calculations, SQL aggregation of simulation results and additional
tests.

One example we verified was the revised simulation engine. In a four-day worked
example, fixed quantity gives EUR 6.10 in operating result and order up to gives
EUR 5.90. The test checks those totals as well as daily stock and orders. We also
used Codex to review the submission and add regression tests for changing the seed
and horizon, incompatible stored sales, and malformed CSV and TOML input.

## Contribution statement

> **Pending confirmation from the group.** Record each member’s implementation
> and the code they reviewed before submission.

| Member | Implemented | Reviewed |
|---|---|---|
| PIETRO NICOLAZZI | | |
| NICOLA RIZZUTO | | |
| MAIA TRUBIANO | | |
| TOMMASO MARRUCCI | | |
| HADRIEN RAYMOND JULIEN GIRAL--GHATTAS | | |
| IPPOLITO INCISA DELLA ROCCHETTA | | |

Shared design decisions: storage extension; integer cents; one shared demand array per
comparison; refuse conflicting re-imports rather than overwrite history; run ids that
are replaced on re-run instead of appended.
