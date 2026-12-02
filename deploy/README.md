# Hosting Set Check on Redbox

Set Check runs as a Next.js server in an Incus container called `setcheck` on
Redbox, published through a Cloudflare Tunnel. Supabase (the database and
cover storage) stays in the cloud. Redbox pulls `main` nightly and deploys it
if it changed. Nothing connects into Redbox from outside.

```
visitor ──https──▶ Cloudflare ◀──outbound tunnel── cloudflared ─▶ next start 127.0.0.1:3000
                                                     (setcheck container on Redbox)
browser ──────────────────────────────▶ Supabase (queries, cover images)
```

Redbox is at the RoleModel office, so the container can't reach any private
address. If the app were compromised, it could reach the internet and nothing
on the office network.

## What's where

| Thing | Where |
|---|---|
| Container | `setcheck` on Redbox: Arch, 2 CPUs, 3 GiB memory, 20 GiB disk, starts on boot, low CPU and disk priority |
| Network block | Incus ACL `setcheck-egress` on the container's `eth0` |
| App | `/srv/setcheck/current`, which links to the live release in `/srv/setcheck/releases/` |
| Repo clone | `/srv/setcheck/repo`, pulled with the read-only deploy key `setcheck-redbox` |
| Secrets | `/srv/setcheck/shared/.env`, readable only by the `setcheck` user |
| Services | `setcheck.service` (the app), `setcheck-deploy.timer` (nightly deploy), `cloudflared.service` (the tunnel) |
| Tunnel | `setcheck`, config in `/etc/cloudflared/config.yml` |
| DNS and edge | Cloudflare account signed in with the Category 5 Google login, zone `setcheck.app` on the free plan |
| Domain registration | Bought through Vercel (registrar Name.com). Renews 2027-04-10 |

`www.setcheck.app` is the main address. Cloudflare redirects `setcheck.app/*` to
it with a 301, which matches how Vercel served the site.

## Day to day

Run these inside the container (`incus exec setcheck -- bash` on Redbox).

| Task | Command |
|---|---|
| Deploy now if `main` moved | `systemctl start setcheck-deploy.service` |
| Rebuild the current commit | `sudo -u setcheck /srv/setcheck/current/deploy/deploy.sh --force` |
| Deploy logs | `journalctl -u setcheck-deploy -n 100` |
| App logs | `journalctl -u setcheck -f` |
| Tunnel logs | `journalctl -u cloudflared -f` |
| What's live | `cat /srv/setcheck/current/.deployed-sha` |
| Next nightly run | `systemctl list-timers setcheck-deploy.timer` |
| Roll back by hand | `ln -sfn /srv/setcheck/releases/<older> /srv/setcheck/current && systemctl restart setcheck` |
| Change a secret | Edit `/srv/setcheck/shared/.env`, then rebuild if it's a `NEXT_PUBLIC_*` value, otherwise `systemctl restart setcheck` |

The nightly run is at 03:30 Eastern, plus up to 15 minutes of random delay. If
the build fails, the live release is left alone. If the new release fails its
health check, the script switches back to the previous one. Either way, the
deploy unit ends up `failed`, which `systemctl --failed` shows. The last three
releases are kept.

## Rebuilding from scratch

These are the steps that built the current setup, in order. Run them on Redbox
unless a step says otherwise.

### 1. Container and network block

```sh
incus launch images:archlinux setcheck \
  -c limits.cpu=2 -c limits.memory=3GiB -c limits.processes=2000 -c boot.autostart=true \
  -c raw.lxc='lxc.cgroup2.cpu.weight=20
lxc.cgroup2.io.weight=20'
incus config device override setcheck root size=20GiB

incus network acl create setcheck-egress
for cidr in 10.0.0.0/8 172.16.0.0/12 192.168.0.0/16 100.64.0.0/10 169.254.0.0/16 fc00::/7 fe80::/10; do
  incus network acl rule add setcheck-egress egress action=reject destination=$cidr state=enabled
done
incus config device override setcheck eth0 \
  security.acls=setcheck-egress \
  security.acls.default.egress.action=allow \
  security.acls.default.ingress.action=allow
incus restart setcheck
```

DHCP and DNS through the bridge still work with the block on. Incus allows
them automatically. Check that the internet works and that private addresses
don't, comparing each one against what Redbox itself can reach:

```sh
incus exec setcheck -- getent hosts github.com
incus exec setcheck -- bash -c 'exec 3<>/dev/tcp/1.1.1.1/443 && echo internet ok'
for t in 10.0.0.1:80 10.154.155.1:22; do
  incus exec setcheck -- timeout 4 bash -c "exec 3<>/dev/tcp/${t%:*}/${t#*:}" && echo "OPEN $t" || echo "blocked $t"
done
```

### 2. Packages

```sh
incus exec setcheck -- bash
pacman-key --init && pacman-key --populate archlinux
cat > /etc/pacman.d/mirrorlist <<'EOF'
Server = https://geo.mirror.pkgbuild.com/$repo/os/$arch
Server = https://mirror.rackspace.com/archlinux/$repo/os/$arch
Server = https://mirrors.kernel.org/archlinux/$repo/os/$arch
EOF
pacman -Syu --noconfirm --needed git nodejs npm curl cloudflared sudo openssh bind
npm i -g pnpm@10
sed -i 's/^#IgnorePkg *=.*/IgnorePkg = nodejs/' /etc/pacman.conf
node -v   # must match .node-version (26.x)
```

- **Mirrors:** the default kernel.org mirror stalled during setup, so the
  mirror list has two others ahead of it.
- **pnpm:** it comes from npm because Arch's `pnpm` package is version 12, and
  the lockfile is pnpm 10's.
- **Node:** `IgnorePkg` stops `pacman -Syu` from moving Node past the version
  in `.node-version`. To upgrade Node deliberately, run
  `pacman -S nodejs` and answer yes when it warns about `IgnorePkg`.

### 3. User, deploy key and clone

```sh
useradd --system --create-home --home-dir /srv/setcheck --shell /bin/bash setcheck
sudo -u setcheck mkdir -p /srv/setcheck/releases /srv/setcheck/shared
sudo -u setcheck mkdir -m 700 -p /srv/setcheck/.ssh
sudo -u setcheck ssh-keygen -q -t ed25519 -N '' -f /srv/setcheck/.ssh/id_ed25519 -C setcheck-redbox
sudo -u setcheck bash -c 'ssh-keyscan -t ed25519 github.com > /srv/setcheck/.ssh/known_hosts'
cat /srv/setcheck/.ssh/id_ed25519.pub
```

Add the public key as a deploy key, with write access off. From any machine
with `gh`:

```sh
gh repo deploy-key add id_ed25519.pub -R Category-5/set-check --title "setcheck-redbox (read-only)"
```

Deploy keys must be allowed at the organization level. Category-5 had them
turned off, and GitHub rejects the key with "Deploy keys are disabled for this
repository" until an org admin enables them in the organization settings.

```sh
sudo -u setcheck git clone git@github.com:Category-5/set-check.git /srv/setcheck/repo
```

### 4. Secrets

Create `/srv/setcheck/shared/.env` with every key from `.env.example`, then run
`chown setcheck:setcheck` and `chmod 600` on it. Notes:

- `SUPABASE_SERVICE_ROLE_KEY` takes the `sb_secret_…` key. The project uses
  Supabase's new API keys, and the old JWT service role key isn't set anywhere.
- Keep `ANALYTICS_SALT` the same across rebuilds, or each visitor gets counted
  again as new on the day it changes.
- There are no Tidal keys yet, so Tidal link lookup is off until
  `TIDAL_CLIENT_ID` and `TIDAL_CLIENT_SECRET` are added.

### 5. Services and first deploy

```sh
cd /srv/setcheck/repo
install -m 0644 deploy/systemd/setcheck.service deploy/systemd/setcheck-deploy.service \
  deploy/systemd/setcheck-deploy.timer /etc/systemd/system/
install -m 0440 deploy/sudoers.d/setcheck /etc/sudoers.d/setcheck && visudo -c
systemctl daemon-reload
systemctl enable setcheck.service

sudo -u setcheck NODE_OPTIONS=--max-old-space-size=2048 bash /srv/setcheck/repo/deploy/deploy.sh --force
systemctl enable --now setcheck-deploy.timer
```

The first build took about 20 seconds, and the running app uses about 55 MB of
memory.

### 6. Try it before touching DNS

A quick tunnel gives a temporary `trycloudflare.com` address that needs no
account or DNS:

```sh
systemd-run --unit=setcheck-quicktunnel cloudflared tunnel --no-autoupdate --protocol http2 --url http://127.0.0.1:3000
journalctl -u setcheck-quicktunnel | grep -o 'https://[a-z0-9-]*\.trycloudflare\.com'
```

Check these on the temporary address:
- A playlist page and a song page.
- Song search.
- A cover upload on a throwaway playlist.
- `/stats` with the password.

Then stop it with `systemctl stop setcheck-quicktunnel`.

### 7. Cloudflare

In the Cloudflare dashboard:

1. **Add the site.** Choose Add a site → Connect a domain → `setcheck.app` →
   Free. Delete every imported record, because the imported records point at
   the old host.
2. **Add the redirect.** Under Rules → Redirect Rules, create a wildcard rule:
   - From: `https://setcheck.app/*`
   - To: `https://www.setcheck.app/${1}`
   - Status 301, with "Preserve query string" checked.
3. **Turn on HTTPS.** Under SSL/TLS → Edge Certificates, turn on "Always Use
   HTTPS".

Then, inside the container:

```sh
cloudflared tunnel login     # prints a URL: open it signed in to Cloudflare, pick setcheck.app
cloudflared tunnel create setcheck
id=<tunnel id it printed>
mkdir -p /etc/cloudflared
install -m 600 ~/.cloudflared/$id.json /etc/cloudflared/
sed "s/TUNNEL_ID/$id/g" /srv/setcheck/repo/deploy/cloudflared/config.yml > /etc/cloudflared/config.yml
cloudflared tunnel --config /etc/cloudflared/config.yml ingress validate
for h in setcheck.app www.setcheck.app staging.setcheck.app; do cloudflared tunnel route dns setcheck $h; done
cloudflared service install
systemctl enable --now cloudflared
journalctl -u cloudflared | grep 'Registered tunnel connection'
```

### 8. Nameservers

Set the domain's nameservers to the two that Cloudflare assigned. For the
current zone, those are `morgan.ns.cloudflare.com` and `shubhi.ns.cloudflare.com`.

The domain was bought through Vercel, so this change is made in the Vercel
account that owns it: Domains → setcheck.app → Nameservers. Editing the DNS
records there does nothing. To check that the change reached the registry:

```sh
dig +norec NS setcheck.app @ns-tld1.charlestonroadregistry.com
```

The site keeps working while the change spreads. Visitors whose DNS still
answers with the old nameservers reach Vercel, and the rest reach Redbox.
Cloudflare issues the HTTPS certificate only after the zone turns active, so
the first few minutes after that can show certificate errors.

After a day or two with no problems, delete the Vercel project and its Blob
store. Moving the domain registration out of Vercel can wait until renewal.
