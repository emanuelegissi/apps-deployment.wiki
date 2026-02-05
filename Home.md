Welcome to the apps-deployment wiki!

## Setup LAN

Remove proxy auth for apps server.
Add DNS links to apps, dex, grist, n8n addresses.

## Install debian 13 server

hostname: apps
domain: ss.dipvvf.it
ip: 192.168.2.201
netmask: 255.255.0.0
routing: 192.168.0.1
dns: 192.168.1.21 192.168.1.22
proxy: http://proxy.ss.dipvvf.it

## Set the static ip address and proxy

https://www.rosehosting.com/blog/how-to-configure-a-static-ip-address-on-debian-13
https://www.server-world.info/en/note?os=Debian_13&p=squid&f=2

## Install prerequisites on Debian 13

```bash
sudo apt update
sudo apt install -y podman
podman --version
```
Quadlets are handled by Podman’s systemd generator; you place `.container` and `.network` files and run `systemctl daemon-reload` to generate standard units.

## Create directory layout

```bash
sudo mkdir -p \
  /opt/apps/config/caddy \
  /opt/apps/config/dex \
  /opt/apps/config/grist \
  /opt/apps/persist/caddy/data \
  /opt/apps/persist/caddy/config \
  /opt/apps/persist/dex \
  /opt/apps/persist/grist

sudo chown -R root:root /opt/apps
sudo chmod -R 755 /opt/apps
```

## Create the Podman network quadlet

Create `/etc/containers/systemd/apps.network`:

```bash
[Unit]
Description=Podman network for app stack (Grist/Dex/Caddy)

[Network]
NetworkName=apps
Driver=bridge
```

The generated unit name will be apps-network.service.

You do not enable the `.network` file directly; systemd enables the generated `.service`.

## Dex configuration as OIDC provider for Grist

### Generate a bcrypt password hash, for Dex local password DB

Install htpasswd tool and generate a bcrypt hash:

```
sudo apt install -y apache2-utils
echo -n 'ChangeMeStrongPassword' | htpasswd -BinC 12 admin | cut -d: -f2
```

This produces a bcrypt hash suitable for Dex static passwords.

Also create a UUID for the user, Dex expects a stable userID):

`uuidgen`

### Write Dex config file

Create `/opt/apps/config/dex/config.yaml`:

```
issuer: https://dex.lan

storage:
  type: sqlite3
  config:
    file: /data/dex.db

web:
  http: 0.0.0.0:5556

# Enable the built-in password database
enablePasswordDB: true

staticPasswords:
  - email: "admin@lan"
    # Use the bcrypt hash you generated
    hash: "$2y$12$REPLACE_WITH_YOUR_BCRYPT_HASH"
    username: "admin"
    userID: "REPLACE_WITH_YOUR_UUID"

staticClients:
  - id: grist
    name: "Grist"
    secret: "REPLACE_WITH_A_LONG_RANDOM_SECRET"
    redirectURIs:
      - "https://grist.lan/oauth2/callback"
```

Why these fields: issuer is what Grist uses as the OIDC issuer URL.
Dex listens HTTP internally on :5556; Caddy provides HTTPS on dex.lan.
redirectURIs must match the Grist OIDC callback path.

Generate the client secret:

`openssl rand -base64 48`


