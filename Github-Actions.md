## One-time setup

**1. Create a deploy SSH key (locally or anywhere; do not commit it):**
```bash
ssh-keygen -t ed25519 -C "github-deploy-sway" -f sway_deploy -N ""
```
Append the public half `sway_deploy.pub` to ~/.ssh/authorized_keys for the deploy user on the box.
You'll paste the private half `sway_deploy` into the secret below.

**2. Add repo secrets**

(GitHub → repo Settings → Secrets and variables → Actions → New repository secret):

Secret | Value
-- | --
DEPLOY_HOST | instance public IP / hostname
DEPLOY_USER | SSH user (e.g. ubuntu)
DEPLOY_SSH_KEY | contents of the private sway_deploy file
DEPLOY_PATH | absolute path to the repo on the box (where make deploy runs)
DEPLOY_PORT | only if SSH isn't on 22

**3. Allow passwordless sudo for the restart**

`make deploy` ends with `sudo systemctl restart sway-api sway-web`, which would hang waiting for a password over non-interactive SSH. On the box:
```bash
echo "$USER ALL=(root) NOPASSWD: /usr/bin/systemctl restart sway-api sway-web" | sudo tee /etc/sudoers.d/sway
sudo chmod 440 /etc/sudoers.d/sway
```
(Use the deploy user's name; confirm the systemctl path with `which systemctl`.)

4. Firewall — make sure the instance security group allows inbound SSH. GitHub-hosted runners use rotating IPs, so this means SSH open to the internet (key-only auth is your protection). If you'd rather not expose port 22, the self-hosted-runner option avoids it entirely — say the word and I'll switch.