# Debryon APT Repository

Official GPG-signed APT repository for **Debryon Desktop Shell (`debryon-shell`)** over-the-air (OTA) updates on Debian 13 (`trixie`).

## Configuration (pre-configured on all Debryon OS systems)

```bash
curl -fsSL https://raw.githubusercontent.com/rakinthegreat/debryon-apt/main/debryon.gpg \
  | sudo tee /usr/share/keyrings/debryon-archive-keyring.gpg >/dev/null

echo "deb [arch=amd64 signed-by=/usr/share/keyrings/debryon-archive-keyring.gpg] https://raw.githubusercontent.com/rakinthegreat/debryon-apt/main stable main" \
  | sudo tee /etc/apt/sources.list.d/debryon.list

sudo apt-get update && sudo apt-get install -y debryon-shell
```
