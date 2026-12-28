# Working on TAS

TAS is a Vue admin app backed by Go, Fiber and PostgreSQL. It manages orders, Cloudflare Images and bilingual website content. A separate public site consumes the published content API.

## Find the relevant code

| Task | Start here |
| --- | --- |
| API routes, authorization, migrations, integration tests | [Backend guide](backend/AGENTS.md) |
| Pages, navigation, API clients, UI checks | [Frontend guide](frontend/AGENTS.md) |
| Order permissions, requests, pricing and list actions | [Orders](docs/orders.md) |
| Publishing, translations, image references and contact form | [Website API](docs/website-api.md) |
| FusionAuth, local setup, logging and deployment | [README](README.md) |

For a change that crosses the API boundary, check the Go handler and JSON fields against the TypeScript caller. Update the relevant guide and tests when the contract or role requirements change.

## Run locally

- Use the Go version in `go.mod` and Node.js 26. Install frontend dependencies with `npm ci` in `frontend/`. Commit `frontend/package-lock.json` with dependency changes.
- Run `go run ./backend` from the repository root. TAS reads `config.toml` from the working directory and migrates the configured database on startup. Use a development database. Start from `config.example.toml` if no local config exists. Keep private TOML and `.env` files out of commits, logs and examples.
- Run `npm run build` in `frontend/` to serve the UI from Go at `http://localhost:2005`. For hot reload, see the frontend guide.
- Compose pulls a published TAS image. To exercise local changes, run the source as above or build the Dockerfile locally. Manual dispatch of the GitHub workflow publishes images.

## Verify changes

Run the checks for the areas you touched. The [CI workflow](.github/workflows/docker-build.yml) also runs database tests and builds the image.

```sh
# From the repository root
go vet ./backend/...
go test -race -count=1 ./backend/...
(cd frontend && npx eslint . && npx oxlint . && npm test && npm run build)
```

Without `TAS_TEST_CONFIG`, the Go suite skips PostgreSQL integration tests. See the backend guide for setup and report any skipped coverage.

For changes to deployment or configuration, also run the following from the root.

```sh
docker compose --env-file .env.example config --quiet
python3 -c 'import tomllib; tomllib.load(open("config.example.toml", "rb"))'
```
