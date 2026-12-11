# Deploy a CAIT internal Probe (Docker)

The Probe lets CAIT run an **internal-network** assessment from inside your
network, safely:

- **Outbound-only.** It dials CAIT over an encrypted mTLS channel and listens on
  nothing — no inbound ports, no VPN into your LAN, no firewall changes.
- **No secrets to hold.** There's no AI/model key on the box; the brain runs on
  CAIT. The Probe is a thin executor.
- **Scope-locked.** It only runs CAIT-authorised tools against the IP ranges
  authorised for your engagement — enforced on the Probe itself and on CAIT.
- **You can stop it any time:** `docker compose down`, and `docker volume rm`
  to wipe its identity.

## Your probe in 3 steps
1. **Get a code** — your CAIT contact gives you a one-time enrolment code.
2. **Configure** — `cp .env.example .env`, then paste the code into `ENROLL_CODE=`.
3. **Run** — `docker compose up -d`. The probe enrols itself and connects.

That's it. It's outbound-only, holds no secrets, and `docker compose down` stops
it any time. The rest of this page is detail and troubleshooting.

## Requirements
- A Linux host on the internal network with **Docker** + the **compose** plugin.
- Outbound HTTPS/WSS to `*.c360red.com` (443). No inbound rules needed.
- A **one-time enrolment code** from CAIT (your CAIT contact issues it).

## Deploy (3 steps)
```bash
# 1. Get these two files (docker-compose.yml + .env.example) onto the host.
cp .env.example .env

# 2. Paste the enrolment code CAIT gave you into .env (ENROLL_CODE=…),
#    and optionally set PROBE_LABEL.
nano .env

# 3. Start it.
docker compose up -d
```
On first boot the Probe generates its own key, redeems the code for a client
certificate (the **private key never leaves the host**), and connects. The cert
persists in the `cait-probe-identity` volume, so it won't re-enrol on restart.

## Verify
```bash
docker compose logs -f probe
```
Look for the engine URL, the probe id, and an `enrolled` / `connected` line.
CAIT staff will also see the probe come online in the portal. After it's
connected you can blank `ENROLL_CODE` in `.env` (it's already redeemed).

## Updating
```bash
docker compose pull && docker compose up -d
```

## Removing
```bash
docker compose down            # stop
docker volume rm $(docker compose config --volumes | sed 's/^/deploy_/')  # wipe identity
```
(Then tell CAIT so they can revoke the probe.)

## Troubleshooting
- **`no auth configured`** — `ENROLL_CODE` is empty and there's no stored cert
  yet. Paste the code and `docker compose up -d` again.
- **`code expired` / `invalid code`** — ask CAIT for a fresh code.
- **No raw-socket permission / scans fail** — the host must allow
  `NET_RAW`/`NET_ADMIN` (already requested in the compose file); some hardened
  hosts block added capabilities.
- **Can't reach the engine** — confirm outbound 443 to `*.c360red.com` is open.

Questions? Contact your CAIT representative.
