# Install Docker in a Debian VM on Proxmox

HomeLabCipher · Episode 17

Start with a fresh Debian 13 VM on your LAN. You’ll run nginx in Docker, open a custom webpage from Windows, then replace the container and see what happens to the file. Use one block at a time and wait for it to finish.

## 1. Get the VM ready

If SSH and sudo already work, go to step 2. In a new Debian installation, select **SSH server** under **Software selection**. Leave the root password blank and set a password for the first ordinary user to give that user sudo access.

Already installed? Open **Proxmox → your Debian VM → Console**, sign in with your normal user, and check sudo. A successful check returns to the prompt.

```bash
sudo -v
```

If your normal user lacks sudo and you set a root password during installation, run this command and enter that root password.

```bash
su -
```

At the root prompt, replace YOUR_DEBIAN_LOGIN with your normal Debian username.

```bash
apt update && apt install -y sudo && usermod -aG sudo YOUR_DEBIAN_LOGIN
```

Run `exit` to leave the root shell. Log out of your normal user session and sign back in. If you skipped the SSH server selection, run this in the Debian VM console with your sudo-enabled account.

```bash
sudo apt update && sudo apt install -y openssh-server && sudo systemctl enable --now ssh
```

## 2. Connect from Windows

Look for the guest’s LAN IPv4 address in **Proxmox → your VM → Summary**. If it’s missing, run the following in the Debian VM console. Use the LAN address without its slash suffix.

```bash
ip -br -4 addr
```

In **Windows PowerShell**, replace YOUR_USER with your Debian username and VM_IP with that LAN address.

```powershell
ssh YOUR_USER@VM_IP
```

On the first connection, Windows may show an ED25519 fingerprint. Run this in the trusted **Debian VM console** and compare the SHA256 values before accepting. If the prompt specifies a different algorithm, check its matching host public key.

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

After SSH login, run this in the **Debian SSH session**. Expect the guest hostname, such as `docker-host`. If you see the Proxmox node name, reconnect to the VM before continuing.

```bash
hostname
```

## 3. Install Docker inside Debian

Check for curl. If a version appears, continue with the download.

```bash
curl --version
```

Only if curl is missing:

```bash
sudo apt update && sudo apt install -y ca-certificates curl
```

Download Docker’s convenience script for this fresh lab VM and preview the planned steps.

```bash
cd ~ && curl -fsSL https://get.docker.com -o get-docker.sh && sudo sh ./get-docker.sh --dry-run
```

Run the downloaded installer and wait for the prompt.

```bash
sudo sh ~/get-docker.sh
```

Check Compose and run a first container. Look for the Compose version and **Hello from Docker!**

```bash
sudo docker compose version && sudo docker run --rm hello-world
```

## 4. Run the web server

In the same Debian SSH session, start with a fresh `web-demo` folder. These commands write the demo files. You can personalize the heading.

```bash
mkdir -p ~/stacks/web-demo/html && cd ~/stacks/web-demo
echo '<h1>Hello from my homelab</h1>' > html/index.html
```

Paste this entire block into the Debian shell, including the last `EOF` on its own line. It creates `compose.yaml` in the project folder.

```bash
cat > compose.yaml <<'EOF'
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
EOF
```

The browser reaches port **8080 on Debian**. Docker forwards the request to **80 inside nginx**. The bind mount gives nginx read-only access to your `html` folder. Run the demo on a private lab network.

```bash
sudo docker compose up -d && sudo docker compose ps
```

Open this address in your **Windows browser**. Replace VM_IP with the same Debian address you used for SSH. Look for your custom heading.

```text
http://VM_IP:8080
```

## 5. See which file survives

Keep the browser open. In Debian, stay in `~/stacks/web-demo`. Remove the demo container, then hard-refresh the browser. The site should become unreachable.

```bash
sudo docker compose down
```

Read the page on Debian while nginx is gone.

```bash
cat html/index.html
```

Add a sentence to that same file.

```bash
echo '<p>I wrote this while nginx was gone.</p>' >> html/index.html
```

Recreate the container. Hard-refresh the browser. The new sentence shows that nginx is serving the file you edited on Debian.

```bash
sudo docker compose up -d
```

## If the page doesn’t open

In Debian, run these from the project folder. If the local HTTP request returns your page, check the guest IP, port and the firewall rules between Windows and the VM.

```bash
cd ~/stacks/web-demo && sudo docker compose ps -a
curl -i http://127.0.0.1:8080
```

In Windows PowerShell, use a fresh request to rule out a cached browser page. Replace VM_IP first.

```powershell
curl.exe --max-time 5 http://VM_IP:8080
```

[Docker’s Debian installation guide](https://docs.docker.com/engine/install/debian/) · [Debian installer guide](https://www.debian.org/releases/trixie/amd64/ch06s03.en.html)
