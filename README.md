# EzUpdater

Import expenses, income, and transfers into ezBookkeeping from a Jupyter notebook. Each batch has a default account. An individual `[[expenses]]` or `[[incomes]]` table can specify its own `account`. Duplicate checks cover these accounts too. You can preview the transactions, totals, and possible duplicates before submitting the batch.

## Getting started

Install uv and have your ezBookkeeping API URL and token handy. From the repository root, copy `.env.example` to `.env` and set `EZBOOKKEEPING_API_URL` to your API base URL, including `/api/v1`. If you export the same variable in your shell, it takes precedence over `.env`.

Start JupyterLab from the repository root.

```sh
uv sync --locked
uv run --locked jupyter lab
```

Open [import_transactions_by_account.ipynb](import_transactions_by_account.ipynb) and run the cells in order. If you haven't set an API URL, enter it when prompted. The token prompt hides what you type.

## Import a batch

1. Run **Load accounts and categories**.
2. In **Batch**, set `ACCOUNT` and fill in the transaction lists, or save a TOML file under `batches/` and enter its filename when prompted. Git ignores this directory.
3. Run **Preview the batch**. Check the totals and investigate any rows marked `REVIEW`. The notebook looks for duplicates both within the batch and in ezBookkeeping. It matches transactions by local date, type, account, and amount. For transfers, it also checks the destination account and amount.
4. Set `APPLY_CHANGES = True` and run **Submit the batch**. The notebook checks for duplicates again and submits the batch only if the check passes.

### TOML batch format

Set `account` and add one table for each transaction. Use the account and category names from your ezBookkeeping instance. Put dates and amounts in quotes and use positive amounts with up to two decimal places. Each transfer must include the batch account, and cross-currency transfers must include a positive `destination_amount` in the destination currency. You can omit unused sections and leave out `comment` and `parent` when you don't need them.

```toml
account = "Checking"

[[expenses]]
date = "2026-01-15"
amount = "1234.56"
category = "Groceries"

[[incomes]]
date = "2026-01-16"
amount = "100.00"
category = "Interest"

[[transfers]]
date = "2026-01-17"
amount = "5000.00"
source = "Savings"
destination = "Checking"
category = "Transfer"
```

For an expense, income, or transfer, add an optional local clock time such as `time = "14:35:12"` alongside `date`. When the batch date matches the local date at submission, any row without an explicit time uses the local clock immediately before its API request. On other dates, date-only `Pago Tarjeta` transfers still use the local clock and all other date-only rows default to 23:59:59. The batch date is always preserved.

The notebook uses the `America/Argentina/Salta` time zone (UTC−03:00). If you omit `parent` for a `Super` expense, the notebook uses `Comida y bebida` (Food and Drink) below `SUPER_THRESHOLD` and `Vivienda y artículos para el hogar` (Housing and Household Items) at or above it. The default threshold is `100000`. To choose a different parent, set `parent` on the transaction.

The notebook submits transactions one at a time. If an import is interrupted, check which transactions made it into ezBookkeeping and remove them from the batch before trying again. Before committing the notebook, set `APPLY_CHANGES = False`, empty the transaction lists, and clear the cell outputs.

## Delete transactions by ID

Use the IDs printed on the `[CREATED]` lines. In **Delete transactions by ID**, add them to `DELETE_IDS` as quoted strings. Run the cell with `APPLY_DELETIONS = False` to preview the deletions. When you're ready, set it to `True` and run the cell again. If deletion is interrupted, remove the IDs marked `[DELETED]` before retrying.
