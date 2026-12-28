# Go backend

Paths below are relative to `backend/`. Run Go commands from the repository root, where the module is defined.

## Follow a request

- `main.go` loads configuration, configures logging, opens PostgreSQL and calls `database.InitDB`. Register new GORM models in `database/initDB.go` and test migrations against existing rows where the storage format changes.
- `web/initWeb.go` builds the Fiber app. Register private endpoints on `v1` after `RequireAuth` and before the fallback handlers. Keep the CSRF middleware and apply role checks on the server. Test denied requests as well as successful ones.
- `web/apiAuth.go` owns the FusionAuth flow and in-memory sessions. Setting `disable_fusionauth = true` under `[auth]` grants admin access and binds to loopback. Keep that setting confined to local development.
- Use the `ImageProvider` and `SendContact` fields of `web.API` to substitute fakes in tests. See `web/apiAuth_test.go` for the mock FusionAuth server. Preserve the log redaction covered by `web/logging_test.go`.

## Data conventions

- Orders use versioned mutations. Check request visibility and approval rules in [the role matrix](../docs/orders.md). JSON and SQL unit prices are in cents, including fractional cents. `database.OrderMoney` counts thousandths of a cent. Sum before rounding and keep `../frontend/src/lib/orderPrices.ts` in sync.
- `web/apiWebsite.go` separates protected `/api/v1/website` editing from public `/website` projections. Check publishing time, language and references before exposing new content. Keep the shared `websiteWrite` transaction lock around reference updates and image deletion.
- Cloudflare stores the image files. PostgreSQL stores metadata. Check both `web/apiImages.go` and `cloudflare/delivery.go` when changing image URLs.

## PostgreSQL integration tests

Use a disposable database with schema creation privileges. The [CI workflow](../.github/workflows/docker-build.yml) shows the PostgreSQL service and matching TOML. Only the `[database]` section is needed. Point `TAS_TEST_CONFIG` at the absolute path to the test file because Go runs tests from package directories.

```sh
TAS_TEST_CONFIG=/absolute/path/to/test.toml go test -race -count=1 -v ./backend/...
```

Both orders and website tests use `websiteDatabase` in `web/website_test.go`. It creates an isolated schema and rolls back the transaction on cleanup. Check the verbose output for skipped tests. For a focused run, add `-run 'TestOrder|TestStandardParts'` before the package argument.
