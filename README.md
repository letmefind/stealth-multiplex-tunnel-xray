# Stealth Multiplex Tunnel (Xray)

Interactive installer for a **VLESS** tunnel built on [Xray-core](https://github.com/XTLS/Xray-core). It configures multi-port forwarding on **Server A** (entry) and a matching inbound on **Server B** (destination), with optional **Server M** relay for **A → M → B** topology.

## Quick start

On each server (as root):

```bash
curl -fsSL https://raw.githubusercontent.com/letmefind/stealth-multiplex-tunnel-xray/main/server.sh -o server.sh
chmod +x server.sh
sudo bash server.sh
```

`server.sh` downloads the latest `install` from GitHub and runs it (avoids broken local copies).

The first menu can also start [Easy-paqet](https://github.com/letmefind/Easy-paqet) (choice **2**, or `sudo bash install paqet`). That downloads `paqet.sh` from Easy-paqet and runs it. Paqet stays in its own repo.

Choice **3** (`sudo bash install rtt`) installs [ReverseTlsTunnel](https://github.com/radkesvat/ReverseTlsTunnel) V7.1. Iran listens and Kharej dials Iran, forwarding to `127.0.0.1`. Both sides share the SNI and password. One port, or multiport: enter the Kharej service ports (for example `2053,8080,8443`). Iran listens on only those ports. The lowest one is the Iran control port, printed at the end of the Iran install, and Kharej must dial that same port with `--toport:multiport`. A client on Iran `8080` arrives at Kharej `127.0.0.1:8080`. The service restarts on failure, sets `--connection-age:4800`, and does not disable the firewall.

Or clone and run:

```bash
sudo bash install
```

Non-interactive examples:

```bash
sudo bash install xray b              # Server B, direct topology
sudo bash install xray middle b      # Server B for A→M→B
sudo bash install xray m              # Server M (middle relay)
sudo bash install xray a              # Server A
sudo bash install --help
```

## Topology

| Mode | Path | Install order |
|------|------|----------------|
| **Direct** (default) | A → B | B, then A |
| **Middle relay** | A → M → B | B → M → A |

Use the same transport and protocol settings on every hop. Server M only relays; it does not terminate user traffic like B.

**UUIDs (two separate legs — they must not be the same):**

| Leg | Who generates | Must match on |
|-----|----------------|---------------|
| **M → B** | Server B at install | M outbound `UUID_B` = B inbound `UUID` |
| **A → M** | Server M at install | A outbound `UUID` = M inbound `UUID` |

During **Server A** setup (middle), enter the **A→M** UUID and Reality public key from **Server M** output — do not use B’s M→B UUID.

## Transports

During install on A and B, choose one protocol (must match on both sides):

| # | Transport | Notes |
|---|-----------|--------|
| 1 | XHTTP (SplitHTTP) + Reality | Recommended for stealth |
| 2 | XHTTP (SplitHTTP) | Plain HTTP transport, CDN-friendly |
| 3 | TCP (raw) | Simple TCP |
| 4 | TCP + Reality | TCP with Reality |
| 5 | WebSocket | Needs domain/path as prompted |
| 6 | gRPC | Needs service name |
| 7 | KCP (mKCP) | UDP; defaults: MTU 1350, TTI 20 ms, uplink/downlink 500, congestion on, 32 MB buffers, tunnel port 2053 |
| 8 | Hysteria 2 | QUIC + TLS + Salamander finalmask. Same auth password on every hop. Needs Xray 26.3.27+ |
| 9 | XHTTP/3 | XHTTP over HTTP/3 (BBR). Needs a domain and Xray 26.3.27+ |
| 10–15 | Shadowsocks 2022 | Same hop, shown on the main menu: TCP, TLS, XHTTP, WebSocket, gRPC, KCP. Same choice and key on both servers. |

Reality keys, UUID, ports, and forward port lists are generated or prompted during setup.

## What gets installed

- **Xray-core** from official release (architecture auto-detected)
- **systemd** units: `xray-a`, `xray-b`, and optionally `xray-m`
- Config under `/etc/xray/` (`a.json`, `b.json`, `m.json`)
- Logs under `/var/log/xray/`
- Optional **BBR** / TCP tuning when selected in the wizard
- **ufw** rules for chosen ports when ufw is present

Reference unit files are in `systemd/` for review; the installer writes live units under `/etc/systemd/system/`.

## Repository layout

```
├── install              # Main installer (all logic)
├── server.sh            # Launcher: fetch install from GitHub
├── systemd/             # Reference unit files (a, b, m)
└── scripts/
    ├── apply_bbr_tcp_optimization.sh
    ├── find_optimal_mtu.sh
    ├── manage_ports.sh          # Add/list ports on Server A
    ├── status.sh                # Service and config health
    ├── troubleshoot.sh          # Common Xray issues
    └── validate_and_fix_config.sh
```

## Helper scripts (on the server)

Copy or run from a cloned repo (root required):

```bash
sudo bash scripts/status.sh quick
sudo bash scripts/troubleshoot.sh
sudo bash scripts/manage_ports.sh list
sudo bash scripts/apply_bbr_tcp_optimization.sh
```

## Requirements

- Linux with **systemd**
- **root** for install and service management
- **bash**, **curl**, **jq** (installer installs missing tools where possible)
- Open firewall ports you select during setup
- For XHTTP/Reality with a domain: DNS pointing to the correct server

The installer targets current Xray (26.11.9). Hop outbounds use the flat `settings` fields (`address`, `port`, `id` or `method`), which 26.11.9 accepts and the next release requires. Two core changes are written into the config so an updated binary still accepts the tunnel: port forwards to `127.0.0.1` include a freedom `finalRules` allow, and a VLESS hop with no TLS or REALITY (plain TCP, XHTTP, WebSocket, gRPC, KCP) gets an ML-KEM encryption pair from `xray vlessenc`. Paste the decryption or encryption line the installer prints onto the next server. Reality, Hysteria 2, XHTTP/3, and Shadowsocks hops stay as they are.

## Troubleshooting

1. Re-run via `server.sh` to ensure a fresh `install` from GitHub.
2. `sudo systemctl status xray-a` (or `xray-b` / `xray-m`)
3. `sudo journalctl -u xray-a -n 50 --no-pager`
4. `sudo bash scripts/troubleshoot.sh`
5. `sudo xray run -test -config /etc/xray/a.json`

If you see garbled terminal output (`$'\E[?12'`, `\EP1+r...`), the local `install` file is corrupted — use `server.sh` or re-download from GitHub.

## License

MIT — see [LICENSE](LICENSE).

## Persian documentation

See [README_FA.md](README_FA.md).
