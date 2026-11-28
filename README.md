# EzUpdater

A Python notebook for importing batches of expenses, income, and transfers for a selected ezBookkeeping account. Before submitting a batch, the notebook validates the account, resolves categories, and displays totals and possible duplicates.

## Setup

You need uv, access to an ezBookkeeping instance, and an API token.

```sh
uv sync --locked
uv run --locked jupyter lab
```

For a new installation, copy `.env.example` to `.env` in the repository root and set `EZBOOKKEEPING_API_URL`. Start Jupyter from that directory. An environment variable exported in your shell takes precedence over the value in `.env`.

Open [import_transactions_by_account.ipynb](import_transactions_by_account.ipynb) and run the cells in order.

## Import a batch

1. If the API URL is missing from your configuration, enter the base URL when prompted, for example `https://ezbookkeeping.example.com/api/v1`. You can also set `EZBOOKKEEPING_API_URL` before starting Jupyter. The notebook asks for the API token in a hidden input field.
2. Load accounts and categories from the API. Set `ACCOUNT` to the name of the account for the batch.
3. Save each batch as its own TOML file in the Git-ignored `batches/` directory. In **Batch**, enter only the filename, for example `checking.toml`. Leave the field blank to fill in the notebook lists manually.
4. Run **Validate the entire batch** and review the totals and any rows marked `REVIEW`. Validation compares the local date, type, account, and amount within the batch and against existing transactions. For transfers, it also compares the destination account and amount.
5. Set `APPLY_CHANGES` to `True` and run **Apply changes**. The cell validates the batch again before submitting the first transaction and stops if it finds a possible duplicate.

### TOML batch format

Set `account` and add one table per transaction. You can omit unused sections and the optional `comment` and `parent` fields. Quote dates and amounts, and use positive amounts with up to two decimal places. Each transfer must involve the batch account, and both accounts must use the same currency. Replace the example account and category names with those configured in your ezBookkeeping instance.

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

The notebook uses the `America/Argentina/Salta` time zone (UTC−03:00). For expenses in the `Super` category without an explicit parent, the notebook looks up `Comida y bebida` (Food and Drink) for amounts below `100000` and `Vivienda y artículos para el hogar` (Housing and Household Items) for amounts at or above that threshold. These names match the categories configured in ezBookkeeping. You can change `SUPER_THRESHOLD` or specify the parent on the transaction row.

The API receives transactions one at a time. If the import stops partway through, check which transactions ezBookkeeping recorded and remove those rows before validating the batch again. Before committing the notebook, reset `APPLY_CHANGES` to `False`, empty the transaction lists, and clear cell outputs.

## Delete transactions by ID

Each `[CREATED]` line displays the ID returned by ezBookkeeping. In **Delete transactions by ID**, paste the IDs as quoted strings into `DELETE_IDS` and run the cell to review the list. Set `APPLY_DELETIONS` to `True` and rerun the cell to delete the transactions. If the operation stops partway through, remove IDs marked `[DELETED]` before retrying.
