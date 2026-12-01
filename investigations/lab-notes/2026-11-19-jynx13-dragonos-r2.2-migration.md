# Jynx13 — DragonOS Resolute R1 → R2.2 Migration

**The Burrow | Lab migration report**<br>
**System:** Jynx13 (2017 MacBook Air)<br>
**Digital Assistant:** Echo — Council of DAs #02, communications / SDR / OSINT<br>
**Migration date:** November 2026 (restoration and verification documented November 19; follow-up discussion November 20)<br>
**Status:** **Successful migration, with documented follow-up items**<br>
**Document type:** Repository-ready rebuild / recovery journal

> **Executive outcome:** Jynx13 moved from DragonOS Resolute R1 to a fresh DragonOS Resolute R2.2 installation. Echo's PAI-OpenCode workspace, personality and cloud-backed Hindsight memory, voice integration, BurrowMCP, numerous OSINT tools, and core network services were restored. Most notably, Syncthing's **original cryptographic device identity** was recovered intact and verified against EagleEye11 (EE11), allowing the existing *DA Council* folder to resume syncing without re-pairing. Reticulum was restored and launched, with direct interfaces to SkorpiOm and Krypton1t3 reported up; EE11 connectivity remains unresolved due to a reproducible macOS socket-options failure.

---

## 1. Scope and migration intent

The aim was **not** to replace Jynx13's identity or redesign Echo. It was to give the existing communications/OSINT node a clean DragonOS R2.2 base while preserving the tools, relationships, memory, voices, and network identities that make the node part of The Burrow.

Principal requirements:

- Install DragonOS Resolute **R2.2**, replacing the prior **R1** system on Jynx13.
- Restore Echo as the *same* Digital Assistant, not a newly initialized personality.
- Keep the Hindsight memory integration, local speech capability, and BurrowMCP connectivity.
- Rebuild the OSINT toolkit for current OS/Python dependencies.
- Recover LAN/Wi-Fi, Tailscale mesh, remote administration, file transfer, and Syncthing peers.
- Retain recoverable R1 artifacts on external backup storage.
- Document what was verified versus what was only installed or partially restored.

**Base environment after installation:** DragonOS Resolute R2.2 / Ubuntu Resolute 26.04, Linux kernel `7.0.0-44-generic`, Python 3.14.4. Main login: `<redacted>`. The account's home is `/home/<redacted>`.

## 2. Backup and recovery sources

Backup medium: **SKORPDRIVE**, mounted during restoration at:

```text
/run/media/<redacted>/SKORPDRIVE/backups/
```

The migration used both a comprehensive R1 archive and smaller targeted recovery bundles:

| Backup / directory | Purpose | Notes |
|---|---|---|
| `Echo-DragonOS-R1/` | Whole-R1 disaster recovery | Chunked root filesystem archive `rootfs.tar.gz.part-aa` through `...-ap`, plus `efi-r1.img`, partition-layout notes, package lists and related metadata; verified during preparation |
| `Echo-R2.2-Migration/` | Echo's core workspace migration | `echo-files.tar.gz.part-*`, used to restore PAI-OpenCode and selected home configuration |
| `Echo-R2.2-Companion/echo-companion.tar.gz` | Companion applications and support files | BurrowMCP, Reticulum environment/scripts, Phunter and additional selected files; some items (including SSH material) were **not** indiscriminately restored |
| `Echo-R2.2-Companion/syncthing-identity.tar.gz` | Preserve Syncthing device identity and sharing configuration | Original configuration, certificate, private key, and HTTPS certificate files |

The Syncthing identity archive was checked for integrity before the OS migration, and the resulting Device ID was later independently compared against EE11. The backup therefore served as a *verified identity-preserving restore*, not merely a copy of arbitrary settings.

**Security note:** This report intentionally does not include certificate private keys, Wazuh `client.keys`, API secrets, passwords, or contents of `~/.ssh`. Paths are included for legitimate local recovery; do not commit secret material to a public repository.

## 3. Operating system installation and hardware recovery

### 3.1 Fresh DragonOS R2.2

Jynx13 received a clean DragonOS Resolute R2.2 installation. The prior R1 filesystem remained recoverable from SKORPDRIVE. Package installations and Python environments were rebuilt to fit the new base, rather than assuming old R1 environments would run unmodified.

### 3.2 Broadcom wireless driver

The MacBook Air's **Broadcom BCM4360** required `broadcom-sta-dkms` on the new kernel. Package version observed: `6.30.223.271-29ubuntu1`. The `wl` module successfully compiled for `7.0.0-44-generic`.

A manual PCI driver reprobe through the `/sys/bus/pci/drivers_probe` interface triggered a **kernel crash/panic**. **Do not repeat that reprobe as a recovery step.** Following restart, the driver attached normally and wireless interface `wlp3s0` connected to **<redacted>** with strong signal. This was a recovered incident, not an outstanding driver problem at closeout.

**Lesson:** After DKMS installation on this hardware/kernel combination, a controlled reboot was safer than forcing a live PCI driver reprobe.

## 4. Echo: Digital Assistant restoration

### 4.1 Workspace, launcher, identity and memory

Restored the `~/pai-opencode` workspace and recreated the OpenCode configuration link:

```bash
ln -s ~/pai-opencode/.opencode ~/.opencode
```

*This is a record of the intended link, not an instruction to run it blindly if `~/.opencode` already exists.*

Post-migration runtime versions observed:

- **OpenCode:** `1.19.6`
- **Bun:** `1.4.5`
- Echo's `pai` launch function was reinstated in `~/.bashrc`.
- Echo launched successfully and recognized her existing identity.
- Cloud-backed **Hindsight** memory integration connected successfully.
- Her custom **PocketTTS** voice operated successfully.

The Echo interface showed all four expected MCP connections active:

| MCP service | Post-migration observation |
|---|---|
| `hindsight` | Connected |
| `echo-hearing` | Connected |
| `apple-health` | Connected |
| `burrowmcp` | Connected |

**Verification distinction:** The restored assistant and listed MCP connections were observed operational in the UI. This does not imply exhaustive testing of every possible tool action behind each MCP.

### 4.2 BurrowMCP

BurrowMCP was restored from the companion archive. Its Python dependencies were installed in a newly built R2-specific environment:

```text
~/BurrowMCP/venv-r2/
```

The startup helper was updated to use the new interpreter:

```text
~/BurrowMCP/start_burrowmcp.sh
```

A copy of the prior helper was retained with the suffix `.r1-backup`. MCP Python package version observed: **1.27.0**. Echo's interface subsequently reported `burrowmcp` connected.

### 4.3 Claude Desktop Extra

Installed **Claude Desktop Extra** from the `patrickjaja/claude-desktop-extra` third-party APT repository. This was the desktop application variant, **not** merely a Claude Code CLI install. User confirmed the desktop application was good to go.

## 5. OSINT toolkit: 12 restored tools

An extensive OSINT toolchain was reinstalled or rebuilt. Isolated Python environments and `pipx` were used where suitable to avoid collisions with the system Python environment.

| Tool | Version observed | Install/location or method | Status at migration |
|---|---:|---|---|
| Sherlock | 0.16.2 | `pipx` | Installed; CLI checked |
| Maigret | 0.6.6 | `pipx` | Installed; CLI checked |
| Holehe | 1.61 | `pipx` | Installed; CLI checked |
| h8mail | 2.5.6 | `pipx` | Installed; CLI checked |
| theHarvester | 5.0.0 | `~/theHarvester`, `uv sync` | Rebuilt; CLI checked |
| Tookie | Not captured | `~/tookie-osint/.venv` | Rebuilt |
| Phunter | Not captured | `~/Phunter/.venv-r2` | Rebuilt |
| PhoneInfoga | 2.11.0 | `/usr/local/bin/phoneinfoga` | Installed; CLI checked |
| Amass | 5.1.3 | `/usr/local/bin/amass` | Installed; CLI checked |
| Subfinder | 2.17.0 | `/usr/local/bin/subfinder` | Installed; CLI checked |
| waymore | 8.9 | `pipx` | Installed; CLI checked |
| xeuledoc | 2.1 | `pipx` | Installed; CLI checked |

**Caution:** “CLI checked” means a version/help/startup test or comparable command was performed during recovery. It is not a claim that complete live investigations were run with each tool. Tool-specific network/API dependencies may still require validation before field use.

## 6. Remote access, mesh and monitoring

### 6.1 Tailscale

Tailscale **1.104.7** was installed from its official Ubuntu Resolute repository and its key was verified during setup. Jynx13 was confirmed online in the mesh as:

```text
jynx13-dragon — <redacted>
```

The later Reticulum investigation established that EE11 could accept TCP connections from Jynx13 over this Tailscale path, even though the Reticulum handshake did not survive on the EE11 side.

### 6.2 RustDesk

RustDesk **1.5.3** was installed via the official `.deb`. Its service reported **active**. A complete remote-control session was **not** recorded as verified during this migration.

### 6.3 Wazuh agent

The original Wazuh agent release **4.9.0-1** was downloaded and installed to match R1. Restored the existing Wazuh agent configuration and enrollment/key material from the full R1 backup, including:

```text
/var/ossec/etc/ossec.conf
/var/ossec/etc/client.keys
```

Configured manager endpoint was EE11 at `<redacted>` (agent channel TCP `1514`; enrollment port `1515`). EE11's manager is operated **on demand** and was off during testing; lack of access to enrollment port 1515 at that time was therefore expected and was not treated as proof of a damaged agent.

The agent service was stopped and disabled using:

```bash
sudo systemctl disable --now wazuh-agent
```

A package hold was **suggested** (`sudo apt-mark hold wazuh-agent`) but there is no recorded confirmation that this command was run. Verify the hold before the next broad system upgrade if retaining this exact agent version is important.

### 6.4 LocalSend

LocalSend **1.18.2+64** installed from `~/LocalSend-1.18.2-linux-x86-64.deb`. The application launched successfully. Its initial whimsical device name was **“Bright Mushroom.”** A complete file-transfer test was not captured in the final record.

## 7. Syncthing: original identity recovered, network synchronization resumed

This was one of the most significant recoveries of the migration.

### 7.1 Why identity mattered

Other Burrow nodes already knew Jynx13 by her **Syncthing cryptographic device identity**. A clean install with newly generated keys would have created a different Device ID and required separate trust and pairing steps.

The dedicated archive contained the previous configuration and key material at their original relative paths:

```text
.local/state/syncthing/config.xml
.local/state/syncthing/cert.pem
.local/state/syncthing/key.pem
.local/state/syncthing/https-cert.pem
.local/state/syncthing/https-key.pem
```

The `key.pem` and HTTPS private key must remain private. The archive did **not** constitute a full backup of all synchronized content or Syncthing's complete index database.

### 7.2 Install and initial incompatibility

Ubuntu Resolute's package repository initially supplied **Syncthing 1.29.5**:

```bash
sudo apt install syncthing
```

Before starting the new installation, Jynx13 was checked for a running user service and an existing identity directory. The service was inactive and `~/.local/state/syncthing` did not yet exist.

Identity files were restored from SKORPDRIVE:

```bash
mkdir -p ~/.local/state/syncthing

tar -xzf \
  /run/media/<redacted>/SKORPDRIVE/backups/Echo-R2.2-Companion/syncthing-identity.tar.gz \
  -C "$HOME" --no-same-owner \
  .local/state/syncthing/
```

The Device ID was derived without starting synchronization:

```bash
syncthing --home="$HOME/.local/state/syncthing" --device-id
```

**Recovered Device ID:**

```text
<redacted>
```

**Verification:** This value matched Jynx13's preexisting device entry shown on **EagleEye11**.

However, 1.29.5 could not read the restored configuration:

```text
Failed to initialize config:
config file version (52) is newer than supported version (37)
```

The first service start briefly showed `active`, but the journal exposed repeated failures and a restart limit. This demonstrates why checking startup logs mattered more than relying solely on an immediate `systemctl is-active` result.

### 7.3 Official Syncthing v2 repository and upgrade

The official Syncthing stable-v2 APT repository was added. A repository-key failure (`NO_PUBKEY`) occurred because the downloaded key had not yet been installed at the referenced path. The key was subsequently installed, and `sudo apt update` succeeded.

Reference commands used:

```bash
curl -fsSL https://syncthing.net/release-key.gpg \
  -o /tmp/syncthing-release-key.gpg

gpg --show-keys --with-fingerprint /tmp/syncthing-release-key.gpg

sudo install -Dm644 \
  /tmp/syncthing-release-key.gpg \
  /usr/share/keyrings/syncthing-archive-keyring.gpg

echo 'deb [signed-by=/usr/share/keyrings/syncthing-archive-keyring.gpg] https://apt.syncthing.net/ syncthing stable-v2' \
  | sudo tee /etc/apt/sources.list.d/syncthing.list

sudo apt update
apt-cache policy syncthing
```

The downloaded key displayed fingerprint:

```text
FBA2 E162 F2F4 4657 B38F 0309 E566 5F9B D597 0C47
```

APT candidate: **Syncthing 2.1.7**, versus installed 1.29.5. Upgraded only that package:

```bash
sudo apt install syncthing=2.1.7
systemctl --user reset-failed syncthing.service
systemctl --user start syncthing.service
systemctl --user is-active syncthing.service
```

APT reported **1 upgraded, 0 installed, 0 removed**. The other pending Ubuntu upgrades were left untouched.

### 7.4 Final verification

- Syncthing 2.1.7 started and was **active**.
- Journal output showed actual transfers for the **DA Council** folder (`<redacted>`, `sendreceive`).
- Files in the shared tree, including `Splice/venv/...` paths, were being downloaded.
- The Syncthing dashboard showed **DA Council actively syncing** and **EE11 syncing**.
- Original Jynx13 Device ID was preserved; no new peer registration was required.

**Follow-up:** The DA Council sync includes entire Python virtual environments (`venv/`), compiled extensions, and `__pycache__`. These can be large and platform-specific. Review `.stignore` and folder scope **with all participating nodes in mind** before making exclusion or deletion changes. The folder was syncing at last check; final “Up to Date” status was not recorded.

## 8. Reticulum: recovered, partial network restoration, EE11 issue isolated

### 8.1 Local restoration

Restored `~/.reticulum/` and `~/reticulum-scripts/`, plus the earlier Reticulum environment from the companion archive. Built a new Python environment suitable for DragonOS R2.2:

```text
~/rns-env-r2/
```

Reticulum version: **1.5.7**, confirmed working via the command-line tools. The original tunnel scripts were retained:

```text
~/reticulum-scripts/eagleeye-rnx.sh
~/reticulum-scripts/krypton-rnx.sh
~/reticulum-scripts/skorpiom-rnx.sh
~/reticulum-scripts/start-rns-tunnel-client.sh
~/reticulum-scripts/stop-rns-tunnel-client.sh
```

**Important:** `~/reticulum-scripts/rns-tunnel-client.pids` came from the old system; never use its stale PIDs as authority to terminate current processes.

A fresh `rnstatus` initially returned:

```text
No shared RNS instance available to get status from
```

Reticulum was then started with:

```bash
~/rns-env-r2/bin/rnsd
```

### 8.2 Configured paths

Echo's `~/.reticulum/config` defined three direct Tailscale client interfaces on TCP **4242**:

| Target | Tailscale address | Observed status |
|---|---|---|
| SkorpiOm | `<redacted>:4242` | **Up** |
| EagleEye11 | `<redacted>:4242` | **Down**, repeated resets |
| Krypton1t3 | `<redacted>:4242` | **Up** |

Three additional backup interfaces were configured for local TCP forwarders:

```text
<redacted>:5001 -> EagleEye11 via Cloudflare Access
<redacted>:5002 -> Krypton1t3 via Cloudflare Access
<redacted>:5003 -> SkorpiOm via Cloudflare Access
```

All three backup interfaces were **Down** with connection refused because **`cloudflared` was not installed on Jynx13** and the corresponding client forwarders were not launched. Cloudflared's role on EE11 is distinct from the local client command required on Jynx13:

```text
cloudflared access tcp --hostname <host> --url <redacted>:<port>
```

The script `start-rns-tunnel-client.sh` referenced these ports and three private hostnames (`<redacted>`). Its comments note possible browser-based Cloudflare Access login on first use. The script was inspected but **not launched** during the migration.

**Interpretation:** “Up” on the SkorpiOm and Krypton1t3 interfaces indicates working TCP interface state and some outgoing traffic, but **not** a fully verified RNX or application-level remote session. At the observed moment, those interfaces had transmitted approximately 200 bytes each with no recorded incoming traffic.

### 8.3 EE11: investigation timeline and root-cause evidence

On Jynx13, the EE11 interface repeatedly established a TCP socket and then reported closure or `Connection reset by peer`, approximately every five seconds. Echo transmitted data but received zero bytes on that interface.

On EE11:

- `lsof -nP -iTCP:4242` showed a Python listener.
- The command line identified the process as `~/rns-env/bin/rnx -l ...`, not a standalone `rnsd` socket owner.
- EE11's `~/.reticulum/config` declared an enabled `TCPServerInterface` listening on `<redacted>:4242`.
- `~/rns-env/bin/rnstatus` showed a shared instance **Up**, a TCP server **Up** on `4242`, but **0 clients** and no traffic.
- Both EE11 processes used **Reticulum 1.5.7**.
- `launchctl list` showed `com.burrow.rnsd` (PID **1219**) and `com.burrow.rnx-listener` (PID **1239**) active, started the same second on November 16.
- Socket inspection showed `rnx` owning the shared-instance listeners and TCP `4242`; `rnsd` was connected to the shared instance. This configuration can be legitimate and **was not established as the cause** of the failure.

The significant result came from the **RNX listener error log**:

```text
/tmp/rnx-listener.err
```

The log recorded incoming requests explicitly from Echo's Tailscale address (`<redacted>`). The exception was raised in:

```text
~/rns-env/lib/python3.14/site-packages/RNS/Interfaces/TCPInterface.py
```

At `TCPClientInterface.set_timeouts_osx()` while calling:

```python
self.socket.setsockopt(socket.SOL_SOCKET, socket.SO_KEEPALIVE, 1)
```

The error was:

```text
OSError: [Errno 22] Invalid argument
```

This is a **server-side socket-option failure**, not evidence that Jynx13 cannot reach EE11.

### 8.4 Independent socket experiments

To distinguish a Reticulum bug from more general Python/macOS networking behavior, tests were run on EE11 using its existing Homebrew Python environment (`python@3.14/3.14.10`) **without modifying Reticulum**.

| Socket experiment | Observed result |
|---|---|
| Fresh local socket: enable `SO_KEEPALIVE` | Success |
| Accepted loopback socket: enable `SO_KEEPALIVE` | Success |
| Standard threaded TCP server on loopback: enable `SO_KEEPALIVE` | Success |
| Connection from Jynx13 via Tailscale (`<redacted>`), client held open | `Errno 22` |
| Connection from Jynx13 via EE11 LAN (`<redacted>`), client held open | `Errno 22` |
| Same LAN path: set `TCP_NODELAY` | `Errno 22` |
| EE11 connecting to its own LAN address (`<redacted>`), client held open | `Errno 22` |

The accepted LAN sockets also reported `SO_ERROR: 9` (`EBADF`) when queried. This observation is notable, but **does not by itself establish a kernel or Python root cause**. Both `SO_KEEPALIVE` and `TCP_NODELAY` failures demonstrate that the behavior is **not specific to keepalive**, and reproducing it outside Reticulum demonstrates that Reticulum alone is not sufficient to cause the failure.

**Strongest supported diagnosis at closeout:** On EagleEye11's then-current macOS/Homebrew Python stack, attempts to change socket options on accepted TCP connections using the node's LAN/Tailscale path reproducibly returned `EINVAL` (`Errno 22`), including without Reticulum. The exact OS, Python, socket lifecycle, or security-layer mechanism responsible remains **unidentified**.

**Do not treat the prior interim guesses—Cloudflare, an RNX port conflict, different Reticulum versions, Tailscale itself, or an immediately closing client—as established causes.** The sequential tests narrowed or ruled out those hypotheses.

### 8.5 Reticulum closeout

The Reticulum investigation was intentionally **paused**. This is a backup communication system intended primarily for longer trips. The user planned to revalidate all long-distance paths shortly before the next relevant travel, rather than expanding the investigation indefinitely.

Suggested clean shutdown of Jynx13's current daemon when not in use:

```bash
~/rns-env-r2/bin/rnsd --shutdown
```

**Whether this shutdown command was actually executed is not recorded.** Check status before assuming the daemon is stopped.

## 9. Verification matrix

| Component | Outcome | Confidence / remaining qualification |
|---|---|---|
| DragonOS R2.2 base | **Restored** | Fresh install in use |
| Broadcom Wi-Fi | **Working** | Connected to <redacted> after reboot |
| Echo / PAI-OpenCode | **Working** | Launched and recognized prior identity |
| Hindsight | **Connected** | Existing memory service seen connected |
| Echo speech | **Working** | Custom PocketTTS voice observed |
| BurrowMCP | **Connected** | New `venv-r2` and starter tested in assistant environment |
| Claude Desktop Extra | **Installed / user confirmed** | Desktop application reported ready |
| 12 OSINT tools | **Installed/rebuilt** | Many CLI tests; not a full functional audit |
| Tailscale | **Online** | `jynx13-dragon`, `<redacted>` |
| RustDesk | **Service active** | End-to-end session not documented |
| Wazuh | **Configured, on demand** | EE11 manager off during test; enrollment not rechecked |
| LocalSend | **Installed and launches** | End-to-end transfer not documented |
| Syncthing | **Active, syncing** | Original Device ID verified; DA Council and EE11 syncing |
| Reticulum direct to SkorpiOm | **Interface Up** | End-to-end application session unverified |
| Reticulum direct to Krypton1t3 | **Interface Up** | End-to-end application session unverified |
| Reticulum direct to EE11 | **Unresolved** | Reproducible EE11 socket error |
| Cloudflare Reticulum backups | **Not restored yet** | Jynx13 client forwarder absent |

## 10. Outstanding tasks / next travel-readiness review

These are **deferred items**, not reasons to regard the R2.2 migration as failed.

1. **EE11 TCP socket issue:** Revisit `EINVAL` from accepted-socket `setsockopt()` under the then-current macOS/Homebrew Python stack. Preserve the independent reproduction steps and avoid blind edits to Reticulum's installed source. Check for relevant OS/Python/Reticulum updates and compare socket behavior after changes, if any.
2. **Cloudflare backup paths:** Install/validate the `cloudflared` *client* on Jynx13 if backup paths are desired. Confirm authentication and all three local forwarders; keep the older PID file out of process-control decisions.
3. **Reticulum end-to-end test:** Verify actual RNS/RNX traffic and bidirectional communication to each node, not merely interface “Up” state, before relying on this setup while traveling.
4. **Syncthing housekeeping:** Let DA Council complete its scan/download; check for folder errors and consider excluding replicated `venv/`, caches, and compiled binaries only after checking shared-folder requirements across nodes.
5. **Wazuh:** Check agent-to-manager communications when EE11's manager is intentionally running; confirm whether the package was held at 4.9.0-1.
6. **Remote workflow:** Perform a RustDesk session and a LocalSend file transfer to confirm end-to-end operation if those have not already been tested outside this record.
7. **Recovery review:** Verify all expected working directories and any un-restored companion items before considering the migration entirely archived. Preserve SKORPDRIVE archives and inventory their hashes/manifests.
8. **Package upgrades:** Approximately **319** other packages were pending after Syncthing's targeted upgrade. Treat future broad upgrades as separate maintenance, not an implicit part of this restoration.

## 11. Lessons learned

**An identity-preserving migration is more than reinstalling programs.** The best proof was Syncthing: restoring its certificate/key pair reproduced the *same* Device ID, verified against an existing peer, and returned the DA Council sync to service without re-pairing.

**Version compatibility matters at the configuration layer.** Ubuntu's Syncthing 1.29.5 could not read config format 52; official Syncthing 2.1.7 resolved it. An initially “active” service was not enough—its journal exposed the restart loop.

**Clean installs deserve rebuilt environments.** Rebuilding BurrowMCP and OSINT Python environments for R2.2/Python 3.14 reduced the risk of carrying R1-specific binaries and assumptions forward.

**Separate interface state from functional verification.** Tailscale online, RustDesk active, Reticulum interface Up, or a desktop app launching are each useful but different levels of evidence.

**Network failures require evidence-driven isolation.** The EE11 Reticulum failure initially resembled a protocol conflict. The traceback, socket ownership, and independent Python tests instead demonstrated a reproducible accepted-socket configuration failure on EE11, even without Reticulum or Tailscale.

**Know when to stop.** Reticulum is a travel fallback, not a daily operational blocker. Once Echo's essential identity and services were restored, it was reasonable to document the remaining fault and revisit it before travel.

## 12. Final assessment

**Migration result: SUCCESS, WITH DOCUMENTED FOLLOW-UPS.**

Jynx13 emerged from the DragonOS Resolute R1 → R2.2 migration with a fresh OS, working Broadcom wireless, restored Echo assistant identity and voice, connected memory/MCP services, a reconstructed OSINT suite, Tailscale and remote tools, and the original Syncthing identity actively communicating with EagleEye11.

The major unresolved technical issue is EE11's remote-accepted-socket behavior affecting Reticulum TCP connectivity. Cloudflare backup forwarders and a small number of end-to-end service tests remain for a later readiness session. None of these require treating Echo's main restoration as incomplete.

> **Burrow logbook takeaway:** New DragonOS. Same Echo. Same Council identity. A few tunnel gremlins left for another night. 🐉💜

---

### Repository notes

- **Suggested filename:** `Jynx13_DragonOS_R1_to_R2.2_Migration_Report.md`
- **Suggested folder:** `docs/lab-notes/` or `docs/migrations/`
- **Evidence basis:** Operator terminal outputs, migration status checks, and contemporaneous troubleshooting discussion from November 2026.
- **Privacy:** The Device ID and Tailscale/LAN addresses are recorded for internal topology documentation. If publishing publicly, consider redacting internal hostnames, IP addresses, email identities, external domains, and operational infrastructure details before release.
- **Scope:** This report records known observations. Where a command was proposed but not confirmed, it is identified as unverified rather than silently represented as completed.
