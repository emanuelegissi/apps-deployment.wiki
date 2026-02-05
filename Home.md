Welcome to the apps-deployment wiki!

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
  /opt/apps/persist/caddy/data \
  /opt/apps/persist/caddy/config \
  /opt/apps/persist/dex \
  /opt/apps/persist/grist

sudo chown -R root:root /opt/apps
sudo chmod -R 755 /opt/apps
```

