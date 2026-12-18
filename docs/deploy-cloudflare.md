# Deploying behind Cloudflare Tunnel + Access

Serves the SPA and the instrument WebSocket to remote operators —
no VPN client, no inbound ports on the instrument Mac, per-user
authentication at Cloudflare's edge. The higher-level comparison
with the VPN model is in
[security-models.md](https://github.com/carnegie-observatories/lco-ansible/blob/main/docs/plans/security-models.md).

How it works: each instrument Mac runs its Cocoa apps and, beside
them, the gateway (`gateway.py`). The gateway serves the pages and
passes each `/<app>/ws` to its app on 127.0.0.1. `cloudflared` runs
on the tunnel VM, a Linux virtual machine on the instrument network
that fronts the gateways of every Mac of a site. It opens an
outbound-only TLS connection to Cloudflare. Cloudflare Access
authenticates every request against the IdP before it is forwarded
down the tunnel. How the VM reaches each gateway is not decided yet
(§ Who can reach a gateway). The Cocoa apps are untouched.

The SBS test Mac, `sbs-inst1`, runs everything itself, cloudflared
included, so its tunnel ends on the same machine as its gateway.

## Domain layout

One hostname per telescope on the `chimera.observer` zone;
**instruments are paths on that hostname**:

| Telescope | Hostname | Instrument WS endpoints |
|---|---|---|
| Clay  | `clay.chimera.observer`  | `/pfs/ws`, `/dcu/ws`, `/adc/ws`, … |
| Baade | `baade.chimera.observer` | `/dcu/ws`, … |
| Swope | `swope.chimera.observer` | `/swope/ws`, … |
| SBS *(test)* | `sbs.chimera.observer` | `/adc/ws`, … |

**Why paths and not per-instrument subdomains**: Cloudflare's
Universal SSL certificate covers `chimera.observer` and
`*.chimera.observer` **one level deep only**. A second-level name
like `adc.sbs.chimera.observer` gets no TLS certificate — the
browser's `wss://` handshake fails before Cloudflare even routes
the request (observed live: `sslv3 alert handshake failure`).
Multi-level wildcard certs require Advanced Certificate Manager
($10/mo/zone); paths cost nothing and keep every instrument under
the telescope's single, certificate-covered hostname.

A **test telescope** (SBS) uses the same machinery end-to-end —
tunnel, DNS, Access application — against a development Mac
instead of a summit machine. Use it to rehearse a deployment
change, onboard a new instrument, or demo the SPA without touching
a production telescope. It has no tunnel VM: its Mac runs
cloudflared. See § Test telescope walkthrough.

- The hostname's root serves the SPA static files (landing page + app).
- Each instrument's WebSocket rides `/<app>/ws` on the same
  hostname. Its quick look rides `/image/<app>/`, and a guider
  `/guider/<name>/`.
- One **Access application per telescope**, on the one hostname —
  a single allowed-email list governs every instrument on that
  telescope, current and future. The lists live in
  [`deploy/access-policies.yml`](../deploy/access-policies.yml) and
  are pushed by [`deploy/sync-access-policies.py`](../deploy/sync-access-policies.py)
  (see § Access policy as configuration).

## Prerequisites

- A Cloudflare account with the `chimera.observer` zone. The free
  plan includes Zero Trust for up to 50 users.
- An identity provider: the **Google** IdP (generic Google OAuth).
  Carnegie accounts are Google accounts, so operators sign in with
  their `@carnegiescience.edu` Google login and inherit whatever
  MFA Carnegie's Workspace enforces at Google's door; the Access
  policy still gates entry to allowed addresses. Setup:
  1. In [Google Cloud Console](https://console.cloud.google.com),
     create a project → **OAuth consent screen** (External) →
     **Credentials → OAuth client ID** (*Web application*) with the
     authorized redirect URI
     `https://<team>.cloudflareaccess.com/cdn-cgi/access/callback`.
  2. In the Cloudflare dashboard: **Zero Trust → Integrations →
     Identity providers** → *Your identity providers* card →
     **Add new identity provider** → **Google** → paste the client
     ID + secret → **Save**. Verify with the **Test** button next
     to the new entry on the same page.
  3. **Remove every other login method** on that page, leaving
     Google as the only one. New Zero Trust orgs ship with the
     **Cloudflare identity provider** as the default (sign-in with
     a Cloudflare account — observatory operators don't have
     those), and older orgs may carry **One-time PIN** (email OTP
     bypasses MFA and authenticates anyone who can read a
     mailbox). Neither belongs on a telescope control surface.

  (The dedicated **Google Workspace** IdP adds group-based policies
  and tenant enforcement but requires admin consent on Carnegie's
  Workspace tenant — adopt it if/when Carnegie IT grants that;
  the generic Google IdP is the strictest option available without
  tenant admin.)
- The instrument Mac running the Cocoa app (WS port per the
  formula `50001 + PROJECT_ID×100 + 2`) and the gateway beside it.
  lco-ansible's `playbooks/gateway.yml` installs the gateway on a
  Mac that sets `gateway_enabled: true`, on port 8080. It listens on
  127.0.0.1 unless the host sets `gateway_bind`: `instmike` sets
  0.0.0.0 (§ Who can reach a gateway).
- The tunnel VM, which reaches every instrument Mac of the site.
  SBS has none: its Mac runs cloudflared.

## One-time account configuration

Account-level setup, performed once by the Cloudflare account owner
before the first telescope deploys. All four items were discovered
the hard way against a live deployment — the order matters:

1. **Enable Zero Trust.** Open
   [one.dash.cloudflare.com](https://one.dash.cloudflare.com) and
   complete the onboarding: pick a **team name** (it becomes the
   login domain operators see — `<team>.cloudflareaccess.com` —
   choose deliberately; the auto-generated names are ugly) and the
   **Free** plan. Until this runs, every Access API call fails with
   `access.api.error.not_enabled`, no matter how correct the token
   is.
2. **Configure the Google IdP** and remove all other login methods
   (see Prerequisites above for the click-path). Skipping the
   removal leaves the Cloudflare-account login as the default —
   operators without Cloudflare accounts hit a door they can never
   open.
3. **Create the API token** (see § Creating the API token) and
   store it in the observatory password manager. On the deploy Mac,
   put it in a `.secrets` file (`CLOUDFLARE_API_TOKEN=…`) that is
   git-ignored — the repo's `.gitignore` already covers it.
4. **Fill in `deploy/access-policies.yml`**: the real `account_id`
   (dashboard → account home → copy Account ID) and each
   telescope's allowed-email list.

## Operator accounts

What a person needs to control a telescope remotely:

- A Google-hosted account whose address the telescope's
  `allowed:` list matches — for Carnegie staff, the
  `@carnegiescience.edu` account; nothing to install, no
  Cloudflare account, no VPN client.
- Their address covered in
  [`deploy/access-policies.yml`](../deploy/access-policies.yml) —
  either by the `*@carnegiescience.edu` wildcard or an explicit
  entry — followed by a policy sync. Grants and revocations are
  both YAML edits + sync; revocation takes effect at next login
  (active sessions persist up to the 24 h TTL — for immediate
  revocation, also use Zero Trust → My Team → Users → Revoke).

First-login flow, as the operator experiences it:

1. Browse to the telescope URL (e.g. `https://sbs.chimera.observer/`).
2. Cloudflare Access presents the team's login page → **Sign in
   with Google** → pick the Carnegie account (Workspace MFA applies
   here if Carnegie enforces it).
3. Land on the instrument chooser; the session lasts 24 h, after
   which the Google round-trip repeats.

### Granting access — one user

A visiting astronomer, `jane.doe@partner-university.edu`, needs
Clay for an observing run. Her address must be a Google-hosted
account (Gmail or a Google-Workspace organisation) — the Google
IdP is the only login method.

1. Edit [`deploy/access-policies.yml`](../deploy/access-policies.yml),
   adding the exact address to that telescope's list — and only
   that telescope's:

   ```yaml
   telescopes:
     clay:
       domain: clay.chimera.observer
       allowed:
         - "*@carnegiescience.edu"
         - "jane.doe@partner-university.edu"   # Clay only
   ```

2. Sync the one telescope:

   ```sh
   uv run python deploy/sync-access-policies.py --telescope clay
   # → clay: updated app <id> (2 rule(s))
   ```

3. Verify: have her log in — or check the app in Zero Trust →
   Access controls → Applications shows both rules.

When the run ends, delete the line and re-sync. She can't start
new sessions immediately; an active session survives up to the
24 h TTL — to cut it now, also Zero Trust → My Team → Users →
Revoke.

### Granting access — a whole domain

A partner institution, `lco.cl`, gets standing access to Swope.
Domain grants use the `*@domain` form — the only wildcard shape
Cloudflare Access supports (the sync script rejects anything
partial like `astro*@lco.cl` or `*@*.cl`):

```yaml
telescopes:
  swope:
    domain: swope.chimera.observer
    allowed:
      - "*@carnegiescience.edu"
      - "*@lco.cl"
```

```sh
uv run python deploy/sync-access-policies.py --telescope swope
```

A domain grant admits **every** address at that domain, present
and future — appropriate for a partner institution that manages
its own accounts, wrong for "a few people at X" (list those
addresses individually instead). The domain must be Google-hosted
for its users to pass the Google IdP.

Entries are per-telescope by design: granting `clay` says nothing
about `baade` or `swope`. Review every change to
`access-policies.yml` like code — each line is a person or an
institution that can command a telescope.

## Per-telescope setup

Steps 1 to 5 need the account's `cert.pem` or the API token, so
run them on the control machine. The connector itself runs on the
site's tunnel VM, or on the instrument Mac where one Mac hosts
everything, as at SBS, and ansible installs it (step 6). Example
uses Clay; swap names for Baade / Swope.

### 1. Install and authenticate cloudflared

```sh
brew install cloudflared
cloudflared tunnel login        # opens a browser; pick chimera.observer
```

### 2. Create the tunnel

```sh
cloudflared tunnel create clay-telescope
# prints a tunnel UUID; credentials land in ~/.cloudflared/<UUID>.json
```

### 3. Write `~/.cloudflared/config.yml`

The file is versioned per telescope under
[`deploy/cloudflared/<telescope>/config.yml`](../deploy/cloudflared/README.md)
— edit the committed copy, then install it:

```sh
cp deploy/cloudflared/clay/config.yml ~/.cloudflared/config.yml
```

Only the tunnel UUID and the ingress table live there. The
credentials JSON and `cert.pem` never leave `~/.cloudflared/`
(`.gitignore` enforces it). One tunnel, one hostname.

Where one Mac hosts everything (SBS), the generator writes a single
rule to that Mac's gateway, and adding an instrument never touches
it:

```yaml
ingress:
  - hostname: sbs.chimera.observer
    service: http://localhost:8080
  - service: http_status:404
```

Behind a tunnel VM, the rules send each path to the Mac that serves
it. An instrument needs a rule for its socket and its quick look,
and a guider one for its page. The rest of the site (the pages,
`/config.json`, `/pkg/`) goes to one gateway, so every gateway of a
site runs the same release. The services below are examples: the
local ends of SSH forwards, one way for the VM to reach a Mac (next
section).

```yaml
tunnel: <UUID>
credentials-file: /opt/cloudflared/<UUID>.json

ingress:
  # ADC on instmike, through the forward to instmike's 127.0.0.1:8080
  - hostname: clay.chimera.observer
    path: ^/adc/ws$
    service: http://localhost:18081
  # PFS on its own Mac: socket and quick look
  - hostname: clay.chimera.observer
    path: ^/(pfs/ws|image/pfs(/.*)?)$
    service: http://localhost:18082
  # Everything else: the pages, /config.json, /pkg/
  - hostname: clay.chimera.observer
    service: http://localhost:18081
  # Required catch-all.
  - service: http_status:404
```

The generator does not write this form yet. Whether a site keeps
one deployment file with a gateway on each Mac, or gets one file
for each Mac, is not decided, and the tunnel VM does not exist yet.

cloudflared never dials an application's port. The gateway on each
Mac passes `/<app>/ws` to its app at 127.0.0.1 and rewrites the
path to `/`, which is the only path the Cocoa WSServer serves.

### Who can reach a gateway

The gateway passes `/<app>/ws` to the application with no login of
its own, and the application's own WebSocket port asks for none
either. Cloudflare Access protects only the path through the tunnel.

The decision of 18 December 2026 keeps both open on every interface,
so that the LAN and the VPN reach an instrument directly:

- `instmike`'s gateway listens on 0.0.0.0:8080 (lco-ansible
  `gateway_bind: 0.0.0.0` on that host). Open
  `http://instmike.lco.cl:8080/` from any machine with a route to
  it. The pages connect through the gateway (`ws_proxy` in
  `/config.json`).
- ADC listens on every interface, on 52403. On 18 December it
  answered a Mac on the VPN, on another subnet: the `local_only`
  option of its WebSocket server does not stop routed peers.

So anyone with a route to `instmike` can command ADC, through the
gateway or straight to its port, without signing in. The role's
default stays 127.0.0.1, which SBS keeps, because its tunnel is on
the same Mac.

How the tunnel VM reaches the gateways is not decided. An SSH
forward to each Mac's `127.0.0.1:8080` (the example of step 3) keeps
the hop encrypted, but with the port open it no longer closes it.
The gateway does not check the Access token
(`Cf-Access-Jwt-Assertion`) either. Never proxy to an application's
port from the VM: the gateway on each Mac does that.

Rules match top-to-bottom; the catch-all must be last. WebSocket
upgrade is proxied automatically — no special flag. Validate:

```sh
cloudflared tunnel ingress validate
cloudflared tunnel ingress rule https://clay.chimera.observer/pfs/ws
```

### 4. Route DNS

One-time setup — a single record per telescope:

```sh
cloudflared tunnel route dns clay-telescope clay.chimera.observer
```

No wildcard, no per-instrument records — instruments are paths, so
DNS never changes after this step.

### 5. Apply the Access policy

Do **not** hand-create the Access application in the dashboard —
it's generated from configuration (next section) so the allowed
list is reviewable and versioned:

```sh
export CLOUDFLARE_API_TOKEN=...   # "Access: Apps and Policies Write"
uv run python deploy/sync-access-policies.py --telescope clay
```

Until this step the tunnel is publicly reachable — run the sync
before sharing any hostname.

### 6. Run as a service — via ansible

The connector is deployed by lco-ansible's `playbooks/tunnel.yml`,
separate from the gateway's `playbooks/gateway.yml`. It applies
`roles/cloudflared` to the hosts in `tunnel_servers`: one tunnel for
each telescope, on one host in that telescope's group
(`office_tunnel_servers` for SBS). So the deployment has a record: the
tunnel UUID and hostname (`cloudflared_tunnel_id`,
`cloudflared_hostname`) are inventory vars on that host, and the
tunnel's `<UUID>.json` is `cloudflared_tunnel_credentials` in
`host_vars/<host>/secrets.yaml` (vaulted). The role installs the
binary, `/opt/cloudflared/{config.yml,<UUID>.json}`, and a launchd job
(`com.carnegie.cloudflared`, running as the observer account) or a
systemd unit (running as its own `cloudflared` account, which the role
creates). Logs go to `/opt/cloudflared/log/cloudflared.log`.

The role reads no gateway variable. Its one-rule ingress points at
`cloudflared_origin`, `http://127.0.0.1:8080` by default:

- On a Mac that hosts everything (SBS, the tunnel host `sbs-inst1`),
  that is the gateway on the same Mac.
- On the tunnel VM, it depends on how the VM reaches the gateways,
  which is not decided. The VM has no inventory entry yet, and the role's template writes only the
  one-rule ingress, not the path rules of step 3.

```sh
cd ~/workspace/lco-ansible
uv run ansible-playbook -i inventory_<telescope>.yaml playbooks/tunnel.yml
```

Do **not** also run `sudo cloudflared service install` on a host the
role manages: it would start a second connector on the same tunnel with
its own config. `cert.pem` never goes to the server — it is the
account's management credential; running a tunnel needs only the
tunnel's own secret.

### 7. Connect

Operators open `https://clay.chimera.observer/`, pass the Access
login (any `@carnegiescience.edu` address by default), and land on
the instrument chooser. On an HTTPS page the cards rewrite
themselves to path-mode automatically —
`app.html?ws_path=/pfs/ws` — and the SPA connects
`wss://clay.chimera.observer/pfs/ws` (host defaults to the page's
own hostname).

## Adding an instrument later

The per-instrument Cloudflare overhead is deliberately minimal:

| Piece | Change |
|---|---|
| Access policy | **none** — the telescope's app covers the hostname, and every instrument is a path on it |
| DNS           | **none** — one record per telescope, ever |
| TLS           | **none** — the hostname is already covered by Universal SSL |
| `config.yml`  | none where one Mac hosts everything. Behind a tunnel VM, rules for the instrument's paths to its Mac (step 3) |
| SPA           | an entry in `deployments/<name>.yml`. The landing page builds its cards from that file |

The gateway is what knows "pfs → local port 51603": it reads
`deployments/<name>.yml` and passes `/<app>/ws` to the app on its
own Mac. cloudflared knows only which Mac serves which path.

## The guider pages

The web guiders are pages of the gateway itself, not a mounted app:
`viewer/guider.html` is served at `/guider/<name>/` under the guider's
operational name (`pfs-sv`, the PFS slit viewer), and only the live
channels — `ws`, `status` — are reverse-proxied to
gcamweb under its own `gcamPG` name (`/guider/gcam13/…`). gcamweb
serves no pages since zwo `5fcc1fa`; the rename between the two names
happens in `gateway.py` and nowhere else. The viewer packages come from
a single `/pkg/` mount shared with quick look.

Where one Mac hosts everything, nothing here touches the tunnel: the
one ingress rule already sends every path on the hostname to the
gateway, and the telescope's Access app already covers `/guider/*`.
Behind a tunnel VM, `/guider/<name>/` needs a rule to the Mac that
runs the guider's gcamweb. Adding a guider is an entry in
`deployments/<name>.yml` (with its `gcam_name`) and a `--guider` flag
on gcamweb via `gateway_gcamweb_guiders` in the inventory. Design:
[docs/plans/guider-viewer-plan.md](plans/guider-viewer-plan.md).

## Test telescope walkthrough (SBS)

A complete worked example against a development Mac — the same
seven steps as a production telescope, condensed. Useful for
rehearsing changes and verifying the pipeline before touching Clay
/ Baade / Swope. Assumes an instrument app running locally (any of
ADC / DCU / PFS in simulator or bench mode) and the gateway on
port 8080.

```sh
# 1-2. tunnel
brew install cloudflared
cloudflared tunnel login
cloudflared tunnel create sbs-telescope

# 3. ~/.cloudflared/config.yml — the committed copy carries all three
#    instruments; set `tunnel:` / `credentials-file:` to the UUID
#    printed in step 2 if you recreated the tunnel
cp deploy/cloudflared/sbs/config.yml ~/.cloudflared/config.yml
cloudflared tunnel ingress validate

# 4. DNS — one record, one time
cloudflared tunnel route dns sbs-telescope sbs.chimera.observer

# 5. Access policy (sbs entry ships in deploy/access-policies.yml)
export CLOUDFLARE_API_TOKEN=...
uv run python deploy/sync-access-policies.py --telescope sbs

# 6. run -- foreground on a test box; the real thing is ansible (step 6 above):
cloudflared tunnel run sbs-telescope
```

Then, with the instrument app and the gateway running:
open `https://sbs.chimera.observer/`, log in with a
`@carnegiescience.edu` address, and click the ADC card — on HTTPS
the landing page rewrites it to path-mode automatically and the
SPA connects `wss://sbs.chimera.observer/adc/ws`.

**Verification checklist:**

- [ ] Access login page appears before any content (step 5 ran
      before the hostname was shared).
- [ ] A non-allowed email is refused.
- [ ] Landing page renders; ADC card shows `/adc/ws`.
- [ ] SPA connects — `hello` arrives, topics populate in the
      Diagnostic view, log pane streams.
- [ ] A command round-trips (`ack` in the log pane).
- [ ] Kill `cloudflared`, restart it — SPA auto-reconnects within
      a few seconds.

**Tear-down** (a test telescope shouldn't outlive its test):

```sh
cloudflared tunnel delete sbs-telescope   # after stopping it
# then remove the DNS record in the dashboard, and delete the
# sbs Access app in Zero Trust → Applications. No orphans: every
# artifact of the test is gone when the test is.
```

## Access policy as configuration

Who may control each telescope lives in
[`deploy/access-policies.yml`](../deploy/access-policies.yml):

```yaml
account_id: "YOUR_CLOUDFLARE_ACCOUNT_ID"
session_duration: "24h"

telescopes:
  clay:
    domain: clay.chimera.observer
    allowed:
      - "*@carnegiescience.edu"
  baade:
    domain: baade.chimera.observer
    allowed:
      - "*@carnegiescience.edu"
  swope:
    domain: swope.chimera.observer
    allowed:
      - "*@carnegiescience.edu"
```

Two entry forms:

- `*@domain.tld` — whole-domain wildcard, maps to an Access
  *Emails ending in* rule. **This is the only wildcard Cloudflare
  Access supports** — `will*@x.edu` or `*@*.edu` are rejected by
  the sync script with an explanatory error.
- `person@example.org` — exact address, maps to an Access *Email*
  rule.

Entries are OR-ed. To grant a visiting astronomer access to Clay
only:

```yaml
  clay:
    domain: clay.chimera.observer
    allowed:
      - "*@carnegiescience.edu"
      - "visiting.astronomer@partner-university.edu"
```

Then re-run the sync:

```sh
uv run python deploy/sync-access-policies.py                 # all telescopes
uv run python deploy/sync-access-policies.py --telescope clay
uv run python deploy/sync-access-policies.py --dry-run       # print API payloads only
```

The script is idempotent — it finds each telescope's Access
application by domain and updates it in place, or creates it on
first run. One application per telescope covering
`<domain>` + `*.<domain>`; one *Allow* policy per application,
rebuilt from the YAML every run. An empty `allowed:` list is
refused (it would lock everyone out) unless `--allow-lockout` is
passed.

The script runs in the repo's [uv](https://docs.astral.sh/uv/)
environment (`uv sync` once, then `uv run python
deploy/sync-access-policies.py …`) and needs a
`CLOUDFLARE_API_TOKEN` environment variable — created as follows.

### Creating the API token

Use an **account-owned token** — it belongs to the observatory's
Cloudflare account, not to any individual, so it survives staff
turnover and is centrally revocable. (User-owned tokens exist but
are not used here.) Account tokens live at dashboard →
**Manage Account → Account API Tokens**; the menu is only visible
to Super Administrators — have one create it.

1. **Create Token** → scroll past the templates to
   **Create Custom Token** → **Get started** (there is no
   ready-made Access template — the custom builder is the right
   path, not a template).
2. **Token name**: something greppable, e.g.
   `access-policy-sync (chimera.observer)`.
3. **Permissions** — exactly one row, nothing else:
   - first dropdown: **Account**
   - second dropdown: **Access: Apps and Policies**
   - third dropdown: **Edit**
   (The dashboard shows *Edit*; API error messages call the same
   permission "Access: Apps and Policies Write" — they are the
   same grant.)

   There is no account-selection step: an account-owned token is
   scoped to the account it's created under, by construction.
   (The "Account Resources — Include" selector you may know from
   the *user*-token builder doesn't exist here — that selector
   only appears for user tokens, where one person can belong to
   several accounts.)
4. **Client IP Address Filtering**: *Is in* → the observatory's
   egress IP range. A leaked token is then useless off-site.
5. **TTL**: set an expiry — one year at most. Policy syncs are
   rare; re-creating the token on a calendar reminder is cheap,
   an immortal credential is not.
6. **Continue to summary** → confirm it lists exactly one
   permission, *Access: Apps and Policies: Edit*, on this account
   → **Create Token**.
7. **Copy the secret immediately** — it is shown exactly once.
   Store it in the observatory password manager (never in the
   repo, never in shell history — `export` it from the manager at
   sync time), then:

   ```sh
   export CLOUDFLARE_API_TOKEN=<the-secret>
   uv run python deploy/sync-access-policies.py --dry-run   # verify it works
   ```

The token can *only* manage Access applications and policies — it
cannot touch DNS, tunnels, or billing. Tunnel and DNS operations in
this guide authenticate separately via `cloudflared tunnel login`
(browser-interactive, no long-lived secret on disk beyond the
tunnel credential file).

**Treat the YAML as the source of truth.** Dashboard edits to
these applications will be overwritten by the next sync. Review
changes to `access-policies.yml` like code — each entry is a
person who can command a telescope.

## Gateway releases

lco-ansible installs the gateway from a git checkout at
`gateway_version`. A production host pins a release tag, never a
branch.

| Tag | Date | Deployment |
|---|---|---|
| `v1.0.0` | 2026-12-18 | `deployments/clay.yml`: the gateway on `instmike` with ADC alone, on 127.0.0.1:8080, no tunnel |
| `v1.0.1` | 2026-12-18 | The same deployment, opened to the LAN and the VPN: pages over plain http connect through the gateway, static files reach other machines with their headers, and ADC's engineering-mode sign shows on the web page |

## Troubleshooting

Symptoms seen on real deployments, worst-first:

| Symptom | Cause | Fix |
|---|---|---|
| Site loads with **no login page** | Access application not applied — the tunnel is up but the policy sync never ran | Run `uv run python deploy/sync-access-policies.py --telescope <t>`; verify with `curl -sI https://<host>/` → expect `302` to `<team>.cloudflareaccess.com` |
| API calls fail `access.api.error.not_enabled` | Zero Trust never onboarded on the account | One-time account configuration, step 1 |
| Login page only offers **Cloudflare account** sign-in | The default Cloudflare IdP is still active and Google isn't (or isn't the only) login method | Zero Trust → Integrations → Identity providers: add Google, remove the rest |
| Sync fails `403` on `/access/apps` with a correct-looking token | Token permission is one of the near-namesakes (`Access: Apps`, `Access: Policies`) instead of the combined grant | Token needs exactly **Access: Apps and Policies → Edit** |
| Browser console: `WebSocket connection to 'wss://localhost/ws' failed` (or any stale behaviour that survives a force-reload) | Cloudflare's **edge** cached old `.js` (~2 h default TTL. `.html` is not cached, so the page looks current while its modules are stale) | Zone → Caching → Configuration → **Purge Everything**. `gateway.py` and `server.py` send `Cache-Control: no-store`. When something else serves the SPA without that header, it can happen again |
| `wss://` fails TLS: `sslv3 alert handshake failure` | A multi-level hostname (`adc.sbs.chimera.observer`) crept back in — Universal SSL covers one label only | Instruments are paths (`/adc/ws`), never sub-subdomains |
| HTTP `530` from the site | Tunnel not running / not serving that hostname | `cloudflared tunnel run <name>` (or check the launchd service); `cloudflared tunnel ingress validate` |
| WS connects on one instrument but not another | Behind a tunnel VM: no rule for that instrument's path, or the VM cannot reach its Mac. Anywhere: its Cocoa app isn't running | On the VM, check the rules and the route to the Mac. On the Mac, `curl http://127.0.0.1:8080/healthz` shows whether the gateway reaches the app |

## Failure modes

- **Tunnel process dies** — the local Cocoa GUI is unaffected;
  remote SPAs show "disconnected" and auto-reconnect (2 s backoff)
  once the tunnel is back. launchd restarts it automatically.
- Tunnel VM down: no Mac of the site can be reached from outside.
  The apps and the gateways keep running, and so does local use on
  each Mac.
- One Mac unreachable from the VM: only that Mac's paths fail, with a `502` from
  cloudflared.
- **Cloudflare edge incident** — same as above. For critical runs,
  keep the observatory-VPN path documented as a fallback.
- **IdP outage** — sessions with valid cookies keep working until
  the TTL expires; new logins fail until the IdP recovers.

## Cost

Free for up to 50 Zero Trust users; bandwidth through the tunnel is
included. The `logs` topic is the chattiest stream and is rate-capped
at 100 entries/s server-side, so sustained bandwidth stays trivial.
