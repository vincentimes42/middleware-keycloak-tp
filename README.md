# TP Keycloak — identity stack

Follow-up to the Spring Boot TP (TP1, `../middleware-listings-tp/`): we **replace
HTTP Basic authentication** with **Keycloak** / **OAuth2 / OIDC**.


The student modifies **the TP1 repo**, and the base compose (the API + its
Postgres) plus this folder provides the identity stack:

- `docker-compose.yml` — Keycloak + its Postgres, attached to the shared
  `middleware` network (defined in `../middleware-listings-tp/docker-compose.yml`)
- `realm/realm.json` — the realm, the clients, the accounts, the roles
- `spa/` (bonus) — a small SPA that consumes the TP1 API with a JWT
- [`exercise.md`](exercise.md) — the full statement (core 1·2·3a·3b·4·5 + bonus 6·7·8)
---

## Prerequisites

- Linux or WSL2, Bash terminal ([details](../middleware-listings-tp/README.md#operating-system-and-shell)).
- Docker + Docker Compose (see `docker compose version`)
- JDK 27 + Maven 3.9+ (already installed for TP1)
- Ports free on the host: `8081` (Keycloak), `9001` (Keycloak health / management),
  `8080` (the API, base — no change for this TP), `5435` (the API's Postgres,
  base), `5436` (Keycloak's Postgres, this file)

> **Tip:** use `http://localhost:8081` (not `http://127.0.0.1:8081`) for
> **Keycloak** URLs in every doc. Keycloak copies the request `Host` header
> into the token's `iss` claim. If you mix hosts, the `JwtDecoder` will
> reject the token (`issuer` mismatch), which is hard to debug.

## How the pieces fit (one shared network)

This TP is **two Docker Compose projects on ONE shared network** (`middleware`,
created by the base project in `../middleware-listings-tp/docker-compose.yml`):

| Project | Folder | Services | Host ports |
|---|---|---|---|
| base | `../middleware-listings-tp` | `listings-api`, `listings-postgres` | API `8080`, pg `5435` |
| this | `middleware-keycloak-tp` | `keycloak`, `keycloak-postgres` | Keycloak `8081` (+ `9001` health), pg `5436` |

Services find each other by **container name** over the shared network, never
by `localhost`. So the API reaches Keycloak as `keycloak:8080` (Keycloak's
*internal* port), and Prometheus in the other TP reaches the API as
`listings-api:8080`.

> **Why did Keycloak move to 8081?** Because the API stays on 8080 for every
> TP. Two services cannot publish the same host port, so the one that is
> "added on top" (Keycloak) takes 8081. The API never changes its port.

## Run

> **Two repos, two folders.** The TP1 repo (the Spring Boot app) and this
> Keycloak repo are **side by side** (any folder names). Set these once per
> terminal so the commands below do not need hard-coded paths:
>
> ```bash
> export TP1_DIR="/path/to/middleware-listings-tp" # the Spring Boot app repo
> export KC_DIR="/path/to/middleware-keycloak-tp"  # this Keycloak repo
> ```

### 0) Required base edit — `../middleware-listings-tp/docker-compose.yml`

The API keeps its port (8080). The only required edit is to tell it where
Keycloak's public keys are, so it can validate the JWTs. In the
`listings-api` service's `environment` block (the issuer can also go in
`application.yml` if you prefer):

```yaml
  listings-api:
    environment:
      # issuer = what a client sees (Host: localhost:8081); used to validate the JWT
      SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI: "http://localhost:8081/realms/listings"
      # JWKS = fetched from INSIDE the container -> use the network name `keycloak`
      SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_JWK_SET_URI: "http://keycloak:8080/realms/listings/protocol/openid-connect/certs"
```

> **Why two different hostnames:** `issuer-uri` is only a validation string
> (the browser sees Keycloak at `localhost:8081`), but the SDK still fetches
> the public keys from `{issuer}/protocol/openid-connect/certs`. From inside
> the API container `localhost` is the container itself, so that fetch must go
> through the network name `keycloak` (on its internal port 8080). If you do
> not split these, you get `issuer`/key-loading errors that look like a
> mismatch.

### 1) Start the base (the API + its Postgres)

```bash
cd "$TP1_DIR"
docker compose up -d
curl -fsS http://localhost:8080/actuator/health      # API on 8080
```

### 2) Start the identity stack (this folder)

```bash
cd "$KC_DIR"
docker compose up -d

docker compose ps        # keycloak + keycloak-postgres healthy
```

`healthy` for `keycloak` means *ready* (realm imported): the healthcheck calls
`/health/ready` on Keycloak's **management port** (container 9000, published on
host **9001**). From the host:

```bash
curl -fsS http://localhost:9001/health/ready      # {"status": "UP", ...}
```

The health endpoints are **not** on the main port: `http://localhost:8081/health/ready`
answers 404.

Endpoints on the host:

- Admin console: <http://localhost:8081/admin> (`admin` / `admin`)
- Health (management port): <http://localhost:9001/health/ready>
- `alice` user console: <http://localhost:8081/realms/listings/account/>
  (`alice` / `secret`)
- accounts (password `secret`): `alice`, `bob` (role `seller`), `carol` (no role)
- issuer of the `listings` realm: `http://localhost:8081/realms/listings`
  (this is the value of `SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI`)
- JWKS (public keys):
  <http://localhost:8081/realms/listings/protocol/openid-connect/certs>

The checks of each step are Bruno folders ("Verify with Bruno" below); the
folder of each step, the JWT claims and the Adminer checks are in
[`docs/verification.md`](docs/verification.md).

### 3) SPA (bonus, Step 7)

```bash
cd "$KC_DIR/spa"
python3 -m http.server 3000        # or any static file server
# open http://localhost:3000
```

The SPA imports `keycloak-js` 26.2.4 from a CDN (Keycloak 26 no longer serves
`/js/keycloak.js`) and calls the API at `http://localhost:8080` (see
`spa/js/config.js`). Serve it from `http://localhost:3000` or `:5500`: those
are the origins allowed by `realm.json`. The API needs CORS for that origin
(exercise Step 7).

## Verify with Bruno

The folder `bruno/` of this repo is a [Bruno](https://www.usebruno.com/)
collection: one folder per step (stack and realm, token and JWT, Bearer
validation, roles, identity from the token, Step 6 contracts), plus the TP1
checks replayed with Keycloak tokens. Install Bruno as in the TP1 README
("Verification tools"), then:

1. open the collection `bruno/` of this repo, select the environment `local`;
2. Steps 1 and 2: run their folder directly;
3. from Step 3b on, run the folder `Setup - tokens` first: it gets an access
   token for alice, bob, and carol (password grant, client `listings-api`).
   A token lives **5 minutes**: run it again when every request answers 401;
4. run the folder named in the `Verify` box: every test must be green.

The folder of each step: [`docs/verification.md` §5](docs/verification.md).

The TP1 collection (`../middleware-listings-tp/bruno/`) sends HTTP Basic: after Step 3b
it no longer applies. The database stays readable in Adminer
(<http://localhost:8082>, TP1 stack).

## Stop

```bash
cd "$KC_DIR"  && docker compose down          # wipe the identity stack + its Postgres
cd "$TP1_DIR" && docker compose down -v       # wipe the API + its Postgres (optional)
```

## Tree

```
middleware-keycloak-tp/
├── .gitignore
├── bruno/                    # Bruno collection: one folder per step + TP1 replay
├── docker-compose.yml        # keycloak(26.8) + keycloak-postgres(16) on the
│                             #   shared `middleware` network (host 8081 / 9001 / 5436)
├── realm/
│   └── realm.json            # realm "listings" — clients, users, roles, audience mapper
├── docs/
│   ├── primer.md             # Keycloak, OAuth2, OIDC, JWT, test strategy
│   └── verification.md       # start / stop, Bruno folder per step, claims, Adminer checks
├── realm-export/             # BONUS (Step 8b) — created by you: full realm export
│                             #   (kc.sh export, see exercise Appendix C); NOT under realm/
├── spa/                      # BONUS (Step 7) — keycloak-js + fetch
│   ├── index.html
│   ├── js/{config,auth,api,ui}.js
│   └── README-spa.md
├── README.md                 # this file
└── exercise.md               # the statement (core 1·2·3a·3b·4·5 + bonus 6·7·8)
```

## Useful links (project version)

- Keycloak 26.x — documentation: <https://www.keycloak.org/documentation>
- Keycloak — health checks (management port): <https://www.keycloak.org/server/health>
- Keycloak — Import & Export: <https://www.keycloak.org/misc/import-export>
- Spring Security 7.1 — OAuth2 Resource Server / JWT:
  <https://docs.spring.io/spring-security/reference/7.1/servlet/oauth2/resource-server/jwt.html>
- keycloak-js (JavaScript adapter): <https://www.keycloak.org/securing-apps/javascript-adapter>
- OIDC — Core: <https://openid.net/specs/openid-connect-core-1_0.html>

> TP rule: no `TODO`, no stub, no secret in production code.
> The passwords in `realm.json` (`secret`) are demos, not real secrets.
