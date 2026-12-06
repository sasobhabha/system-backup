# System Inventory & Duplication Guide

**Host:** `param-infiniti`  
**OS:** Ubuntu 24.04.5 LTS (`noble`)  
**Kernel / Arch:** `6.8.12-1021-tegra` (`aarch64` / NVIDIA Jetson)  
**Storage Layout:**
- `/` (`/dev/mmcblk0p1`): 54 GB (51 GB used, **99% full** — 657 MB free)
- `/media/shashwath/subbu` (`/dev/nvme0n1`): 916 GB (403 GB used, 467 GB free) — **All custom web servers live here.**

---

## 1. Running Servers & Services Inventory

### A. Custom Web & Application Servers

| Service | Port | Public Domain (Cloudflare Tunnel) | Working Directory | GitHub Repo | Backup / Git Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `flytarget.service` | `127.0.0.1:8090` | `flytarget.educhange.app` | `/media/shashwath/subbu/Fly-Target` | `https://github.com/sasobhabha/Fly-Target.git` | Git initialized (`6db46e7`), `origin` added (pending `gh auth login` to push) |
| `homolium.service` (alias `gutsafe.service`) | `127.0.0.1:8001` | `homolium.educhange.app` | `/media/shashwath/subbu/Homolium` | `https://github.com/sasobhabha/Homolium.git` | **Dirty**: modified `models/*.pkl`, `models/train_stats.json`; untracked `Gutsafe/`, `test_load.py` |
| `layaflow.service` | `127.0.0.1:7860` | `layaflow.educhange.app` | `/media/shashwath/subbu/Layaflow/backend` | `https://github.com/sasobhabha/Layaflow.git` | Git initialized (`99b1504`), `origin` added (pending `gh auth login` to push) |
| `m3th.service` | `127.0.0.1:8080` | `m3th.educhange.app` | `/media/shashwath/subbu/m3th.ai` | `https://github.com/sasobhabha/m3th.ai.git` | **Dirty**: modified `app.py` |
| `metabolight.service` | `0.0.0.0:10000` | `metabolight.educhange.app` | `/media/shashwath/subbu/Metabolight` | `https://github.com/sasobhabha/Metabolight.git` | **Dirty**: modified `requirements.txt`; untracked `.blackboxcli/`, `cohort_exploration_compact.txt`, `meshcentral-data/`, `microbiome-metabolome-curated-data/` |
| `parkinsgone.service` | `127.0.0.1:8000` (inferred from tunnel) | `parkinsgone.educhange.app` | `/media/shashwath/subbu/Parkinsgone` | `https://github.com/sasobhabha/Parkinsgone.git` | Clean working tree (head `2d96430`) |
| `pathogenic.service` | `127.0.0.1:8060` | `pathogenic.educhange.app` | `/media/shashwath/subbu/Pathogenic` | **GitLab** (already on NVMe SSD) | Git initialized (`77833af`); no push needed |
| `tron.service` | `127.0.0.1:4188` | `tron.educhange.app` | `/media/shashwath/subbu/ares-mode/dist` | Needs new GitHub repo (`ares-mode`) | Git initialized (`4bb71e0`); pending `gh repo create ares-mode --private --source=/media/shashwath/subbu/ares-mode --remote=origin --push` |

### B. Remote Access, Tunnels & Infrastructure Services

| Service | Port / Interface | Purpose |
| :--- | :--- | :--- |
| `cloudflared@<name>.service` | Localhost -> Cloudflare Edge | 9 active tunnels: `bhavnc`, `flytarget`, `homolium`, `layaflow`, `m3th`, `metabolight`, `parkinsgone`, `pathogenic`, `tron`. (Note: `ancestralai.yml` also exists in `~/.cloudflared/` for `ancestral-ai.educhange.app` -> `localhost:8787`, though not currently listed as an active `cloudflared@` unit). |
| `cloudflared-flask-app.service` | Token-based tunnel | Runs `cloudflared tunnel run --token ...` (`flask-app-tunnel`). |
| `tigervncserver@:2.service` | `0.0.0.0:5902` / `[::]:5902` | TigerVNC remote desktop server. |
| `novnc.service` | `0.0.0.0:6080` | `websockify --web=/usr/share/novnc 6080 localhost:5902` (exposed via `bhavnc.educhange.app`). |
| `anydesk.service` | `7070` | AnyDesk remote desktop. |
| `ssh.service` | `0.0.0.0:22` / `[::]:22` | OpenSSH server. |
| `tailscaled.service` | `tailscale0` (`100.106.122.109:443`, `39805`) | Tailscale mesh VPN. |
| `warp-svc.service` | — | Cloudflare Zero Trust / WARP client. |
| `musegadget.service` | Bluetooth / root | Muse Home Link (Linux Device SDK) running `/opt/musegadget/venv/bin/musegadget run`. |
| `iperf3.service` | `*:5201` | Network bandwidth testing server. |
| `docker.service` / `containerd.service` | — | Docker runtime (no containers currently running). |

---

## 2. Pre-Migration Backup Checklist

Before wiping or reinstalling the OS on `/dev/mmcblk0p1`:
1. **NVMe Drive (`/media/shashwath/subbu`)**: Do **not** format `/dev/nvme0n1`. All 8 web servers live here, including the 4 without GitHub repos (`Fly-Target`, `Layaflow`, `Pathogenic`, `ares-mode`) and the uncommitted changes in `Homolium`, `m3th.ai`, `Metabolight`.
2. **Cloudflare Tunnel Credentials & Configs**: Back up `/home/shashwath/.cloudflared/` (contains `cert.pem`, `*.json` tunnel credentials, and `*.yml` route configs).
3. **Systemd Unit Files**: Back up `/etc/systemd/system/*.service` (especially `flytarget.service`, `homolium.service`, `layaflow.service`, `m3th.service`, `metabolight.service`, `parkinsgone.service`, `pathogenic.service`, `tron.service`, `novnc.service`, `cloudflared@.service`, `cloudflared-flask-app.service`, `musegadget.service`).
4. **Custom Binaries**: Back up `/usr/local/bin/box64` and `/opt/musegadget/` if needed.

---

## 3. Installed Packages Inventory

### A. Third-Party APT Repositories (`/etc/apt/sources.list.d/`)
- `anydesk-stable.list`
- `cloudflare-client.list` (Cloudflare WARP)
- `cloudflared.list`
- `docker.list`
- `google-chrome.sources`
- `keyd-team-ubuntu-ppa-noble.sources`
- `longsleep-ubuntu-golang-backports-noble.sources`
- `nvidia-l4t-apt-source.list`
- `tailscale.list`

### B. Key Manually Installed APT Packages
- **Build & Dev:** `build-essential`, `cmake`, `ninja-build`, `ccache`, `clang`, `autoconf`, `libtool`, `pkg-config`, `git`, `git-lfs`, `gdbserver`, `patchelf`, `golang-go`, `openjdk-21-jdk-headless`, `rustc`, `nodejs`, `npm`
- **Networking & Remote:** `openssh-server`, `tailscale`, `cloudflared`, `cloudflare-warp`, `anydesk`, `novnc`, `websockify`, `tigervnc-standalone-server`, `tigervnc-common`, `iperf3`, `net-tools`, `netcat-openbsd`, `dnsmasq`, `nftables`, `sshfs`
- **Containers & Virtualization:** `docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`, `docker-compose-plugin`, `nvidia-container-toolkit`, `qemu-system`, `qemu-user`, `qemu-user-static`, `binfmt-support`
- **Python (APT):** `python3`, `python-is-python3`, `python3-pip`, `python3-venv`, `python3-fastapi`, `python3-uvicorn`, `python3-flask`, `python3-requests`, `python3-websockets`, `python3-matplotlib`, `python3-pandas`, `python3-scipy`, `python3-sklearn`, `python3-joblib`, `python3-pytest`, `python3-tk`, `python3-opengl`, `python3-jetson-gpio`
- **Desktop & Utilities:** `ubuntu-desktop`, `xfce4`, `xfce4-goodies`, `google-chrome-stable`, `gnome-tweaks`, `keyd`, `tmux`, `vim`, `nano`, `rsync`, `curl`, `wget`, `jq`, `imagemagick`, `sox`, `feh`, `nvme-cli`
- **NVIDIA / Jetson / CUDA:** `nvidia-l4t-*`, `cuda-toolkit-13-2`, `libcudnn9-cuda-13`, `tensorrt`, `vpi4-dev`, `libopencv-dev`

### C. Node.js (`nvm`)
- **Node:** `v12.20.2` (installed via `nvm` at `/home/shashwath/.nvm/versions/node/v12.20.2`)
- **Global npm packages:** `freebuff@0.2.36`, `npm@6.14.11`

### D. Python (`pip` / User-installed)
Key ML/AI & web packages installed in user/system Python 3.12:
- `torch==2.11.0+cu128`, `triton==3.6.0`
- `transformers==5.22.0`, `accelerate==1.15.0`, `peft==0.21.2`, `huggingface_hub==2.4.0`, `tokenizers==0.23.3`, `safetensors==0.8.0`
- `fastapi==0.101.0`, `Flask==3.0.2`, `Jinja2==3.1.2`, `anyio==4.15.1`, `httpx2==2.16.0`
- `typer==0.27.3`, `rich==15.0.0`, `click==8.5.0`
- `m3th==0.2.0` (editable install from `/media/shashwath/subbu/m3th.ai`)

---

## 4. Step-by-Step Duplication Guide for a Fresh Ubuntu 24.04 System

An agent setting up a fresh Ubuntu 24.04 (`aarch64`) system should execute the following steps in order:

### Step 1: Mount the NVMe Data Drive
```bash
sudo mkdir -p /media/shashwath/subbu
# Add to /etc/fstab (verify UUID with `blkid /dev/nvme0n1`):
echo 'UUID=0bab11b6-3ee2-4823-92b9-efa35670f651 /media/shashwath/subbu ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo mount -a
```

### Step 2: Add Third-Party APT Repositories & Install Packages
```bash
sudo apt-get update && sudo apt-get install -y curl gnupg apt-transport-https ca-certificates

# Add Tailscale, Cloudflared, Cloudflare WARP, Docker, AnyDesk, keyd PPA, golang-backports PPA
# (Restore /etc/apt/sources.list.d/*.list and *.sources + keyrings, then:)
sudo apt-get update
sudo apt-get install -y \
  build-essential cmake ninja-build git git-lfs curl wget tmux vim rsync \
  openssh-server tailscale cloudflared cloudflare-warp anydesk \
  novnc websockify tigervnc-standalone-server tigervnc-common iperf3 \
  docker-ce docker-ce-cli containerd.io docker-compose-plugin nvidia-container-toolkit \
  python3 python-is-python3 python3-pip python3-venv \
  python3-fastapi python3-uvicorn python3-flask python3-requests python3-websockets \
  python3-matplotlib python3-pandas python3-scipy python3-sklearn python3-joblib \
  nodejs npm golang-go openjdk-21-jdk-headless keyd
```

### Step 3: Install `nvm` (Node v12.20.2) & Python Packages
```bash
# Install nvm and Node v12.20.2
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.nvm/nvm.sh
nvm install 12.20.2
npm install -g freebuff@0.2.36

# Install Python packages
pip3 install --break-system-packages \
  torch==2.11.0+cu128 transformers==5.22.0 accelerate==1.15.0 peft==0.21.2 \
  huggingface_hub==2.4.0 typer==0.27.3 rich==15.0.0
pip3 install --break-system-packages -e /media/shashwath/subbu/m3th.ai
```

### Step 4: Restore Cloudflare Tunnels & Systemd Services
1. Copy backed-up `~/.cloudflared/` directory to `/home/shashwath/.cloudflared/` and ensure permissions (`chmod 700 ~/.cloudflared && chmod 600 ~/.cloudflared/cert.pem`).
2. Copy backed-up `/etc/systemd/system/*.service` files into `/etc/systemd/system/`.
3. Reload and enable all services:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now \
  ssh tailscaled warp-svc anydesk docker \
  tigervncserver@:2 novnc \
  flytarget homolium layaflow m3th metabolight parkinsgone pathogenic tron \
  cloudflared@bhavnc cloudflared@flytarget cloudflared@homolium \
  cloudflared@layaflow cloudflared@m3th cloudflared@metabolight \
  cloudflared@parkinsgone cloudflared@pathogenic cloudflared@tron \
  cloudflared-flask-app
```

### Step 5: Offload Large Directories to NVMe SSD (Recommended)
To keep `/` (`/dev/mmcblk0p1`, 54 GB) from filling up, offload caches, user-local packages, apt archives, and Docker data to `/media/shashwath/subbu/ssd-offload/`:
```bash
sudo mkdir -p /media/shashwath/subbu/ssd-offload
sudo chown shashwath:shashwath /media/shashwath/subbu/ssd-offload

mv ~/.cache /media/shashwath/subbu/ssd-offload/home-cache && ln -s /media/shashwath/subbu/ssd-offload/home-cache ~/.cache
mv ~/.local /media/shashwath/subbu/ssd-offload/home-local && ln -s /media/shashwath/subbu/ssd-offload/home-local ~/.local
sudo mv /var/cache/apt/archives /media/shashwath/subbu/ssd-offload/apt-archives && sudo ln -s /media/shashwath/subbu/ssd-offload/apt-archives /var/cache/apt/archives
sudo systemctl stop docker && sudo mv /var/lib/docker /media/shashwath/subbu/ssd-offload/docker && sudo ln -s /media/shashwath/subbu/ssd-offload/docker /var/lib/docker && sudo systemctl start docker
```

### Step 6: Verify
```bash
systemctl list-units --type=service --state=running
ss -tulpn | grep -E '22|4188|5902|6080|7860|8000|8001|8060|8080|8090|10000'
```
