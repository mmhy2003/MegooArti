# Installation

MegooArti is installed with Docker Compose. Its images are pulled from GitHub's
registry, `ghcr.io/mmhy2003/megooarti-backend` and `ghcr.io/mmhy2003/megooarti-frontend`;
an installation runs from this repository, or from just three of its files:
`docker-compose.yml`, `gateway/Caddyfile` and `.env.example`, laid out as they are
here. It needs Docker with Compose (`docker compose`, version 2.1.1 or
later, which has `up --wait`), and nothing else: the database is one of its
containers.

## What runs

Compose starts four containers: the database (PostgreSQL), the backend, the frontend,
and a gateway (Caddy) that is the one published address, on port 80, and sends each
request to the backend or the frontend. The gateway speaks plain HTTP: as it is, it is
for development and testing. In production, put
[your own reverse proxy](#behind-your-own-reverse-proxy), with TLS, in front of it or
in its place.

What an installation holds is in two volumes: the database's, and the backend's data
directory (`/var/lib/megooarti`), which has the blob stores, where file content is
kept, and the key that stored secrets are sealed with.
[Backup and restore](backup.md) copies both.

## Before the first start

```bash
cp .env.example .env
```

and choose, in `.env`:

- **`MEGOOARTI_DB_PASSWORD`**, the database's password. Nothing starts without it. It
  is set when the database is first made: changing it later changes nothing in a
  database that exists.
- **`MEGOOARTI_HTTP_PORT`**, if the gateway is not to be at port 80: where something
  on this machine has port 80 already, or under rootless Docker, which may not
  publish a port below 1024. `MEGOOARTI_HTTP_PORT=8080` puts it at port 8080.
- **`MEGOOARTI_DB_PORT`**, if something on this machine has port 5432 already: the
  database is published there, on `127.0.0.1` only, and nothing starts while the port
  is taken.
- **`MEGOOARTI_SECRET_KEY`**, if you want to keep the key that seals stored secrets
  yourself. Without it the backend makes one in its data directory.

[Configuration](configuration.md) has every variable.

### Choosing a version

Without `MEGOOARTI_VERSION`, an installation runs `latest`, the newest
[release](https://github.com/mmhy2003/MegooArti/releases), and `docker compose pull`
moves it to the next one. To upgrade only when you choose to, pin a release in `.env`
(`MEGOOARTI_VERSION=0.1.0`): [Upgrading](upgrade.md) then means changing it.

## Starting

```bash
docker compose pull
docker compose up --detach --wait
curl http://localhost/api/v1/status/ready
```

The last command prints `{"status":"ok","checks":{"database":"ok","schema":"ok"}}`.
The web UI is at <http://localhost>, and the API's documentation at
<http://localhost/api/docs>.

A new installation has one blob store, `default`, and no repository:
[Repositories](repositories.md) makes the first.

`docker compose down` stops and removes the containers and keeps what they hold.
`docker compose down --volumes` destroys that too.

The containers start again by themselves after a crash, and after a reboot of the host
once the Docker service starts, which it must be set to do at boot. A container stopped
with `docker compose stop` stays stopped, a reboot included, until `docker compose
start` or `up`.

## First sign-in

On first start MegooArti creates the `admin` account with a random password, writes it
to `admin.password` in the data directory, and logs it once:

```bash
docker compose exec backend cat /var/lib/megooarti/admin.password
```

In Git Bash on Windows, write the path with two slashes at its start
(`//var/lib/megooarti/admin.password`): Git Bash makes a Windows path of it otherwise.
The password is also in the line of `docker compose logs backend` that says
`initial_admin_password`.

Sign in with it, as `admin`, at <http://localhost>. You must then choose a new
password, after which the file is deleted. The same with `curl`:

```bash
curl -c cookies.txt -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<the generated password>"}' \
  http://localhost/api/v1/auth/login

curl -b cookies.txt -X PUT -H 'Content-Type: application/json' \
  -H 'X-CSRF-Token: <the csrf_token of the first answer>' \
  -d '{"current_password":"<the generated password>","new_password":"<one of your own>"}' \
  http://localhost/api/v1/me/password
```

The first answer contains a `csrf_token`. Requests that use the session cookie and
change anything must send it in an `X-CSRF-Token` header, as the second does. The
second answers `204`, with nothing in it. Until the password has been changed, every
other request as `admin` is refused with `403 password_change_required`, with the
session and with the password alike.

### When admin cannot sign in

If the password of `admin` is lost, or `admin` was disabled, or sign-in is blocked
after too many failures, whoever runs the containers can let it in again:

```bash
docker compose exec backend python -m megooarti.security.reset_admin
```

(`make reset-admin` says the same.) It prints a new random password, and writes it to
`admin.password` as at the first start. `admin` is made active again, its sessions
end, every sign-in block is lifted, for every name and address, and it must choose a
new password at the next sign-in. The audit log records the change as the system's.
It does not change the roles of `admin`. It needs a database at the version of the
backend: start the backend once after an upgrade before running it.

## The base URL

MegooArti gives its own address to clients: in the links of an npm package document,
in the address a container client is sent to for signing in, in what the web UI
offers to copy. It takes that address from each request unless the **base URL** is
set, and then from that.

Set it whenever clients reach MegooArti through something that changes the address:
your own reverse proxy, a load balancer, another name. It is set on the System page
of the web UI, or:

```bash
curl -u admin -X PUT -H 'Content-Type: application/json' \
  -d '{"base_url":"https://repo.example.com"}' \
  http://localhost/api/v1/settings/base-url
```

It is an `http` or `https` address without a user name, a password, a query or a
fragment. MegooArti has to be at the root of its host: a base URL with a path does
not make the web UI, or the Docker registry, work under that path.

## Behind your own reverse proxy

One address serves everything, and each request goes to the right service:

| Path | To | What it is |
| --- | --- | --- |
| `/api/` | backend, port 8000 | The REST API and its documentation |
| `/repository/` | backend, port 8000 | Maven, npm, PyPI, APT, YUM, apk and Raw repositories |
| `/v2/` | backend, port 8000 | The Docker registry |
| `/mcp` | backend, port 8000 | The MCP server, for AI agents |
| `/.well-known/` | backend, port 8000 | How AI agents find where to sign in with OAuth |
| `/oauth/` | backend, port 8000 | Where they register, and trade a code for tokens |
| everything else | frontend, port 3000 | The web UI |

[gateway/Caddyfile](../gateway/Caddyfile) does that: it is what Compose runs, and
the real-client tests of this project (Maven, npm, pip, Docker and a browser) pass
through it. It speaks plain HTTP, so something of yours terminates TLS, in one of two
places.

**In front of the gateway.** This is what the Compose file is made for, and nothing
in it changes. Your proxy sends every request to the gateway's port, and:

1. The gateway is published where only your proxy reaches it. For a proxy on the
   same machine, `MEGOOARTI_HTTP_PORT=127.0.0.1:8080` in `.env` publishes it on that
   machine alone.
2. Your proxy is trusted: add its address (or its network) under Administration,
   Authentication, Trusted proxies, or at `PUT /api/v1/settings/trusted-proxies`. The
   gateway adds the address it sees to `X-Forwarded-For`, and the backend reads it from
   the right, past the gateway and the proxies you trust: the client is the first
   address that is not one. Until your proxy is trusted, every client has its address:
   all of them share one limit of failed sign-ins, and the log names the proxy for
   each. What a client writes in `X-Forwarded-For` itself is never believed.
3. For the backend to know that clients came by HTTPS, the gateway passes on what your
   proxy says: remove this line from `gateway/Caddyfile`,

   ```caddy
   header_up X-Forwarded-Proto {scheme}
   ```

   and Caddy sends on the `X-Forwarded-Proto` your proxy sets (it trusts every peer
   with it). Then run `docker compose up --detach --force-recreate gateway`. Or set
   the [base URL](#the-base-url), from which the backend writes its addresses.

**In the gateway's place.** Your proxy does what the gateway does, by the table
above. The Compose file has to be changed for that: it publishes neither the backend
nor the frontend, and your proxy must reach both, while nothing else may. It also
sets `MEGOOARTI_FORWARDED_ALLOW_IPS` to `*` on the backend, which is right only
while nothing but the gateway reaches the backend: set it to the address your
proxy's requests come from.

Either way, your proxy must do what the gateway does towards the backend:

- **Pass the path on exactly as it was sent.** An npm scope arrives as an encoded
  slash (`@scope%2fname`) and must stay one. In Caddy that means no `rewrite`, `uri`
  or `handle_path` (in nginx, `proxy_pass` with no path after the address).
- **Put no limit on the size of a body**, and do not buffer it: an artifact can be
  gigabytes, and goes to the backend as it arrives. Caddy does both by default: set
  no `max_size` and no `request_buffers` (in nginx, `client_max_body_size 0` and
  `proxy_request_buffering off`). Do not buffer answers either: `flush_interval -1`
  (in nginx, `proxy_buffering off`).
- **Wait long enough.** A proxy repository may take minutes to fetch a large file
  from its remote before the first byte comes back: `response_header_timeout`,
  `read_timeout` and `write_timeout` of `600s` in the `http` transport (in nginx,
  `proxy_read_timeout 600s` and `proxy_send_timeout 600s`).
- **Speak HTTP/1.1 to the backend**, so that a body of unknown length can be passed
  on as it arrives. Caddy does by default (in nginx, `proxy_http_version 1.1`).
- **Send `Host`, `X-Forwarded-For` and `X-Forwarded-Proto`.** The backend writes
  the addresses it gives to clients (tarball links, the registry's token address)
  from them, unless the base URL is set in the system settings. It believes them
  only from the addresses in `MEGOOARTI_FORWARDED_ALLOW_IPS`. Caddy sends all three,
  `Host` as the client sent it; the gateway sets `X-Forwarded-Proto` to its own
  scheme (`header_up X-Forwarded-Proto {scheme}`). In nginx that is
  `proxy_set_header` for each, with `$http_host`, `$proxy_add_x_forwarded_for` and
  `$scheme`.
- **Add the address you see to `X-Forwarded-For`**, as the gateway does. Without
  `trusted_proxies`, Caddy replaces the header with the address it sees: the gateway
  trusts every peer with it (`trusted_proxies static 0.0.0.0/0 ::/0`) so that it is
  added to instead (in nginx, `$proxy_add_x_forwarded_for`). The backend reads it from
  the right, past the trusted proxies only: the address before the first one it does
  not trust is the client's, by which it counts failed sign-ins and which it logs.
  Trust the proxies in front of yours under Administration, Authentication, Trusted
  proxies.
- **Terminate TLS**, and add `Strict-Transport-Security` if you want it. The frontend
  leaves compression to you as well.

Clients reach one address and no other. Do not let them at the backend's or the
frontend's own port beside it: the session cookie and the content security policy
assume one origin, and the backend of the Compose file believes whatever reaches it
about who is calling.

## Before it faces a network

- **Use HTTPS.** The session cookie is marked `Secure`: over plain HTTP from another
  machine nobody can sign in to the web UI. Maven and container clients refuse plain
  HTTP to any host but `localhost` as well.
- **Signing in is limited by user name and by address**: five failures within fifteen
  minutes stop further attempts for that name, from anywhere, until the window ends.
  Whoever can reach the sign-in can therefore keep a name, `admin` included, out of
  the web UI by guessing at it. Five failures from one address, whatever the names,
  stop every sign-in with a password from that address for as long
  (`429 too_many_attempts`, with a `Retry-After` header). Clients that share an
  address share that limit: behind one NAT, behind a proxy that does not say who
  they are, and under Docker Desktop, where the gateway sees one address for every
  client. An API token is never refused by this limit.
- **A page on another site cannot make a visitor's browser change anything**, signing
  in included. A page on a sibling of your host's name (`other.example.com` beside
  `repo.example.com`) counts as the site itself, as browsers have it: do not serve
  what you do not trust from one.
- **The API's description is open**: `/api/docs` and `/api/v1/openapi.json` answer
  anyone who can reach the server. They say what the API looks like, and nothing of
  what an installation holds.
- **A proxy repository fetches from whatever address it is given**, by whoever may
  set up repositories. If you proxy remotes you do not trust, restrict the server's
  outbound network access as well: [Repositories](repositories.md#proxy-repositories)
  says what is and is not checked.
