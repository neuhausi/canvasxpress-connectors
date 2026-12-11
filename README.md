# canvasxpress-connectors

[![CI](https://github.com/neuhausi/canvasxpress-connectors/actions/workflows/ci.yml/badge.svg)](https://github.com/neuhausi/canvasxpress-connectors/actions/workflows/ci.yml)
[![security audit](https://github.com/neuhausi/canvasxpress-connectors/actions/workflows/audit.yml/badge.svg)](https://github.com/neuhausi/canvasxpress-connectors/actions/workflows/audit.yml)
[![PyPI](https://img.shields.io/pypi/v/canvasxpress-connectors?v=040)](https://pypi.org/project/canvasxpress-connectors/)
[![Python versions](https://img.shields.io/badge/python-3.9%2B-blue)](https://pypi.org/project/canvasxpress-connectors/)
[![License: MIT](https://img.shields.io/pypi/l/canvasxpress-connectors)](LICENSE)

Feed [CanvasXpress](https://www.canvasxpress.org/) from **authenticated** data sources —
databases and Google Sheets — by reshaping query results into CanvasXpress data objects
served from **your own origin**. The browser never holds a credential.

```
Browser (CanvasXpress)  ──►  your app (this package)  ──►  authenticated source
   no secrets                 auth + encrypted creds        DB / Google Sheets
```

![Example CanvasXpress bar chart rendered from data reshaped by canvasxpress-connectors](docs/screenshot.png)

## Install

```bash
pip install canvasxpress-connectors            # core only (needs just cryptography)
pip install "canvasxpress-connectors[sql]"     # + SQLAlchemy databases
pip install "canvasxpress-connectors[sheets]"  # + Google Sheets
pip install "canvasxpress-connectors[analytics]" # + Google Analytics 4 (GA4)
pip install "canvasxpress-connectors[salesforce]" # + Salesforce (SOQL)
pip install "canvasxpress-connectors[servicenow]" # + ServiceNow (Table API)
pip install "canvasxpress-connectors[pins]"       # + Posit pins boards (Connect / folder / URL)
pip install "canvasxpress-connectors[all]"     # everything incl. the web app
```

## The 3-second version

Any source returns `(header, rows)`; `rows_to_cx` turns that into a CanvasXpress object:

```python
from cx_connectors.sources import SqlSource
from cx_connectors.sources.base import to_cx

data = to_cx(SqlSource(
    "sqlite:///demo.db",
    'SELECT sample, GeneA, GeneB, category AS "Category" FROM expression',
))
# {"y": {"vars": ["GeneA","GeneB"], "smps": [...], "data": [...]}, "x": {"Category": [...]}}
```

Return `data` as JSON from an endpoint; the page does `new CanvasXpress("cx", data, {...})`.

## Architecture

| Layer | Module | Job |
|-------|--------|-----|
| Reshape | `cx_connectors.reshape` | rows → CanvasXpress `{y, x}` (core, no heavy deps) |
| Sources | `cx_connectors.sources` | `DataSource` protocol + `SqlSource`, `ParquetSource`, `GoogleSheetsSource`, `GoogleAnalyticsSource`, `SalesforceSource`, `ServiceNowSource`, `PinsBoardSource` |
| Live | `cx_connectors.sources` | `LiveSource` protocol (`poll()` → a `pushData` tick) + `SimulatedLiveSource`; streamed over SSE by `cx_connectors.web.sse` |
| Store | `cx_connectors.store` | users (PBKDF2) + per-user **encrypted** connection strings |
| Web | `cx_connectors.web` | `create_byo_app()` (databases + Salesforce/ServiceNow, login, live SSE streams: **`GET /api/streams`** lists them, **`GET /api/stream/<name>`** streams one; register your own with `live_streams=`) · `create_sheets_app()` (Google Sheets, OAuth) — mountable FastAPI apps |

Adding a request/response backend (BigQuery, a REST API, CSV) = one class with a `read()`
returning `(header, rows)`. Adding a **live** backend = one class with `interval` + `poll()`
returning a CanvasXpress tick (new samples); the SSE transport relays it to the browser's
`pushData(tick)`. Nothing else changes.

## Runnable demo — bring-your-own-database, with login

Each user logs in, registers **their own** database (connection string stored
encrypted), and charts **their own** data. Users are isolated by session.

```bash
pip install -e ".[all]"
export ENCRYPTION_KEY=$(python -c "from cx_connectors.store import generate_key;print(generate_key())")
export SESSION_SECRET=$(python -c "import secrets;print(secrets.token_urlsafe(32))")
python examples/seed_demo.py     # users alice & bob, each with their own SQLite DB
python examples/run_byo.py       # http://localhost:8100
```

Log in as `alice`/`alicepw` and `bob`/`bobpw` (incognito) — each sees only their own rows.

## Runnable demo — Google Sheets, per-user OAuth

Each user connects **their own** Google account; the app reads **their** private sheet.
The browser never sees a Google token or URL.

Prereqs: a Google OAuth **Web application** client (Cloud Console → Credentials) with
redirect URI `http://localhost:8080/oauth/callback`, and the **Google Sheets API** enabled.

```bash
pip install -e ".[all]"
export GOOGLE_CLIENT_ID=...  GOOGLE_CLIENT_SECRET=...
export OAUTH_REDIRECT_URI=http://localhost:8080/oauth/callback
export SESSION_SECRET=$(python -c "import secrets;print(secrets.token_urlsafe(32))")
export TOKEN_ENCRYPTION_KEY=$(python -c "from cx_connectors.store import generate_key;print(generate_key())")
export OAUTHLIB_INSECURE_TRANSPORT=1     # localhost http only; remove in production
python examples/run_sheets.py            # http://localhost:8080 → Connect Google Sheets
```

## Use it inside your own FastAPI

```python
from cx_connectors.web import create_byo_app, create_sheets_app
app = create_byo_app(https_only=True)      # database app: login + per-user DBs
# or
app = create_sheets_app(https_only=True)   # Google Sheets app: per-user OAuth
```

Or just the pieces — call `SqlSource` / `GoogleSheetsSource` + `rows_to_cx` from your
own handlers, and bring your own auth.

## Databases beyond SQLite

`SqlSource` is backend-agnostic — it has **no database-specific code**. Any database with a
SQLAlchemy dialect works by changing only the connection URL; add the driver and go. Each
database has a convenience extra (`pip install "canvasxpress-connectors[<name>]"`) that pulls
SQLAlchemy plus the right DBAPI driver:

| Database | Extra | Driver | Connection URL |
|----------|-------|--------|----------------|
| PostgreSQL | `[postgres]` | `psycopg` | `postgresql+psycopg://user:pw@host/db` |
| MySQL | `[mysql]` | `PyMySQL` | `mysql+pymysql://user:pw@host/db` |
| MS SQL Server | `[mssql]` | `pyodbc` | `mssql+pyodbc://user:pw@host/db?driver=ODBC+Driver+18+for+SQL+Server` |
| Oracle | `[oracle]` | `oracledb` | `oracle+oracledb://user:pw@host:1521/?service_name=ORCLPDB1` |
| Teradata | `[teradata]` | `teradatasqlalchemy` | `teradatasql://user:pw@host` |
| Snowflake | `[snowflake]` | `snowflake-sqlalchemy` | `snowflake://user:pw@account/db/schema?warehouse=wh&role=r` |
| Google BigQuery | `[bigquery]` | `sqlalchemy-bigquery` | `bigquery://<project>/<dataset>` (auth out-of-band, see below) |
| Amazon Redshift | `[redshift]` | `redshift-connector` | `redshift+redshift_connector://user:pw@host:5439/db` |
| Azure Synapse | `[mssql]` | `pyodbc` | `mssql+pyodbc://user:pw@host:1433/db?driver=ODBC+Driver+18+for+SQL+Server` |
| Databricks | `[databricks]` | `databricks-sql-connector` | `databricks://token:<PAT>@<host>?http_path=/sql/1.0/warehouses/<id>&catalog=<c>&schema=<s>` |
| DuckDB (Parquet / CSV / Arrow files) | `[duckdb]` | `duckdb-engine` | `duckdb:///:memory:` (query files with `read_parquet('…')`) or `duckdb:///path/to/file.duckdb` |

The read-only `SELECT` guard and `:name` bind-parameter forwarding work identically across all
of them, since they operate on the SQL string, not the backend. A few backend notes:

- **MS SQL Server / Azure Synapse** also need Microsoft's native **ODBC Driver 18** installed on
  the host (the `pyodbc` package is only the Python binding). Synapse is SQL Server-wire-compatible,
  so it reuses the `[mssql]` extra and the `mssql+pyodbc://` URL — point it at the dedicated SQL
  pool endpoint. `pymssql` is an alternative that bundles its own driver:
  `pip install pymssql` → `mssql+pymssql://user:pw@host/db`.
- **Teradata**'s dialect (`teradatasqlalchemy`) is maintained by Teradata; pin/verify it against
  your SQLAlchemy version. A quick connection test before relying on it is worthwhile.
- **Google BigQuery** does not authenticate through the URL — it uses a service-account JSON or
  Application Default Credentials from the environment (e.g. `GOOGLE_APPLICATION_CREDENTIALS=/path/sa.json`),
  so the URL is just `bigquery://<project>` or `bigquery://<project>/<dataset>`. Give the service
  account read-only (`roles/bigquery.dataViewer` + `bigquery.jobUser`) access.
- **Amazon Redshift** is Postgres-wire-compatible: `redshift+redshift_connector://` uses Amazon's
  driver (recommended, supports IAM auth), but `postgresql+psycopg://…:5439/db` also works if you
  prefer the plain Postgres driver.

### DuckDB — Parquet files at interactive speed (no database server)

DuckDB is an in-process engine, so `pip install "canvasxpress-connectors[duckdb]"` is the whole
setup: no server, no credentials. Point a `SELECT` at a Parquet file with `read_parquet()` and
DuckDB pushes the `WHERE` and the column list **into the file scan** — it reads only the row groups
and columns the query needs, so the table is never loaded:

```python
from cx_connectors.sources import SqlSource
from cx_connectors.sources.base import to_cx

data = to_cx(SqlSource(
    "duckdb:///:memory:",
    """SELECT sample, avg(expr) AS mean_expr, avg(logfc) AS mean_logfc
         FROM read_parquet('/srv/data/expression.parquet')
        WHERE gene = :gene AND (:tissue IS NULL OR tissue = :tissue)
        GROUP BY sample ORDER BY sample""",
    {"gene": "TP53", "tissue": None},
))
```

Measured on a 10,000,000-row / 181 MB Parquet file (Mac Studio, DuckDB 1.5): the query above
returns in **18–48 ms**, and a 5,000-row range filter (`WHERE expr BETWEEN :lo AND :hi`) in
**29 ms**. Registered through the web app, the `:gene` / `:tissue` binds become live dashboard
controls exactly like any other parameterized query (see below) — a 10M-row source that filters
interactively without a warehouse. `read_parquet` also takes globs (`'data/*.parquet'`), HTTP(S)
and S3 URLs (`INSTALL httpfs` on first use), and `read_csv_auto(...)` covers CSV. The read-only guard
applies unchanged: it is still a single `SELECT`.

**`ParquetSource` — just a path.** When the query is "read this Parquet file", you do not have to
write the `duckdb:///` URL or the `read_parquet()` SELECT by hand. `ParquetSource` builds both for
you and **is** a `SqlSource` (so `to_cx`, pushdown, join and `/api/columns` all work on it):

```python
from cx_connectors.sources import ParquetSource
from cx_connectors.sources.base import to_cx

to_cx(ParquetSource("expression.parquet"))                 # local file
to_cx(ParquetSource("https://host/data.parquet"))          # public HTTPS (httpfs auto-loads)
to_cx(ParquetSource("s3://bucket/orders/*.parquet",        # private S3 (glob) — credentials
      s3={"region": "us-east-1",                            # ride the connection URL, so the
          "access_key_id": "…", "secret_access_key": "…"})) # bare-engine pushdown/join inherit them
```

Local files and remote `s3://` / `https://` objects are supported; the `[duckdb]` extra is required.
Registered through the web app (`kind:"parquet"`), a Parquet source is **stored as a plain `sql`
source**, so pushdown, join, `/api/columns` and `/api/data` serve it with no special handling. See
`examples/parquet/` for a runnable app.

### Databricks

Databricks SQL Warehouses (and clusters) speak SQL through the
[`databricks-sql-connector`](https://pypi.org/project/databricks-sql-connector/) SQLAlchemy
dialect, so `SqlSource` reaches them with **no new code** — only the connection URL changes:

```python
import os
from cx_connectors.sources import SqlSource
from cx_connectors.sources.base import to_cx

CONN_URL = (
    "databricks://token:" + os.environ["DATABRICKS_TOKEN"] + "@"
    + os.environ["DATABRICKS_HOST"]                       # dbc-xxxx.cloud.databricks.com
    + "?http_path=" + os.environ["DATABRICKS_HTTP_PATH"]  # /sql/1.0/warehouses/<id>
    + "&catalog=main&schema=default"
)
data = to_cx(SqlSource(
    CONN_URL,
    "SELECT sample, geneA, geneB, category FROM expression "
    "WHERE (:cohort IS NULL OR cohort = :cohort) ORDER BY sample",
))
```

The read-only `SELECT` guard, `:name` bind-parameter forwarding, and everything downstream
work unchanged. Use a Databricks **personal access token** (or an OAuth M2M token) scoped to a
least-privilege user with read-only access to the warehouse. A runnable end-to-end example is
in [`examples/databricks/`](examples/databricks/).

#### Sign in as the viewer (Posit Connect OAuth)

When the web app is deployed to **Posit Connect**, a Databricks source can sign in **as the
signed-in viewer** instead of storing any credential — each viewer reads Databricks as
themselves, and the source stores no token at all. It opts in with the username
`posit-connect` and **no password**:

```
databricks://posit-connect@dbc-1234.cloud.databricks.com?http_path=/sql/1.0/warehouses/<id>&catalog=main&schema=default
```

Register it exactly like any other SQL source (same URL field, same read-only `SELECT`).
On every request the app exchanges the viewer's `Posit-Connect-User-Session-Token` header
for *that viewer's* Databricks access token (via [`posit-sdk`](https://pypi.org/project/posit-sdk/),
the optional `[posit-connect]` extra) and connects with it — a fresh token per request,
never stored, logged or cached. Normal `databricks://token:<PAT>@...` sources keep working
unchanged.

**Setup.** A Connect admin creates a Databricks **OAuth integration of the *Viewer* type**,
and the content owner attaches it in the deployed content's **Access** panel. If more than
one OAuth integration is attached, set `CXC_CONNECT_OAUTH_AUDIENCE` to the Databricks
integration's GUID so the exchange targets the right one. Install the extra with
`pip install 'canvasxpress-connectors[web,sql,posit-connect]'`.

**Limitation.** A viewer-OAuth source only works for a signed-in viewer visiting the content
on Connect. It has no credential of its own, so it cannot be read outside Connect or on a
**scheduled dataset refresh** (no viewer → a clear 403); use a PAT source for scheduled data.

## Non-SQL sources (REST / SaaS APIs)

Not every source is a database. SaaS APIs (Google Analytics, Salesforce, ServiceNow, …) and
object stores like Posit **pins** boards have
**no SQLAlchemy dialect**, so `SqlSource` can't reach them — but the `DataSource` seam is exactly
for this: a source's only job is to return `(header, rows)`, so each API is one small class and
nothing downstream changes. Google Analytics 4, Salesforce, and ServiceNow ship built-in.

### Google Analytics 4 (GA4)

`GoogleAnalyticsSource` runs a GA4 **Data API** `runReport` (dimensions + metrics over a date
range) and reshapes it: the **first dimension** becomes the sample axis, **metrics** become
numeric variables, and any **further dimensions** become per-sample annotations.

```bash
pip install "canvasxpress-connectors[analytics]"
```

```python
from google.oauth2 import service_account
from cx_connectors.sources import GoogleAnalyticsSource
from cx_connectors.sources.base import to_cx

creds = service_account.Credentials.from_service_account_file(
    "sa.json", scopes=["https://www.googleapis.com/auth/analytics.readonly"])

data = to_cx(GoogleAnalyticsSource(
    credentials=creds,
    property_id="123456789",                 # GA4 property id (digits only)
    dimensions=["date", "sessionDefaultChannelGroup"],
    metrics=["activeUsers", "sessions"],
    start_date="28daysAgo", end_date="today",
))
# y.smps = dates · y.vars = [activeUsers, sessions] · x.sessionDefaultChannelGroup = channel per row
```

Auth is **out-of-band**, like BigQuery: a service-account JSON (share the GA4 property with the
service account's email, Viewer) or user OAuth — the credential never touches the URL or the
browser. GA4 reports are inherently read-only, so there is no SELECT guard to mirror; the caller
picks the dimensions/metrics server-side.

### Salesforce (SOQL)

`SalesforceSource` runs a **SOQL** query and reshapes the records: the first selected field is
the sample axis, numeric fields become variables, text fields become annotations. Column order
follows the `SELECT` list, and relationship fields (`Account.Name`) are read from the nested
record. A read-only guard rejects anything that isn't a `SELECT` (mirroring `SqlSource`).

```bash
pip install "canvasxpress-connectors[salesforce]"
```

```python
import os
from cx_connectors.sources import SalesforceSource
from cx_connectors.sources.base import to_cx

data = to_cx(SalesforceSource(
    "SELECT Name, Amount, StageName, Account.Name FROM Opportunity WHERE IsClosed = true",
    username="integration@acme.com",
    password=os.environ["SF_PASSWORD"],          # keep secrets out of code and specs
    security_token=os.environ["SF_TOKEN"],
    domain="acme.my",                            # see "Building the domain" below
))
# or session-based auth: SalesforceSource(soql, session_id="…", instance_url="https://…")
```

Use a least-privilege Salesforce **integration user** with read-only object/field permissions.
`query_all` follows the API's paging cursors, so large result sets come back complete.

#### Recommended: sign in with an OAuth app (no password, no token)

The server signs in as an integration with the OAuth 2.0 **client credentials** flow. Nothing a
user types contains a credential: the app's My Domain, consumer key and consumer secret live only
in the server's environment, and a registered source just *names* the app.

1. **In Salesforce, create an app for the integration** (an External Client App; older orgs use a
   Connected App). Enable OAuth with the `api` scope and **Enable Client Credentials Flow**; if
   the form asks for a callback URL, any HTTPS URL will do because this flow never redirects. In
   the app's policies set **Run As** to a dedicated integration user: every query runs with that
   user's permissions. Copy the **Consumer Key** and **Consumer Secret** (Salesforce asks you to
   verify your identity first). The flow works only against your My Domain host, not
   `login.salesforce.com` or `test.salesforce.com` (see [Building the domain](#building-the-domain)).
2. **Define the app in the server's environment**, one JSON entry per app:

   ```bash
   export CXC_SALESFORCE_APPS='{
     "default": {"domain": "acme.my", "client_id": "<consumer key>", "client_secret": "<consumer secret>",
                 "users": ["alice", "bob"]}
   }'
   ```

   `users` lists who may use the app; `"*"` allows everyone who can sign in, and leaving it out
   allows nobody. Keep the value in your secrets manager or a protected `.env`. It is read on every
   request, so rotating the secret or editing `users` takes effect without touching any source.
3. **Register a source that names the app.** Send `{"name": …, "kind": "salesforce", "soql": …,
   "oauth_app": "default"}` (or pick the app in the web form's *OAuth app* list).
   `GET /api/salesforce/apps` returns the app names the signed-in user may use, never a domain,
   key or secret.

What this protects:

- The stored source holds only the app name, so no credential reaches the database, an API
  response or a dashboard spec.
- A user cannot choose a domain or a secret, so a registered source cannot make the server send a
  secret anywhere else.
- The `users` list is re-checked on every read, scheduled dashboard refreshes included, so
  removing a user stops their sources at once.
- Access tokens are short-lived, kept in memory for about ten minutes, and never stored. If
  Salesforce reports an expired session the token is replaced and the query retried once.

Everyone allowed to use an app can read whatever its Run As user can, so give different audiences
different apps and integration users. To refuse stored username/password/token logins on a server
altogether, set `CXC_SALESFORCE_PASSWORD_AUTH=off`.

#### Username, password and token (the older login)

Salesforce is retiring the SOAP `login()` call this uses (see Troubleshooting), so prefer the OAuth
app above for anything long-lived.

| Value | Where it comes from |
|---|---|
| `username` | The user's login name (Setup → Users). It is often *not* the person's email address. |
| `password` | The user's Salesforce password. |
| `security_token` | Emailed when you use **Reset My Security Token** (avatar → Settings → My Personal Information). Case-sensitive; the connector appends it to the password for you. |
| `domain` | Your org's My Domain name, built as described next. |
| `soql` | A `SELECT` query (read-only; anything else is rejected). |

#### Building the domain

Sign in to the org and look at the browser address bar. Take the host, drop the trailing
`.salesforce.com` (or `.salesforce-setup.com` on Lightning Setup pages), and pass the rest as
`domain`:

| Org type | Host in the browser | `domain` |
|---|---|---|
| Production | `acme.my.salesforce.com` | `acme.my` |
| Developer Edition | `acme-dev-ed.develop.my.salesforce.com` | `acme-dev-ed.develop.my` |
| Sandbox | `acme--uat.sandbox.my.salesforce.com` | `acme--uat.sandbox.my` |
| Generic login endpoint | `login.salesforce.com` | `login` (`test` for a sandbox) |

Prefer your org's My Domain name over `login`. Copy it character by character: a name that does
not exist is **not** reported as a bad host. Salesforce answers it with an HTML "Stay Tuned / We are setting things up" page (HTTP
420), which looks like an org that is still provisioning but is really a typo. A quick check
that the host is real:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://acme.my.salesforce.com/services/data/   # 200
```

#### One-time Salesforce setup (username/password login only)

Salesforce turns SOAP `login()`, which the username/password login uses, off by default in new
orgs. The OAuth app above does not need any of these steps.

1. **Enable it:** Setup → User Interface → **Enable SOAP API login()**. It cannot be switched
   back off from that page.
2. **Grant the user the "Use Any API Auth" permission:** Setup → Permission Sets → New → System
   Permissions → check **Use Any API Auth** → Save → Manage Assignments → assign the integration
   user. Without it the login fails with *SOAP Login requires the Use Any API Auth user
   permission*.
3. **Mind the security token.** Changing the password issues a new token and the old one stops
   working, so reset the token *after* the last password change and use the newest one. Salesforce
   does not ask for a token from an IP range listed under Setup → Network Access, so you can trust
   your server's address instead and leave `security_token` empty.

#### Registering it as a source (web app and dashboards)

Sign in to the app (`POST /auth/login`), then register the source. With an OAuth app the body
carries only its name (nothing to store or encrypt):

```bash
curl -b cookies.txt -H 'Content-Type: application/json' -X POST https://your-host/connectors/api/sources -d '{
  "name": "salesforce-opps",
  "kind": "salesforce",
  "soql": "SELECT Name, StageName, Amount, CloseDate, Account.Name FROM Opportunity",
  "oauth_app": "default"
}'
```

With the older username/password login the credentials are stored **encrypted**
(`ENCRYPTION_KEY`) and are private to the user who registered the source:

```bash
curl -b cookies.txt -H 'Content-Type: application/json' -X POST https://your-host/connectors/api/sources -d '{
  "name": "salesforce-opps",
  "kind": "salesforce",
  "soql": "SELECT Name, StageName, Amount, CloseDate, Account.Name FROM Opportunity",
  "auth": {"username": "integration@acme.com", "password": "…",
           "security_token": "…", "domain": "acme.my"}
}'
curl -b cookies.txt 'https://your-host/connectors/api/data?source=salesforce-opps'
```

A dashboard panel then reads it live with the same name:
`{"kind": "connector", "url": "/connectors/api/data?source=salesforce-opps"}`. The source must be
registered by the same user who is signed in to the dashboards app.

#### How records become chart data

The first selected field becomes the sample axis, numeric fields become variables
(`y.vars`), and text and date fields become annotations (`x`). For the query above that gives
`y.vars = ["Amount"]` and annotations `StageName`, `CloseDate` and `Account.Name`. Roll up in
the chart rather than in SOQL, for example a Bar with `groupingFactors: ["StageName"]` and
`summaryType: "sum"`. The whole result set is returned (`query_all` pages through it, and the
`CX_MAX_ROWS` cap that guards SQL queries does not apply), so keep the query selective with a
`WHERE` clause or a `LIMIT`.

**Aggregate queries are not supported.** `SUM()`, `COUNT()` and other aggregate columns are
silently dropped from the result, so select the record fields and aggregate in the chart.

#### Troubleshooting

When a login fails, Salesforce reports a generic `INVALID_LOGIN`. The real reason is in
**Setup → Login History** (the Status column on the row for your attempt):

| Status in Login History | Meaning and fix |
|---|---|
| Failed: SOAP Login Disabled | SOAP `login()` is off. Do setup step 1. |
| Failed: SOAP Login requires the Use Any API Auth user permission | Do setup step 2. |
| Invalid Password | The password and token do not match as a pair. Redo step 3. |
| Password Lockout | Too many failures. Wait about 15 minutes. |

For an OAuth app, the error text comes straight back to the caller:

| Message | Meaning and fix |
|---|---|
| `…token request failed: client identifier invalid` | The consumer key is wrong. Re-copy it from the Salesforce app. |
| `…token request failed: HTTP 420 (the My Domain name … may not exist …)` | The `domain` in `CXC_SALESFORCE_APPS` is mistyped. |
| `Salesforce OAuth app '…' is not available to this user` (HTTP 403) | The app name is wrong or the user is not in its `users` list. The two look identical on purpose. |
| `CXC_SALESFORCE_APPS is not valid JSON` (HTTP 500) | Fix the server's environment value. |

If the token request succeeds but the query fails, the Run As user lacks access to the object or
field: grant it on that user's profile or permission set.

Other things to know:

- **`ModuleNotFoundError: simple_salesforce`:** install the extra in the *same* virtualenv that
  runs the app (`pip install "canvasxpress-connectors[salesforce]"`).
- **Auto-refresh retries a bad login.** A dashboard source with a refresh interval re-runs the
  query, and so retries the stored login, every interval. After a credential change, fix or remove
  the source promptly so failed logins do not pile up into a lockout.
- **SOAP `login()` is being retired** by Salesforce in the Summer '27 release (see the
  [`login()` reference](https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_login.htm)).
  The `session_id` + `instance_url` form accepts a session you obtain another way, such as OAuth.

### ServiceNow (Table API)

`ServiceNowSource` reads a table through the REST **Table API** (`GET /api/now/table/<table>`)
with an encoded `sysparm_query`. It only ever issues `GET`, so it is read-only by construction.
Reference/choice fields (returned as `{display_value, value}`) are flattened to their display
value.

```bash
pip install "canvasxpress-connectors[servicenow]"
```

```python
from cx_connectors.sources import ServiceNowSource
from cx_connectors.sources.base import to_cx

data = to_cx(ServiceNowSource(
    instance="acme",                     # acme.service-now.com
    table="incident",
    query="active=true^priority=1",      # encoded ServiceNow query
    fields=["number", "priority", "category"],   # also fixes column order
    limit=1000,
    username="integration", password="…",        # basic auth; use an integration user
))
```

Give the ServiceNow user a least-privilege read-only role (ACLs still apply per row/field).

**OAuth 2.0** instead of basic auth: mint a short-lived bearer token and pass it as `oauth_token`.
Store the long-lived refresh token / password (encrypted), not the access token — mint one per read.

```python
from cx_connectors.sources.servicenow import servicenow_oauth_token

token = servicenow_oauth_token(
    "acme", client_id="…", client_secret="…",
    username="integration", password="…",   # password grant
    # or: refresh_token="…"                  # refresh_token grant
)
data = to_cx(ServiceNowSource(instance="acme", table="incident",
                              fields=["number", "priority"], oauth_token=token))
```

### Posit pins boards

`PinsBoardSource` reads a pinned dataset from a [**pins**](https://posit-dev.github.io/pins-python/)
board — the boards an analyst publishes to with `pin_write()`. A pin written from **R or Python**
reads the same here (the Python `pins` package is cross-compatible), so a shared board becomes a
live dashboard source with no export step. Four backends, matching the `pins` constructors:

```bash
pip install "canvasxpress-connectors[pins]"      # Connect / folder / URL boards
pip install "canvasxpress-connectors[pins-s3]"   # + board_s3 (AWS creds in the source config)
```

```python
from cx_connectors.sources import PinsBoardSource
from cx_connectors.sources.base import to_cx

# Posit Connect — server_url + api_key are BOTH required (no CONNECT_SERVER/CONNECT_API_KEY fallback)
data = to_cx(PinsBoardSource("connect", "hadley/sales-summary",
                             {"server_url": "https://connect.example.com", "api_key": "…"}))

# Local / mounted folder — only under a CXC_PINS_FOLDER_ROOTS allowlisted root (see below)
data = to_cx(PinsBoardSource("folder", "mtcars_data", {"path": "/srv/pins/my-pins"}))

# S3 bucket (region + any storage option; needs config credentials unless the operator opts in)
data = to_cx(PinsBoardSource("s3", "model-metrics",
                             {"path": "my-bucket", "region": "us-east-1",
                              "key": "AKIA…", "secret": "…"}))

# Read-only board over HTTP(S): board root + the pin's versioned sub-path
data = to_cx(PinsBoardSource("url", "penguins",
                             {"url": "https://user.github.io/pins-board/",
                              "path": "penguins/20240101T000000Z-abcd/"}))
```

Only a **data-frame** pin can become a chart; a model/plot/scalar pin raises a clear error. A pin
written `type="rds"` is R-native and not readable by Python `pins` — use `type="csv"`/`"arrow"`/
`"parquet"` for cross-language boards. Credentials in the config are held server-side and stored
encrypted, exactly like a connection string.

**Server credentials are never borrowed for a user-registered source.** A user registering a
source must not be able to read whatever the *server process* can reach, so each backend is
locked down (enforced at both registration and read time, so a source stored before this policy
cannot keep using server credentials):

| Setting | Default | Effect |
| --- | --- | --- |
| *(none)* — `connect` board | — | `server_url` **and** `api_key` are required; the server's `CONNECT_SERVER` / `CONNECT_API_KEY` environment is never used as a fallback (on Posit Connect it carries the content owner's identity). |
| `CXC_PINS_FOLDER_ROOTS` | unset ⇒ **folder boards disabled** | `os.pathsep`-separated allowlist of roots (e.g. `/srv/pins:/data/pins`). A folder board's `path` is resolved with `realpath` and must sit inside an allowed root — which also blocks `..` and symlink escapes. |
| `CXC_PINS_S3_SERVER_CREDENTIALS` | `off` | When `on`, an `s3` board with no credentials in its config may use the server's ambient AWS credentials. Off ⇒ the config must carry its own credentials. |

For a **live dashboard** built on this source, see the **Pins Board (live connector)** example in
[canvasxpress-dashboards](https://github.com/neuhausi/canvasxpress-dashboards) and its
[`docs/pins-connector.md`](https://github.com/neuhausi/canvasxpress-dashboards/blob/main/docs/pins-connector.md):
a pin bound to a dashboard panel, read live through this connector.

### Registering SaaS sources through the web app

The BYO web app (`create_byo_app` / the `/connectors` demo) registers these too, not just
databases. The **Type** selector on the register-source form switches between *SQL database*,
*Salesforce (SOQL)*, *ServiceNow (Table API)*, and *Pins board*; ServiceNow offers **Basic** or
**OAuth 2.0** auth; Salesforce offers an **OAuth app** (the default: pick one the server operator
defined, so no password is entered) or **Username, password and token**. Credentials are stored **encrypted** exactly like a connection string — for
ServiceNow OAuth, the refresh/password credentials are stored and a bearer token is minted per
request. The `POST /api/sources` body carries `kind` (`"salesforce"`/`"servicenow"`/`"pins"`) plus
its config (an `auth` object, or for pins a `board_type` + `pin` + `config`); `GET /api/data?source=<name>`
then runs the SOQL query / Table API read / pin read and reshapes it.

### Showing a stored source without showing its secrets

A host that offers an *edit* form for a source (the dashboards Builder does) should never send
the stored password back to the browser. Two helpers make that safe:

```python
from cx_connectors.connmask import mask_conn_url, unmask_conn_url
from cx_connectors.kinds import connector_type

stored = "databricks://token:dapi123@dbc-1.cloud.databricks.com?http_path=/sql/1.0/warehouses/abc"
shown = mask_conn_url(stored)
# 'databricks://token:********@dbc-1.cloud.databricks.com?http_path=/sql/1.0/warehouses/abc'
unmask_conn_url(shown, stored) == stored            # True: the form was saved untouched
connector_type("sql", stored)                       # 'databricks'
```

- `mask_conn_url` hides the password in `user:password@host`, any query parameter whose name
  contains `pass`, `secret` or `token` (or ends in `key`), and a `PWD=` / `Password=` setting inside
  an ODBC connect string. Hosts, paths, user names and the other parameters stay readable.
- `unmask_conn_url(url, stored_url)` puts the stored secrets back for a URL that still carries
  `********`. It does so **only while the scheme, host and port are unchanged**; pointing a source
  at a new server means typing the password again, so a stored password can never be redirected.
- In the web app, registering a SQL source with `********` in `conn_url` restores the password from
  the source of the same name, or from the one named in `secret_from` (to reuse another of the
  user's own connections). It is always one of that user's own sources, never anyone else's.
- `connector_type(kind, conn_url)` names a source: `salesforce`, `servicenow`, `pins`, `packed`,
  `databricks`, `databricks-viewer` (no credential stored), or the database dialect
  (`postgresql`, `mysql`, `snowflake`, …).

The dashboards server applies the same masking to its `GET /api/connectors/source` read-back, and
masks the secret fields of Salesforce, ServiceNow and pins sources. For the user-facing guides see
[Connecting your data](https://github.com/neuhausi/canvasxpress-dashboards/blob/main/docs/connecting-your-data.md).

## Parameterized queries (live-data controls)

A source's SQL can declare `:name` bind parameters, and `GET /api/data?source=…&name=…`
forwards matching request params into them — **only** the params the query declares,
always as **bound** parameters (never string-interpolated), so the browser can supply
values but never alter the query shape. An unknown/extra request key is ignored; a
declared param absent from the request is bound as `NULL`, so the `(:name IS NULL OR …)`
idiom lets a control "widen" back to everything.

```python
store.save_source(
    "alice", "sales",
    "sqlite:///file:/srv/data/sales.sqlite?mode=ro&uri=true",
    'SELECT sample, revenue FROM sales '
    'WHERE (:region IS NULL OR region = :region) '
    '  AND (:q IS NULL OR product LIKE :q) '
    'ORDER BY sample',
)
```

Then `/api/data?source=sales&region=EMEA` binds `region="EMEA"`, `q=NULL`. This is what a
[canvasxpress-dashboards](https://github.com/neuhausi/canvasxpress-dashboards) `mode:"param"`
control drives: a source `"query": { "region": "$region", "q": "$q" }` maps the dashboard
parameters onto these bind names. For a `LIKE` search, wrap the value with `%` in SQL —
`'%' || :q || '%'` — rather than in the browser.

To register many sources for a deployment at once (instead of the `/connectors` UI), use
[`examples/_tools/register_sources.py`](examples/_tools/register_sources.py) with a JSON
config (`examples/_tools/sources.example.json`) — the DB files stay on the server; only the
encrypted URL + SQL are stored, and it prints each source's declared bind params.

## Pushdown queries: aggregate, filter and join in the database

A dashboard over a large table should not fetch the table. A request to a SQL source can
carry a declarative **pushdown query** in the `_q` parameter (JSON). The connector
compiles it around the owner's `SELECT`, used as a subquery. The database then filters,
groups, sorts and limits, and only the result travels:

```text
GET /api/data?source=orders&_q={"groupBy":["region"],
    "measures":[{"fn":"sum","column":"amount"},{"fn":"count"}],
    "where":[{"column":"status","op":"in","value":["won","open"]}],
    "orderBy":[{"column":"sum_amount","desc":true}],"limit":100}
```

```sql
SELECT region, sum(amount) AS sum_amount, count(*) AS count
  FROM (<the source's SELECT>) AS cxq
 WHERE status IN (?, ?) GROUP BY region ORDER BY sum_amount DESC LIMIT 101
```

**Parts of a query:**

| Key | Takes |
|---|---|
| `groupBy` | Column names. Each result row's id joins the group values (`EMEA · 2026-01`), and every group column stays a column. |
| `measures` | `{fn, column?, as?}`, where `fn` is `count`, `count_distinct`, `sum`, `avg` (or `mean`), `min` or `max`. The default output name is `fn_column` (`count` for `count(*)`). With no `groupBy`, one row of totals labelled `all`. |
| `where` | `{column, op, value}`, where `op` is `=`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `not_in`, `between` (`[low, high]`), `is_null` or `not_null`. |
| `columns` | Rows mode: return only these columns, filtered, sorted and capped. |
| `orderBy` | Output names, or `{column, desc}`. |
| `limit` | 1 to 1,000,000. |

**The response:**

- **Row cap.** Results are capped at `CX_MAX_ROWS` (default 100,000). The
  `X-Cx-Truncated: 1` header says rows were cut, and `X-Cx-Rows` gives the count.
- **Empty results.** A filter that matches nothing returns an empty data object, not
  an error.

**Safety.** Nothing from the request becomes SQL text:

- Column names must be columns of the source's own query (read from the database) and
  are quoted by the dialect.
- Functions and operators come from fixed lists.
- Every value is a bound parameter.
- The source's own `:name` parameters are still forwarded as bound parameters.

**Columns.** `GET /api/columns?source=…` lists a source's columns, each with a sampled
type (`number` or `text`), for building pushdown queries.

**Joins in the database.** `GET /api/join?left=…&right=…&on=…&how=…` joins two of a
user's SQL sources in their database, as one SQL `JOIN`. This needs both sources on
the same connection (otherwise `400`: join them in the browser).

- **Keys:** `on` is a column on both sides, `{"left": …, "right": …}`, or a list of
  those. `smps` means each side's first column. `how` is `inner`, `left`, `right` or
  `outer`.
- **Output:** the left's columns, then the right's non-key columns. A clashing right
  column gets the suffix `.<right_name>`, which matches the canvasxpress-dashboards
  `kind:"join"`.
- **Aggregating:** a `_q` pushdown query is run over the joined rows.

**Scale.** With DuckDB over Parquet (see above), a grouped, filtered query over a
2,000,000-row file returns in about 0.3 s, and 50 rows travel.

In [canvasxpress-dashboards](https://github.com/neuhausi/canvasxpress-dashboards):

- A connector source's `pushdown` block becomes `_q`.
- Its Filters panel sends selections as `where` clauses and re-queries.
- A `kind:"join"` with `pushdown` uses `/api/join`.

## Packed-matrix sources (CCLE / TCGA expression)

Some reference databases store an expression / copy-number matrix in a **packed** form
for fast single-gene retrieval — one row per gene holding a JSON array of its values
across all samples, plus a shared `json` template table carrying the sample axis +
annotations once. A plain `SELECT` can't reassemble that, so a **`packed`** source does:
it loads the template, fetches the requested genes' arrays, and appends each as a
`vars`/`data` row, yielding a CanvasXpress object for a boxplot / violin / heatmap.

Register one with `kind="packed"` and a config (the gene list comes from a request param
named by `gene_param`, comma-separated), then the source drives a gene-search dashboard
control live:

```python
store.save_source(
    "alice", "ccle-rna-expression",
    "sqlite:///file:/srv/cxd-data/ccle.sqlite?mode=ro&uri=true",
    "",                                   # no SQL for a packed source
    kind="packed",
    config={"table": "rnaseq", "value_col": "log2tpm", "template_key": "rna1",
            "gene_param": "genes"},
)
# GET /api/data?source=ccle-rna-expression&genes=TP53,KRAS
```

Table/column identifiers come from this server-side config (validated as SQL identifiers);
gene values are always bound parameters.

The packed encoding is configurable, so the one source type covers CCLE/TCGA **and** GTEx:
- `value_encoding`: `"json"` (a JSON array, CCLE/TCGA) or `"delimited"` with `value_sep`
  (GTEx stores tpm as a `;`-separated string).
- template location: `template_col` (default `str`) and `template_key` — set
  `template_key` to `null` when the template table holds a single row (GTEx's
  `json.samples`), otherwise it's looked up by `template_key_col` (default `key`).

```python
# GTEx: ;-separated tpm, single-row template in json.samples
config={"table": "expression", "value_col": "tpm", "name_col": "geneName",
        "template_key": None, "template_col": "samples",
        "value_encoding": "delimited", "value_sep": ";"}
```

## Security notes

- Connection strings / tokens are **Fernet-encrypted at rest**; passwords are PBKDF2-hashed.
- `SqlSource` enforces a single read-only `SELECT`; still give the DB user least-privilege read access.
- **Query params are bound, never interpolated**, and only the `:name` binds the SQL declares
  are forwarded — an injected `?foo=…` key never reaches the database.
- **Pushdown queries** (`_q`, `/api/join`) are compiled with SQLAlchemy Core. Column names
  are checked against the source's own columns and quoted by the dialect, functions and
  operators come from fixed lists, and every value is bound. Results are capped at
  `CX_MAX_ROWS`.
- For production: HTTPS + `https_only=True` cookies, rate-limit `/auth/login`, secrets from a
  manager (not `.env`), and pool engines per source.

## Postgres-backed store (multi-process / restart-safe)

By default, users and their registered sources are stored in a local SQLite
file (`app.db` / `tokens.db`).  For hosts that restart or run several
processes — where a local file would be wiped at restart or each process would
have its own copy — point `APP_DB_PATH` at a Postgres database instead:

```bash
export APP_DB_PATH="postgresql://user:pw@host:5432/db?sslmode=require"
export ENCRYPTION_KEY=$(python -c "from cx_connectors.store import generate_key;print(generate_key())")
export SESSION_SECRET=$(python -c "import secrets;print(secrets.token_urlsafe(32))")
pip install "canvasxpress-connectors[postgres]"   # SQLAlchemy + psycopg driver
```

For the Sheets app, set `TOKEN_DB_PATH` the same way.  Both env vars accept
`postgres://`, `postgresql://`, `postgresql+<driver>://` or `sqlite://` in
addition to a bare file path (unchanged default).

The store creates three tables on first start:

| Table | Contents |
|-------|----------|
| `cxc_users` | Usernames + PBKDF2 password hashes |
| `cxc_sources` | Per-user encrypted connection strings and SQL |
| `cxc_tokens` | Per-user encrypted OAuth refresh tokens (Sheets app) |

The `cxc_` prefix lets the store share a database with other apps.

**`ENCRYPTION_KEY` must be set once and never changed.** It is a Fernet key
from `cx_connectors.store.generate_key()`.  Changing it makes every stored
connection string and token unreadable.

There is no automatic migration from an existing SQLite file.

## Deploying the BYO-database demo behind a reverse-proxy subpath (canvasxpress.org)

The demo runs as a plain localhost uvicorn service exposed by Apache under a
path prefix — the same pattern as the
[canvasxpress-mcp](https://github.com/neuhausi/canvasxpress-mcp) server. The
demo UI (`src/cx_connectors/web/static/index.html`) derives its API base from
the path it is served under, so it works at `/` in development and at
`/connectors/` in production. The deployment at
`https://www.canvasxpress.org/connectors/` was set up exactly as follows
(2026-08-20).

### 1 — Install (as the site user)

```bash
ssh <deploy-user>@<your-host> -p <ssh-port>
git clone https://github.com/neuhausi/canvasxpress-connectors.git
cd canvasxpress-connectors
python3 -m venv .venv
.venv/bin/pip install -e '.[all]'
```

### 2 — Persistent secrets + demo seed

Secrets live in `examples/byo_database/.env` (gitignored, `chmod 600`) so the
encrypted connection strings survive restarts:

```bash
cd examples/byo_database
EK=$(../../.venv/bin/python -c 'from cx_connectors.store import generate_key;print(generate_key())')
SS=$(../../.venv/bin/python -c 'import secrets;print(secrets.token_urlsafe(32))')
printf 'ENCRYPTION_KEY=%s\nSESSION_SECRET=%s\nHTTPS_ONLY=1\nMOUNT_PREFIX=/connectors\n' "$EK" "$SS" > .env
chmod 600 .env
../../.venv/bin/python seed_demo.py     # users alice/alicepw & bob/bobpw
```

`HTTPS_ONLY=1` marks the session cookie Secure (the app sits behind Apache
TLS). The cookie is named `cxc_session` so it can't collide with the co-hosted
canvasxpress-dashboards app (`cxd_session`).

`MOUNT_PREFIX` is needed because cPanel's LiteSpeed (which parses the Apache
config) forwards the request path **unstripped** through a
`ProxyPass`-in-`<Location>` — the backend receives `/connectors/...`, not
`/...`. With the prefix set, `examples/byo_database/app.py` mounts the app at
both `/` and `/connectors`, so it works direct and proxied. (On genuine Apache
httpd, which strips the matched prefix, you can omit it.)

### 3 — Run it on port 8300

Port **8300** avoids the MCP server (8100) and dashboards (8200) on the same
host. A `server.sh` in the repo root wraps uvicorn:

```bash
cd ~/canvasxpress-connectors
./server.sh start        # stop | restart | status
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8300/   # → 200
```

Logs and pidfile land in `examples/byo_database/`. It does **not** auto-start
on reboot; add a crontab entry if you want that:

```
@reboot /home/canvasxpress/canvasxpress-connectors/server.sh start
```

### 4 — Expose it through Apache (as root, one time)

Shared with the dashboards app — one userdata include, staged at
`~canvasxpress/dashboards-connectors-proxy.conf`:

```apache
# Trailing-slash URLs are required: the UI derives its API base from the prefix.
RedirectMatch ^/connectors$ /connectors/

<Location /connectors>
    PassengerEnabled Off
    ProxyPass http://127.0.0.1:8300
    ProxyPassReverse http://127.0.0.1:8300
</Location>
```

```bash
cp ~canvasxpress/dashboards-connectors-proxy.conf \
   /etc/apache2/conf.d/userdata/ssl/2_4/canvasxpress/canvasxpress.org/
/scripts/ensure_vhost_includes --user=canvasxpress
/scripts/restartsrv_httpd
```

The demo is then live at `https://www.canvasxpress.org/connectors/`
(log in as `alice`/`alicepw` or `bob`/`bobpw`).

To update the deployment: `git pull && ./server.sh restart` (re-run
`pip install -e '.[all]'` if dependencies changed).

## Contributing

Development setup, linting/tests, how to add a new data source, and the release process
are in [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT

