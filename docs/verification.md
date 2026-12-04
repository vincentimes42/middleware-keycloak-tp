# Keycloak — stack verification

The requests are in the **Bruno** collection of this repo (`bruno/`, one
folder per step, see §5). This file keeps what Bruno does not do: start and
stop the stacks, the URLs and accounts, the reading of the JWT claims, the
Adminer and `grep` checks of Step 5, the reset.

> **Paths:** the commands below use two variables, set once per terminal
> (from the "Run" box of [`README.md`](../README.md)):
>
> ```bash
> export TP1_DIR="/path/to/middleware-listings-tp" # the Spring Boot app repo
> export KC_DIR="/path/to/middleware-keycloak-tp"  # this Keycloak repo
> ```

## 1) Prerequisites

- `docker compose` available (`docker compose version`).
- The base project (`../middleware-listings-tp/docker-compose.yml`) already up — it runs
  the API on `8080` and Adminer on `8082` (see README "Run").
- Ports `8081` (Keycloak), `9001` (Keycloak health / management) and `5436`
  (Keycloak's Postgres) free.
- Bruno installed (TP1 README, "Verification tools").

## 2) Start

```bash
cd "$TP1_DIR" && docker compose up -d   # base: API (8080) + its Postgres (5435) + Adminer (8082)
cd "$KC_DIR"  && docker compose up -d   # this: Keycloak (8081) + its Postgres (5436)
```

`depends_on` waits for `keycloak-postgres` to become `healthy` before starting
`keycloak`. The Keycloak healthcheck calls its readiness endpoint (management
port, container 9000): `healthy` means the realm is imported and the server is
ready. The same endpoint is published on host port **9001**.

```bash
docker compose ps              # keycloak healthy / keycloak-postgres healthy
docker compose logs keycloak | grep -E "Realm 'listings' (imported|already exists)"
# first boot on a new volume: Realm 'listings' imported
# "already exists. Import skipped": normal after a restart; on a volume from an
# earlier run, the realm is the old one: the Bruno test "Users alice bob carol" fails
```

(To watch the logs live: `docker compose logs -f keycloak`, Ctrl-C to quit.)

Then run the Bruno folder `Step 1 - Stack and realm`: readiness, OIDC
metadata, and, through the admin API, the realm `listings` with its users.

## 3) Useful URLs

| URL | Purpose |
|---|---|
| <http://localhost:8081/admin> | Admin console (login `admin` / `admin`) |
| <http://localhost:9001/health/ready> | Readiness (management port; `"status": "UP"`) |
| <http://localhost:8081/realms/listings/account/> | User console (`alice` / `secret`) |
| <http://localhost:8081/realms/listings/.well-known/openid-configuration> | OIDC metadata |
| <http://localhost:8081/realms/listings/protocol/openid-connect/certs> | JWKS (public keys) |
| <http://localhost:8081/realms/listings/protocol/openid-connect/token> | Token endpoint |
| <http://localhost:8082/?pgsql=listings-postgres&username=listings&db=listings> | Adminer, the API database (TP1 stack; password `listings`) |

## 4) Roles and accounts

| Account | Realm role | Password |
|---|---|---|
| `admin` (master realm) | admin | `admin` |
| `alice` | `seller` | `secret` |
| `bob` | `seller` | `secret` |
| `carol` | (none) | `secret` |

Accounts / roles are created by `realm/realm.json`.

## 5) Bruno: one folder per step

Open the collection `bruno/` of this repo and select the environment
`local`. A test name is a rule of the step's *Expected behavior*.

| Step | Run first | Folder |
|---|---|---|
| 1 | — | `Step 1 - Stack and realm` |
| 2 | — | `Step 2 - Token and JWT` |
| 3a | — | the **TP1** collection (`../middleware-listings-tp/bruno/`), `Setup - accounts` then `Step 3 - Access rules`: still green with HTTP Basic |
| 3b | `Setup - tokens` | `Step 3b - Bearer validation` |
| 4 | `Setup - tokens` | `Step 4 - Roles from the token` |
| 5 | `Setup - tokens` | `Step 5 - Identity from the token`, then `TP1 replay - CRUD`, `TP1 replay - Access rules`, `TP1 replay - Versioning`; then §7 |
| 6 (bonus) | `Setup - tokens` | `Step 6 - 401 and 403 contracts (bonus)` |

- `Setup - tokens` gets an access token for alice, bob and carol (password
  grant, client `listings-api`, secret `listings-api-secret`). A token lives
  **5 minutes**: run the folder again when every request answers 401.
- The admin token of the master realm (Steps 1 and 3b) lives **60 seconds**:
  each folder that needs it gets a fresh one.
- The TP1 collection sends HTTP Basic: after Step 3b it no longer applies.
- In Step 3b, a write with alice's token and a **valid** body answers 500
  until Step 5: the folder sends `{}`, which stops at validation (422) after
  the security chain.

## 6) Read the JWT (no library)

The token is `header.payload.signature`, each part in base64url. The
post-response script of `Step 2 - Token and JWT` / `Token for alice` decodes
the header and the payload (`Buffer.from(…, "base64")`, a few lines) and
keeps the payload in the runtime variable `aliceClaims` (Bruno, *Variables*
view).

Claims that matter for the Spring Boot application (see `exercise.md`):

| claim | example value |
|---|---|
| `iss` | `http://localhost:8081/realms/listings` |
| `sub` | the Keycloak `uuid` of the user (stable, unique) |
| `aud` | `["listings-api", "account"]` (audience mapper in `realm.json`; `account` comes from the account console roles) |
| `azp` | `listings-api` |
| `preferred_username` | `alice` |
| `email` | `alice@listings.local` |
| `realm_access.roles` | `["seller"]` |
| `scope` | `profile email` |
| `acr` | `1` (level of authentication; `silver` after Step 8a) |

> `sub` is the stable key that replaces the TP1 `app_user` table — it is the
> value expected in `listing.owner_sub`.

> **Note:** the `scope` claim lists the standard OIDC scopes (profile, email,
> ...). The realm roles live in a separate `realm_access.roles` array — that
> is where `seller` is, not in the `scope`.

## 7) Step 5 — what Bruno does not show

After the folder `Step 5 - Identity from the token`:

- **Adminer** (<http://localhost:8082>), table `listing`, *Select data*: the
  row whose `id` is the runtime variable `listingId` has `owner_sub` = the
  runtime variable `aliceSub` (the `sub` returned by `whoami`), and `user_id`
  empty. The table `app_user` is still there, unused.
- The local identity code is gone:

```bash
grep -rnE "class User\b|UserRepository|UserService|PasswordEncoder" "$TP1_DIR/src/main/java" \
  || echo "ok: local identity removed"
```

## 8) Stop

```bash
# keep the data
docker compose down

# wipe everything (Postgres + Keycloak)
docker compose down -v
```

## 9) Reset the stack

```bash
docker compose down -v && docker compose up -d
```

The realm is re-imported on the first boot (`--import-realm`, `ignoreExisting`),
and the demo accounts return to their initial state.

## 10) Common issues

| Symptom | Cause | Fix |
|---|---|---|
| `keycloak` restarts | `keycloak-postgres` not ready | check `docker compose logs keycloak-postgres` |
| `carol` missing / an old realm | `Import skipped`: the realm already exists in the volume (import is `IGNORE_EXISTING`) | `docker compose down -v && docker compose up -d` (§9) |
| `401 invalid_client` | wrong `client_secret` | use `listings-api-secret` (environment `local` of the collection) |
| `sub` missing from token | `basic` scope missing | `basic` + `roles` are already in `realm.json` |
| `404` on `http://localhost:8081/health/ready` | health is served on the management port, not on the main port | use `http://localhost:9001/health/ready` |
| `401` with `The aud claim is not valid` | token without `aud: listings-api` | re-import the realm (`docker compose down -v && docker compose up -d`): the audience mapper is in `realm.json` |
| `403` for `alice` on every write | authorities mapped as `ROLE_seller` | map to upper case (`ROLE_SELLER`), exercise Step 4 |
| `401` on a public `GET` | the client sent an expired token | run `Setup - tokens` again, or send no token |
| every Bruno request answers `401` | the tokens of `Setup - tokens` expired (5 minutes) | run `Setup - tokens` again |
| `Invalid parameter: redirect_uri` (SPA) | SPA not served from `localhost:3000` / `:5500` | serve it from one of the allowed origins |
