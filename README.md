# Stealth Multiplex Tunnel

One installer for the path from an entry server to an exit server. Clients connect to the entry. The exit delivers each port to a local service on `127.0.0.1` (a panel such as XMPlus, or anything else already listening there).

Three tools, one menu:

| Choice | Tool | Use it when |
|--------|------|-------------|
| **1** | [Xray-core](https://github.com/XTLS/Xray-core) | You want a modern encrypted hop: Reality, XHTTP, Hysteria 2, Shadowsocks 2022, and others |
| **2** | [Easy-paqet](https://github.com/letmefind/Easy-paqet) | You want the Paqet tunnel. The menu downloads and runs that installer |
| **3** | [ReverseTlsTunnel](https://github.com/radkesvat/ReverseTlsTunnel) V7.1 | The exit cannot be reached directly. Iran listens, Kharej dials Iran, and each client port opens on Kharej |

## Install

On each Linux server, as root:

```bash
curl -fsSL -H "Cache-Control: no-cache" "https://raw.githubusercontent.com/letmefind/stealth-multiplex-tunnel-xray/main/server.sh?$(date +%s)" -o server.sh
sudo bash server.sh
```

`server.sh` always fetches the current `install` script. An old copy of `server.sh` on the server can still be stale, so download it again before a new setup.

## Xray tunnel

**Direct.** Install **Server B** (exit) first, then **Server A** (entry). A connects to B. B forwards each client port to `127.0.0.1` on that same port.

**Middle.** Install **B**, then **M**, then **A**. Traffic goes A → M → B. The A→M link and the M→B link each get their own UUID. On A, paste the values printed by M.

At the end of each install the summary prints the address the next step needs:

- Server B prints **Server B IP** for A (or for M)
- Server M prints **Server M IP** for A
- Server A prints **Server A IP** for your clients

Copy that summary to the next server. Keep it off public chats, tickets, and screenshots.

Pick the same transport on every hop:

| # | Transport |
|---|-----------|
| 1 | XHTTP + Reality |
| 2 | XHTTP |
| 3 | TCP |
| 4 | TCP + Reality |
| 5 | WebSocket |
| 6 | gRPC |
| 7 | KCP (UDP, tunnel port 2053) |
| 8 | Hysteria 2 |
| 9 | XHTTP/3 (needs a domain) |
| 10–15 | Shadowsocks 2022 over TCP, TLS, XHTTP, WebSocket, gRPC, or KCP |

Reality, Hysteria 2, XHTTP/3, and Shadowsocks carry their own protection. A plain VLESS hop (TCP, XHTTP, WebSocket, gRPC, KCP) gets an encryption line from `xray vlessenc`. Paste the printed decryption or encryption value on the next server.

The installer uses current Xray (26.11.9). Port forwards include a freedom allow for `127.0.0.1`, which that release requires.

```bash
sudo bash install xray b
sudo bash install xray middle b
sudo bash install xray m
sudo bash install xray a
```

## Reverse TLS Tunnel

Install Iran first, then Kharej. Both sides use the same SNI and password. Iran prints:

- **Iran server IP** — enter this on Kharej
- **Iran control port** — the port Kharej dials

**One port.** Iran listens on one port. Kharej forwards that tunnel to a single local port.

**Multiport.** Enter the ports already listening on Kharej, for example `2053,8080,8443`. Iran opens only those ports. The lowest one is the control port. A client that connects to Iran `8080` arrives at Kharej `127.0.0.1:8080`. Choose multiport on both sides.

The service restarts on failure, refreshes connections every 4800 seconds, and leaves the firewall enabled. SSH port 22 is not part of the listen set.

## After install

| Path | Mode |
|------|------|
| `/etc/xray/a.json`, `b.json`, `m.json` | `600`, root |
| `/etc/rtt/rtt.env` | `600`, root. Holds the RTT password and Iran IP |
| `/var/log/xray/` | `700`, root |
| Services | `xray-a`, `xray-b`, `xray-m`, `rtt-iran`, `rtt-kharej` |

The RTT password is not written into the systemd unit. While the process is running it is still visible to root in the process list, because the RTT program takes it as an argument.

Helper scripts, from a clone of this repo:

```bash
sudo bash scripts/status.sh quick
sudo bash scripts/troubleshoot.sh
sudo bash scripts/manage_ports.sh list
```

## If it does not start

```bash
sudo systemctl status xray-a
sudo journalctl -u xray-a -n 50 --no-pager
sudo xray run -test -config /etc/xray/a.json
```

Use `xray-b`, `xray-m`, `rtt-iran`, or `rtt-kharej` the same way. Garbled terminal output means the local `install` file is damaged. Download `server.sh` again.

## Requirements

Linux with systemd, root, bash, and curl. The installer adds what it can (`jq`, unzip, and for RTT multiport `iptables` and `lsof`). Open the ports you chose. For a domain transport, point DNS at the server that presents that name.

## License

MIT. Persian guide: [README_FA.md](README_FA.md).
