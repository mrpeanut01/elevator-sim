# Deploying the simulator to Azure

One Container App serving the viewer and the API from a single origin, its store behind it, and
Communication Services for the one mail this product sends.

> **The store has two engines since [§ D1630](../DECISIONS.md), chosen by `databaseEngine`.**
> `postgres` (the default, so an existing deployment redeploys unchanged) is the PostgreSQL flexible
> server this document always described, at a fixed ≈ $17 a month. `sqlite` is a file on the
> container, replicated to Blob Storage by Litestream, which removes that floor. § 8 is the switch,
> and § 5 has both bills.

> **There is now a second lane, and as of 2026-08-08 it is switched on.** The page is served from a
> CDN instead of from this container, which removes a **32.2 s** cold first load — see
> [`docs/16-static-site-deployment.md`](../docs/16-static-site-deployment.md) and
> `infra/azure/swa/`. The sentence here used to read *"It is not switched on, nothing in it has ever
> been deployed"*, and that was accurate until it was not; a refusal that has gone stale is worse
> than a figure that has, because it tells the reader not to touch a live control ([§ D227](../DECISIONS.md)).
>
> What that means for **this** document: `viewerOrigin` (§ 3.5) is **no longer empty**. It is
> `https://yellow-glacier-0ff81230f.7.azurestaticapps.net`, which moves `ELEVATOR_SIM_ORIGIN` and
> `ELEVATOR_SIM_ALLOW_ORIGIN` together — so the app below still serves the API, still serves its own
> copy of the page, and is no longer where a player is sent or where a sign-in link points. Any
> re-run of the app template that omits `viewerOrigin` silently reverts that and breaks the site's
> every authenticated surface with no failing status code anywhere. Arming it found two defects that
> reading it had not; [§ D308](../DECISIONS.md) is the account.

> **`infra/` is not only Azure.** [`checks/`](checks/) holds one guard that deploys nothing: it
> reads `.github/workflows/ci.yml` and asserts the properties that file states about itself — that
> every Linux leg is a GitHub-hosted x86-64 runner named by a literal label, and that the step
> failing a leg whose `uname -m` is not `x86_64` is still there. It lives here rather than under
> `packages/` because it must be runnable by `node` with nothing installed, and it is gated by
> `packages/experiments/src/validation/ciWorkflowMatrix.test.ts` because that is a project
> `ci.yml` actually runs. GitHub issue #414.

---

## 0. Read this first: what has and has not been verified

**Deployed 2026-08-05** to `Rene Family` / `elevator-sim` / **eastus2**, serving at
`https://elevsim-app.salmonstone-4576d6f7.eastus2.azurecontainerapps.io`.

Redeployed the same day at `cb50cee-amd64`, which is the first deploy carrying the play-test wave — and the first from a workstation rather than CI, which is how the `linux/arm64` trap in § 0.1 was found.

That sentence replaces an earlier one saying this had never been deployed. It is worth keeping the
distinction sharp, because the last `infra/` in this repository published a figure that did not
reproduce from its own template, and what let that survive review was that its untested parts read
exactly like its tested ones. **One thing on this page is still in that category and it is named in
§ 0.2.**

### 0.1 What the first deployment cost, in findings

Four failures, none of which the `az bicep build` that "compiled clean" could have caught. They are
recorded because each one is a class, not an incident:

| Failure | What it actually was |
|---|---|
| `RoleDefinitionDoesNotExist` | The Communication and Email Service Owner role id was wrong in its last segment. A built-in role id is a fact to look up — both are now confirmed with `az role definition list`, and the command sits in the comment beside each |
| `ParameterOutOfRange` on `Version`, allowed list `[]` | **PostgreSQL flexible server is restricted in East US on this subscription.** An empty list of allowed versions is what a blocked region looks like; the capability API says so outright. Hence `eastus2` |
| `did not issue a challenge` from `az acr login` | The registry name was derived from the subscription id, so tearing the group down and redeploying recreated the *same* name. ARM said `Succeeded`, DNS resolved, and the data plane answered `GET /v2/` with a bare 404 instead of a 401 challenge. Registry names are now discovered, or created fresh and random |
| `ActivationFailed` with **no logs and no replica** | The image was built on an Apple Silicon Mac, so it was `linux/arm64`; Container Apps runs `linux/amd64`. The revision takes 100 % of traffic, fails to activate, and there is no replica to log — `az containerapp logs show` answers *"Could not find a replica for this app"* and `runningStateDetails` is `null`, so the platform never says why. Diagnosed by comparing `docker image inspect --format '{{.Os}}/{{.Architecture}}'` against the image already deployed. **Always `docker build --platform linux/amd64`.** The previous images came from CI, which is x86, which is why this had never been seen |
| `ResourceNotFound` on resources the template creates | ARM racing its own creates on a first pass. The resources existed on completion and a re-run converged — which is why the script is safe to re-run and says so |

### 0.2 Still not verified

**No mail has ever been sent.** `AcsMailer` is unit-tested for *selection* — which credential it
picks and what it refuses — and has never reached Azure. `linkedDomains` on the Communication
Service is the line most likely to be wrong, and its failure mode is a deployment that succeeds and
a send that fails at run time. Registering an account is the test; § 4 has it.

Also unverified: **scaling past one replica**. The store is PostgreSQL so concurrent replicas are
sound in principle, but nothing has run two.

**One clause of the static-hosting lane, and this paragraph claimed the whole of it until
2026-09-10.** It read *"`viewerOrigin` (§ 3.5) has never been set on a real deployment, no Static
Web App has been created, and no page has ever been served cross-origin — so the CORS round trip,
the preflight and a real sign-in against two origins are unit-tested and have never met a browser
… the lane is entirely unrun."* Every clause of that was true when it was written, and every one
but the cross-origin clause became false on 2026-08-08, when the lane was armed: the Static Web App
`elevator-sim-viz` exists, `viewerOrigin` is set on the deployed app, and the mechanism has met a
browser. A refusal that has gone stale is
worse than a figure that has, because it tells the reader not to touch a control that is live
([§ D227](../DECISIONS.md)), and this is the file whose whole job is to say what is deployed;
§ D339 corrected `deploy.sh`'s header for the same reason and this paragraph was missed.

What survives is the narrower half, and `docs/16-static-site-deployment.md` § 9 states it in those
terms: **no page has ever been served cross-origin *to the permitted origin*.** The refusal half is
observed — from the preview hostname Chrome blocked `/api/boards` and `/api/wake` at preflight and
named the mismatch, and the page said the leaderboard server could not be reached rather than
claiming it was down. The permitted half, a preflight and an `Authorization` header and a real
sign-in from the production hostname, is still reasoned about rather than run. That § 9 itemises
the lane's verified and unverified halves separately, and it is longer than this paragraph because
it is where the itemisation belongs.

**Verified, by running it:**

| Claim | How |
|---|---|
| The image builds | `docker build` on `node:26-slim`, 488 MB |
| The container boots in production mode | `NODE_ENV=production` against a real PostgreSQL 17 container |
| The production `pg` driver works | It created all five tables and wrote a challenge row. The test suite uses PGlite, so this is the only thing that has exercised `PgSql` |
| The dialect port is right | `bigint` for every `_ms` column — the row written holds `1785715200000`, which `integer` could not — `double precision` for metrics, `boolean` for `confirmed`, and the unique index on `lower(display_name)` |
| The viewer builds and runs | `npm run build:web`, served by the server, driven in a browser: all 8 buildings and 5 traffic profiles load, and a 30-minute shift simulates |
| Viewer and API share one origin | `/` serves HTML, `/api/*` serves JSON, `/no/such/page` is a 404 and **not** a rewrite to `index.html` |
| The template compiles | `az bicep build`, clean, no warnings — and § 0.1 is the list of things that passed this and still failed |
| **The deployed app serves** | Live over TLS: `/` returns HTML, `/api/*` JSON, `http://` 301s to `https://`, `/no/such/page` is a 404. The viewer renders and its console is clean |
| **Azure PostgreSQL is reached and written** | `/api/challenges` issues a challenge, which is an insert followed by a read, against the flexible server |
| **Nothing crosses a region** | Registry, identity, logs, environment, app and database are all `eastus2`. Communication Services is `global`, which is inherent to it and not on any request path |

**The cost figures in § 5 remain derived from published list prices, not from a bill.**

---

## 1. What gets deployed

| Resource | Why |
|---|---|
| Container App, 0.5 vCPU / 1 GiB, **scale-to-zero** | The viewer and the API in one process, one origin. `minReplicas: 0` is what makes it cheap |
| Container Apps environment + Log Analytics | Where the app runs, and where its logs go |
| PostgreSQL flexible server, `Standard_B1ms`, 32 GiB | Accounts and leaderboard entries with `databaseEngine: 'postgres'`. **Cannot scale to zero** — see § 5 |
| Storage account (`Standard_LRS`, Hot) + `litestream` container | The SQLite store's replica, with `databaseEngine: 'sqlite'` instead of the server above (§ 8) |
| Communication Services + Email + `AzureManagedDomain` | Confirmation mail, from the free `azurecomm.net` subdomain |
| User-assigned managed identity | Sends mail with **no credential**: it holds the *Communication and Email Service Owner* role, and revocation is deleting the assignment |

**What is not here.** No container registry: the app cannot deploy until an image exists to pull, so
the registry has to be created and filled before this template runs. The *grant* is here — the
template assigns `AcrPull` on it to the app's identity. No custom domain either: connecting one to a
Communication Service is a DNS-verified manual step a template cannot perform.

---

## 2. Prerequisites

- An Azure subscription you can create resource groups in, and `Owner` or `User Access
  Administrator` on it (the template creates a role assignment).
- `az` ≥ 2.60 with the Bicep CLI (`az bicep install`).
- Somewhere to push a container image.

---

## 3. Deploy

> **Since [§ D1634](../DECISIONS.md) this is automated.** `.github/workflows/deploy-server.yml` builds
> the image in the registry and redeploys this template on every push to `main` that touches the
> server, carrying the last deployment's parameters forward. It is armed once, by
> `infra/azure/provision-server-deployer.sh`. The steps below are what it does, and what to run by
> hand if it is disarmed.

```sh
az group create --name elevator-sim --location eastus
```

Build and push the image. Any registry works; ACR is the one that needs no extra credential
handling, because the identity can pull with `AcrPull`:

```sh
az acr create --resource-group elevator-sim --name elevsimacr --sku Basic --admin-enabled false
az acr login --name elevsimacr
docker build -t elevsimacr.azurecr.io/elevator-sim:$(git rev-parse --short HEAD) .
docker push elevsimacr.azurecr.io/elevator-sim:$(git rev-parse --short HEAD)
```

Then the parameters. **The two secrets are passed on the command line rather than written into a
file**, so neither ever rests on disk:

```sh
cp infra/azure/main.parameters.example.json infra/azure/main.parameters.json
$EDITOR infra/azure/main.parameters.json     # containerImage, containerRegistryServer
```

**What-if first. Read it.** This is the only preview there is, and given § 0 it is the closest thing
to evidence this template has:

```sh
az deployment group what-if \
  --resource-group elevator-sim \
  --template-file infra/azure/main.bicep \
  --parameters @infra/azure/main.parameters.json \
  --parameters appSecret="$(openssl rand -base64 48)" \
               databaseAdminPassword="$(openssl rand -base64 24)"
```

Deploy. Generate each secret **once** and keep it — regenerating `appSecret` on a later deployment
invalidates every confirmation link already in flight:

```sh
APP_SECRET="$(openssl rand -base64 48)"
DB_PASSWORD="$(openssl rand -base64 24)"

az deployment group create \
  --resource-group elevator-sim \
  --name app \
  --template-file infra/azure/main.bicep \
  --parameters @infra/azure/main.parameters.json \
  --parameters appSecret="$APP_SECRET" databaseAdminPassword="$DB_PASSWORD"
```

**The registry grant is part of the template, not a step here.** Passing `containerRegistryServer`
makes it assign `AcrPull` on that registry to the app's identity, and the Container App explicitly
depends on the assignment — so the app is never created before it can pull. The registry has to be
in this resource group for that to resolve.

### 3.5 `viewerOrigin`, and what it moves

Empty is the default and the shipped state: the container serves the page and the API from one
origin, sign-in links point at this app, and `ELEVATOR_SIM_ALLOW_ORIGIN` is empty, meaning **no page
may call this API cross-origin**. That is what has been deployed and what § 0 describes.

Set it — to a static host's origin, no trailing slash — and two environment variables move together:

| | Becomes | Because |
|---|---|---|
| `ELEVATOR_SIM_ORIGIN` | the site's origin | A sign-in link resolves to a *page* (§ D241 § 4), and the page is now over there |
| `ELEVATOR_SIM_ALLOW_ORIGIN` | the site's origin | The page's `fetch` is now cross-origin |

One parameter for both, so they cannot drift — and `main.ts` refuses to start if they somehow do.
**`*` is refused outright**: the API answers session-bearing requests and a verification is a whole
simulation, so a wildcard publishes both to every page on the web.

A **third** value has to agree and does not live here: the static site must be *built* with
`ELEVATOR_SIM_API_ORIGIN` set to this app's `apiOrigin` output. It is a GitHub variable rather than
an ARM parameter, and `docs/16-static-site-deployment.md` § 3 is the order all three are set in — an
order, because the site's hostname does not exist until its own template has run.

**None of this has been deployed.** See § 0.2.

---

## 4. Verify

```sh
az deployment group show -g elevator-sim -n app --query properties.outputs.appUrl.value -o tsv
```

Open it. The menu should render, and Free play should list eight buildings — if the buildings are
missing, `__buildings.json` did not make it into the image, which means the Vite build was skipped.

```sh
# The API answers, and the database is reachable: this route reads and writes.
curl -s "$(az deployment group show -g elevator-sim -n app --query properties.outputs.appUrl.value -o tsv)/api/challenges" | head -c 200

# Logs. The startup line says "viewer and API" when the bundle loaded, and "API" when it did not.
az containerapp logs show -g elevator-sim -n elevsim-app --tail 50
```

**Then test the one path nothing has ever exercised**: register an account and confirm that mail
arrives. Per § 0 item 2, this is the most likely thing to be broken, and the failure surfaces as a
registration that returns 500 with `Azure Communication Services did not accept the message` in the
logs.

### 4.1 Seeding the daily board

`POST /api/boards/seed` posts the house's runs to today's daily board (§ D521, § D522), and answers
503 until the deployment holds a token. Turning it on is one secret, held in one place:

```sh
openssl rand -hex 32 | gh secret set ELEVATOR_SIM_SEED_TOKEN
```

The next run of `.github/workflows/deploy-server.yml` passes it to the template as `seedToken`, and
the app receives it as `ELEVATOR_SIM_SEED_TOKEN`. A run that cannot read the repository secret
carries the Container App's own copy forward, so a deployment never turns seeding off by accident.
`.github/workflows/seed-boards.yml` sends the same secret: run it by hand, or set the repository
variable `SEED_BOARDS_ENABLED` to `true` for its nightly schedule. To rotate the token, set the
secret again and redeploy.

---

## 5. Cost

> Derived from Azure's published pay-as-you-go list prices for **East US**, at the **shipped
> parameter defaults**. Not a quote. Verify against the Azure pricing calculator for your
> subscription and agreement.

**The app scales to zero. The database does not, and that is the whole bill.** Saying only the
first half is precisely the overstatement that got the previous `infra/` withdrawn.

| Line item | Rate | At rest |
|---|---|---|
| PostgreSQL `Standard_B1ms`, 730 h | ≈ $0.018 / h | **≈ $13.14 / month** |
| PostgreSQL storage, 32 GiB | ≈ $0.115 / GiB | **≈ $3.68 / month** |
| Container App at `minReplicas: 0` | consumption | **$0** |
| Log Analytics | first 5 GiB free | ≈ $0 |
| ACS email | $0.25 / 1 000 messages | ≈ $0 |

**Floor: ≈ $17 / month**, and it is all database. Add ≈ $5 for an ACR Basic registry if you use one.

### Active compute, and why it is usually free

Container Apps bills $0.000024 per vCPU-second and $0.000003 per GiB-second, and the free grant is
180 000 vCPU-seconds and 360 000 GiB-seconds a month. At the shipped `0.5` vCPU and `1` GiB, one
replica-hour costs 1 800 vCPU-seconds and 3 600 GiB-seconds — so **the first ~100 replica-hours each
month are free**, and a simulator nobody is using bills nothing above the database floor.

### The ceiling, derived from the parameters

`maxReplicas` is the only thing bounding compute, exactly as `runnerCount` was in the withdrawn
template — the difference is that here the floor really is zero:

```
compute ceiling ≈ maxReplicas × 730 h × (1800 × $0.000024 + 3600 × $0.000003) − free grant
                ≈ maxReplicas × 730 × $0.0540 − $5.40
total ceiling   ≈ compute ceiling + $16.82   (the database floor above)
```

| Configuration | Absolute ceiling / month |
|---|---|
| **`maxReplicas: 2` (the default), both pinned busy every hour** | **≈ $90** |
| `maxReplicas: 1` | ≈ $51 |
| `maxReplicas: 10` | ≈ $407 |

**Declared ceiling: $90 / month at the shipped defaults.** Expected: **≈ $17**, because reaching the
ceiling means two replicas saturated continuously for a month.

That expected figure **reproduces from this template**: `minReplicas` is `0` in `main.bicep`, so the
app bills only while serving, and the $17 is the database — which is a resource in the same file at
a SKU named in the same file. That is the criterion `docs/15` § 4 says the compute-offload contract
should have had and did not.

### With `databaseEngine: 'sqlite'` (§ D1630)

The database floor above goes away. What replaces it is a storage account, billed by capacity and by
operation, and the operations are the line to watch:

| Line item | At rest |
|---|---|
| PostgreSQL | **$0**: no server is deployed once the cutover (§ 8) is finished |
| Storage capacity, a few MiB of snapshots and WAL | ≈ $0 |
| Storage operations, Litestream's restore on each cold start and its writes while serving | **expected under $1 / month, unmeasured** |
| Container App, now pinned to **one** replica | as above, and the ceiling is the `maxReplicas: 1` row: ≈ $34 |

**Why the operations line is the one named, and why its figure is a forecast.** Litestream 0.3
starts a new generation on every cold start and lists every generation it keeps on every restore.
The sister project, crop-card, kept a week of them on geo-redundant storage and measured
7.9 million `ListBlobs` calls and about $65 in a month (crop-card PR #888). This template keeps 24
hours (`infra/litestream.yml`) on locally redundant storage, which is roughly a seventh of the
generations at about half the price per call. That is arithmetic on another deployment's bill, so
read this row as a forecast until the first invoice after the cutover replaces it.

### While the server is shut down

The app and its PostgreSQL server were stopped on 2026-12-20. Azure starts a stopped flexible server
again after 7 days, so `.github/workflows/keep-database-stopped.yml` looks once a day and stops it
again, but only while the Container App is itself stopped. To bring the server back, start the
database, then the app; the job then leaves both alone. The database's storage still bills while it
is stopped.

### There is no budget alert here, deliberately

An Azure budget notifies and does not cap, and the previous template's § 6 said so correctly in one
paragraph and then contradicted it in the next by presenting the alert as a ceiling. `maxReplicas`
and the database SKU are the ceiling. Add a budget if you want the email — just do not mistake it
for a limit.

---

## 6. Tear it down

```sh
az group delete --name elevator-sim --yes --no-wait
```

One group, one command, and the role assignment goes with it. Nothing outside the group is touched.

---

## 7. Known limitations

Stated rather than discovered later. § 0's *"none of this has been deployed"* is the first one and
is not repeated here.

1. **The database firewall permits all Azure services.** `allow-azure-services` is the
   `0.0.0.0`-`0.0.0.0` rule, which means any Azure-hosted resource — including in other
   subscriptions — can *reach* the server, leaving the password as the only control. Container Apps
   egress from a shared address pool, so a narrower rule is not available without VNet integration
   and a private endpoint. That is the right fix, and it roughly doubles the standing cost.
2. **The database password is a template parameter**, so it appears in the deployment history.
   `az deployment group delete` removes that record; Key Vault references are the better answer and
   are not what this ships.
3. **No custom domain and no rate limiting at the edge.** The app's own per-account submission
   cooldown is in memory (`chargeCooldown`), so it bounds one replica rather than the deployment —
   at `maxReplicas: 2` a determined client gets two.
4. **No backup of anything but the database**, whose retention is the 7-day service floor on
   PostgreSQL, and 24 hours of point-in-time restore through Litestream on SQLite.
5. **`AzureManagedDomain` is rate-limited** and its `azurecomm.net` sender is likelier to be
   filtered than a verified custom domain. It is the right choice for proving the flow and the wrong
   one for real users.
6. **Scaling past one replica has never been tested.** On PostgreSQL concurrent replicas are sound
   in principle, but nothing has run two. On SQLite they are not sound at all, which is why the
   template pins `maxReplicas` to 1 there: two replicas would be two copies of the file.
9. **A SQLite cold start restores before it serves.** Litestream fetches the newest snapshot and
   replays up to an hour of WAL before the server listens, which adds to § 7.8's first load. The
   store is small enough that this was a fraction of a second against a local emulator; it is
   unmeasured on Azure.
7. **No CI deploys this.** Deployment is `az` from your own machine with `az login`, so there is no
   stored credential in this repository because there is no automation to hold one. When that
   changes, the right credential is a federated one rather than a stored secret — add it when you
   automate the deployment, not before. **Do not copy the subject from a tutorial**, and this
   paragraph used to: it said `repo:OWNER/elevator-sim:ref:refs/heads/main`, which is the documented
   form and is not what GitHub sends. A job declaring an `environment:` gets
   `…:environment:NAME` instead of a ref, and the prefix carries the numeric account and repository
   ids (`repo:owner@123/repo@456`). Read it from
   `GET /repos/OWNER/REPO/actions/oidc/customization/sub` — [§ D308](../DECISIONS.md) is what
   getting this wrong cost. *(The **viewer's** deployment is automated:
   `.github/workflows/deploy-viz.yml` federates into a user-assigned managed identity and stores no
   secret. It deploys the page only — never this app or this database.)*
8. **A cold first page load takes 32.2 seconds**, measured on the live deployment against 0.13 s
   warm. `minReplicas: 0` is what makes this deployment cheap and it is also what makes the first
   visitor wait, because `serve.ts` serves the page out of the container that is asleep.
   `GET /api/wake` does not help: the page is the thing being waited on. Two fixes, and neither is
   free of a trade — `minReplicas: 1` costs roughly $34/month, and moving the page to a CDN costs
   nothing and splits the origin (`docs/16-static-site-deployment.md` § 2).

---

## 8. Switching the store to SQLite, and back

> **With the deploy workflow armed (§ 3), steps 1 to 4 are two manual runs:**
> `gh workflow run deploy-server.yml -f databaseEngine=sqlite -f importFromPostgres=true`, check the
> run's log for the `[import]` line, then `gh workflow run deploy-server.yml -f importFromPostgres=false`.
> Deleting the PostgreSQL server stays a manual step.

[§ D1630](../DECISIONS.md) is the decision. Each step below is a deployment of this template, so
`what-if` works for each one, and **every deployment must carry every parameter your last one did**
(`viewerOrigin` above all; see the note at the top of this document).

**1. Build and push an image from a commit that has § D1630**, as in § 3.

**2. Deploy with the copy switched on.** Pass the PostgreSQL password you deployed with. If nobody
has it, a new one works: the same deployment resets the server's password and writes the URL the
app copies from, so the two cannot disagree.

```sh
az deployment group create \
  --resource-group elevator-sim \
  --name app \
  --template-file infra/azure/main.bicep \
  --parameters @infra/azure/main.parameters.json \
  --parameters appSecret="$APP_SECRET" databaseAdminPassword="$DB_PASSWORD" \
               databaseEngine=sqlite importFromPostgres=true
```

The new revision boots on an empty SQLite file, copies every row out of PostgreSQL in one
transaction before it serves anything (`packages/server/src/store/importer.ts`), and Litestream
starts replicating it. A copy that fails rolls back, and the next boot tries again.

**3. Read the one line that says whether it worked:**

```sh
az containerapp logs show -g elevator-sim -n elevsim-app --tail 300 | grep '\[import\]'
```

`{"imported":true,"rows":{…}}` with a count for each table is the copy. `absentFromSource` names any
table the PostgreSQL schema was too old to have, copied as no rows: the first cutover's source held
the schema of 2026-08-15, which the current server cannot boot on (`store/importer.ts` says what the
copy does about it). `destination-has-players`
on a later boot is the guard doing its job: the store already holds the copy. Then open the boards
and sign in as a player you know.

**4. Turn the copy off, then delete the server.** Redeploy as in step 2 with `importFromPostgres=false`
(keep `databaseEngine=sqlite`). The template stops referring to PostgreSQL, but an incremental
deployment never deletes a resource, so the server keeps billing until you do:

```sh
az postgres flexible-server list -g elevator-sim --query "[].name" -o tsv
az postgres flexible-server delete -g elevator-sim -n <that name> --yes
```

**A cutover that fails takes the site down, and the previous revision cannot cover for it.** A
Container App's secrets belong to the app, not to a revision, so once `database-url` holds the SQLite
path the last PostgreSQL revision cannot boot either. That is what happened on 2026-11-12, when the
image had no certificate authorities and Litestream could not reach Blob Storage (fixed in the
`Dockerfile`). Rehearse a change to the image locally first, and read the workflow's last step, which
passes only when the newest revision is the ready one.

**Going back to PostgreSQL** is `databaseEngine=postgres` and a PostgreSQL password, which deploys a
server again. It comes up **empty**: nothing copies SQLite into PostgreSQL, because that copy would
need a transaction on a connection pool, and the seam has none (`importer.ts` says why). Rows written
after the cutover would have to be moved by hand. And while the old server still exists, going back
lands on its old schema: the current server refuses to boot on a database from before 2026-09-01
(`column "board_key" does not exist`, `store.ts`'s header), so the deployment's last ready revision
keeps serving and the new one never starts.

**A brand new deployment with nothing to import** uses `databaseEngine=sqlite allowEmptyDatabase=true`
for its first deployment, then drops `allowEmptyDatabase`. Without it, a boot that finds no replica
refuses to start (`infra/entrypoint.sh`), because a lost replica and a new deployment look the same
from inside the container.

