

# First deploy (on the server)

### Prerequisite
- install [UV](https://docs.astral.sh/uv/getting-started/installation/)
- add uv to path if `uv --version` gives error and uv is already installed.
- 

```bash
# SSH in
ssh -i your-key.pem ubuntu@<IP_ADDRESS>

# Run one-time setup
git clone https://github.com/ayman-tech/sway.git
cd sway
bash deploy/setup.sh

# Fill in env vars
cp apps/api/.env.example apps/api/.env
nano apps/api/.env                          # paste real values

cp apps/web/.env.production.example apps/web/.env.production
nano apps/web/.env.production               # paste real values

# Install deps + build
make install
make build-web

# Register services
sudo cp deploy/sway-api.service deploy/sway-web.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now sway-api sway-web

# Configure Caddy
sudo cp deploy/Caddyfile /etc/caddy/Caddyfile
sudo systemctl reload caddy
```
Caddy will automatically get SSL certificates for both domains the first time a request hits each one.

# Every future deploy

```bash
cd /home/ubuntu/sway
make deploy        # pulls, builds, restarts both services
make logs-api      # tail API logs
make logs-web      # tail web logs
```
One thing to do in Google Cloud Console before going live: add https://api.sway.aymanai.com/integrations/google/callback as an authorized redirect URI, since the current one is localhost:8000.