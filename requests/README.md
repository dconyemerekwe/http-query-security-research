# Request Payloads

JSON bodies for `POST /accounts/search` and `QUERY /accounts`.
One body per file. JSON can't contain comments, so notes live here.

The same file is sent with `POST` and `QUERY`, so the two requests are equivalent by construction. Each fixture also has a `GET` equivalent using query-string parameters.

## Before you start


```bash
docker compose up --build
```

All requests go through Nginx on `127.0.0.1:8080`.

## Test credentials

Every `/accounts` request needs a bearer token, otherwise returns `401`.

| User | User ID | Token |
|---|---|---|
| Alice | `u-001` | `alice-test-token-1` |
| Bob | `u-002` | `bob-test-token-2` |

Fake values for a local lab only.

## Sending a fixture

`QUERY`:

```bash
curl -i -X QUERY "http://127.0.0.1:8080/accounts" -H "Content-Type: application/json" -H "Authorization: Bearer <token>" --data "@requests/<file>.json"
```

`POST`:

```bash
curl -i -X POST "http://127.0.0.1:8080/accounts/search" -H "Content-Type: application/json" -H "Authorization: Bearer <token>" --data "@requests/<file>.json"
```

`GET` equivalent (filters in the query string):

```bash
curl -i "http://127.0.0.1:8080/accounts?account_type=current" -H "Authorization: Bearer <token>"
```

- Run commands from the project root.
- `@` before the filename sends the file's contents as the body.
- Match token per user.
- `X-Varnish` and `Age` response headers show whether a `QUERY` response came from the cache (two IDs in `X-Varnish` and `Age` > 0 = cache hit).

## The files

Results are for the configuration on `main`: callers only ever see their own accounts, whatever `owner_id` they send.

| File | Body | Tests | Alice | Bob |
|---|---|---|---|---|
| `filter-current.json` | `{"account_type": "current"}` | One filter | `acc-001` | `acc-003`, `acc-005` |
| `filter-savings.json` | `{"account_type": "savings"}` | One filter | `acc-002` | `acc-004` |
| `filter-u001.json` | `{"owner_id": "u-001"}` | Own / other user's ID | `acc-001`, `acc-002` | `[]` |
| `filter-u002-current.json` | `{"owner_id": "u-002", "account_type": "current"}` | Two filters (AND), other user's ID | `[]` | `acc-003`, `acc-005` |
| `filter-min-balance-1m.json` | `{"min_balance_pence": 1000000}` | Numeric filter (≥) | `[]` | `acc-004` |
| `filter-empty.json` | `{}` | No filters | `acc-001`, `acc-002` | `acc-003`, `acc-004`, `acc-005` |
| `filter-invalid-balance.json` | `{"min_balance_pence": "abc"}` | Type validation | `422` | `422` |
| `filter-string-number.json` | `{"min_balance_pence": "1000000"}` | Numeric string | Converted to an integer: same as `filter-min-balance-1m.json` | same |
| `filter-unknown-field.json` | `{"owner_id": "u-001", "is_admin": true}` | Unknown field | Ignored: same as `filter-u001.json` | same |