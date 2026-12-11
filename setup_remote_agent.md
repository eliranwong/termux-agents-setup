# Remote Agent Server & Client on Android

[Remote Agent Server & Client](https://github.com/eliranwong/remote-agent-server-client-app) lets you interact with your CLI coding agents (`agy`, `claude`, `codex`, `grok`) through a mobile-friendly UI (native Android APK or Web/PWA)—with streaming responses, workspace file tree, Markdown/code viewer & editor, and multi-tab sessions.

On Android, you can use it in two ways:
1. **All-on-Android:** Run `agent-server` inside your Termux **Ubuntu** environment and connect to it from the Android app (or browser) on the same device.
2. **Remote Control:** Install the Android client app on your phone/tablet and connect to `agent-server` running on your home Mac/PC, Linux server, or VPS.

---

## Part 1: Install the Android Client App (`RemoteAgentClient-Android.apk`)

1. On your Android device, open the [GitHub Releases](https://github.com/eliranwong/remote-agent-server-client-app/releases/latest) page.
2. Download **`RemoteAgentClient-Android.apk`**.
3. Tap the downloaded `.apk` file to install it (enable *"Install unknown apps"* for your browser/file manager if prompted).

> **Alternative (No APK needed):** If `agent-server` is running locally or on your network, you can also open `http://127.0.0.1:9420` (or your server's URL) directly in Chrome and tap **Add to Home Screen** for a full-screen PWA experience.

---

## Part 2: Run `agent-server` on Android (Inside Termux Ubuntu)

Because Termux Ubuntu on modern Android devices runs on **ARM64 (`aarch64`)**, you can use the prebuilt `agent-server-Linux-arm64.zip` binary directly—no compiling required.

### Step 1: Enter Your Ubuntu Environment

In Termux, start Ubuntu (see [install_ubuntu.md](install_ubuntu.md)):

```bash
ubuntu
```

*(Recommended: in a separate Termux session before launching Ubuntu, run `termux-wake-lock` so Android does not suspend Termux when you switch to the Remote Agent Android app.)*

### Step 2: Download & Extract `agent-server`

Inside Ubuntu:

```bash
mkdir -p ~/remote-agent && cd ~/remote-agent
curl -L -o agent-server.zip https://github.com/eliranwong/remote-agent-server-client-app/releases/latest/download/agent-server-Linux-arm64.zip
unzip -o agent-server.zip
chmod +x agent-server
```

*(If `unzip` is not installed, run `sudo apt update && sudo apt install -y unzip`.)*

### Step 3: Verify Your CLI Agents Are in `PATH`

Make sure the CLI tools you want to use (`agy`, `claude`, `codex`, `grok`) are accessible from your Ubuntu shell:

```bash
which agy claude codex grok
```

### Step 4: Start `agent-server`

**Option A — Quick Start (Single Workspace):**

```bash
./agent-server \
  --workspace "MyProject=/home/me/my-project" \
  --port 9420 \
  --token "my-secret-token"
```

*(Replace `/home/me/my-project` with the actual folder you want the agents to work in, and set your own `--token`.)*

**Option B — Multi-Workspace Config (`server.yaml`):**

Create `~/remote-agent/server.yaml`:

```yaml
server:
  name: "Android Termux Server"
  listen: "0.0.0.0:9420"
  token: "my-secret-token"

workspaces:
  - id: "workspace-1"
    name: "My Project"
    icon: "📱"
    path: "/home/me/my-project"
    files:
      roots: ["*"]
      read_only: false
```

Start the server with:

```bash
./agent-server --config ~/remote-agent/server.yaml
```

> **Tip:** Using a fixed `--token` (or `token:` in `server.yaml`) instead of `--generate-token` means you only need to configure the Android app once.

---

## Part 3: Connect the Android Client App

### Connecting to Local Termux `agent-server` (Same Device)

1. Open the **Remote Agent** app on Android.
2. Open **⚙️ Settings & Remote Servers**.
3. Add your server using either method:
   - **Pairing URI (fastest):** Copy the `agentapp://connect?...` line printed in the Termux Ubuntu terminal, paste it into **Paste Pairing URI**, and tap **Import** → **Save Server**.
   - **Manual entry:**
     - **Server Name:** `Android Local`
     - **Server URL:** `http://127.0.0.1:9420`
     - **Auth Token:** `my-secret-token`
     - Tap **Test Connection** → **Save Server**.
4. Select your server and workspace from the left drawer menu and start chatting with `agy`, `claude`, `codex`, or `grok`.

### Connecting to a Remote Server (Home PC / Mac / Linux VPS)

You can also use the same Android app to control `agent-server` running on another computer:
- **Same Wi-Fi LAN:** Use `http://<server-lan-ip>:9420` (e.g., `http://192.168.1.50:9420`).
- **Anywhere over the Internet (Dynamic IP / Behind Router NAT):**
  - **Tailscale (Recommended):** Install the **Tailscale** app on Android and on your home server, sign in with the same account, and connect to `http://<tailscale-ip>:9420` (e.g., `http://100.x.y.z:9420`).
  - **Cloudflare Tunnel:** Expose your server at `https://agent.yourdomain.com` and connect directly without a VPN app.
  - See the full step-by-step guide: [Home Server Remote Access (Tailscale & Cloudflare Tunnel)](https://github.com/eliranwong/remote-agent-server-client-app/blob/main/docs/ADVANCED_HOME_SERVER_REMOTE_ACCESS.md).

---

## Troubleshooting on Android / Termux

- **Background process gets killed when switching apps:**
  - Run `termux-wake-lock` in Termux.
  - In Android **Settings → Apps → Termux → Battery**, set battery usage to **Unrestricted**.
- **Port `9420` already in use:**
  - Pass `--port 9425` (or `--auto-port`) when starting `agent-server`, and update the port in the client's Server URL.
- **CLI tool not found in Remote Agent UI:**
  - Ensure the CLI binary directory (e.g., `~/.local/bin` or `~/.npm-global/bin`) is exported in `~/.bashrc` and visible in the same shell where you launch `agent-server`.
