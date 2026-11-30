# تونل Stealth Multiplex (Xray)

نصب‌کنندهٔ تعاملی تونل **VLESS** با [Xray-core](https://github.com/XTLS/Xray-core): چند پورت روی **سرور A** (ورودی) و inbound متناظر روی **سرور B** (مقصد). در صورت نیاز، **سرور M** برای مسیر **A → M → B**.

## شروع سریع

روی هر سرور (با root):

```bash
curl -fsSL https://raw.githubusercontent.com/letmefind/stealth-multiplex-tunnel-xray/main/server.sh -o server.sh
chmod +x server.sh
sudo bash server.sh
```

`server.sh` آخرین `install` را از گیت‌هاب می‌گیرد و اجرا می‌کند (از فایل خراب محلی جلوگیری می‌کند).

منوی اول می‌تواند [Easy-paqet](https://github.com/letmefind/Easy-paqet) را هم شروع کند (گزینه **2** یا `sudo bash install paqet`). اسکریپت `paqet.sh` از همان مخزن دانلود و اجرا می‌شود.

گزینه **3** (`sudo bash install rtt`) تونل معکوس [ReverseTlsTunnel](https://github.com/radkesvat/ReverseTlsTunnel) نسخه V7.1 را نصب می‌کند. ایران گوش می‌دهد و خارج به ایران وصل می‌شود و ترافیک را به `127.0.0.1` می‌فرستد. SNI و رمز روی هر دو یکی است. یک پورت، یا مالتی‌پورت: پورت‌های سرویس خارج را وارد کنید (مثلاً `2053,8080,8443`). ایران فقط همان پورت‌ها را باز می‌کند. کمترین پورت، پورت کنترل ایران است و در پایان نصب ایران چاپ می‌شود. خارج باید همان شماره را بزند و `--toport:multiport` باشد. کلاینت روی پورت `8080` ایران به `127.0.0.1:8080` خارج می‌رسد. سرویس با `--connection-age:4800` دوباره راه می‌افتد و فایروال را خاموش نمی‌کند.

یا:

```bash
sudo bash install
```

نمونهٔ خط فرمان:

```bash
sudo bash install xray b
sudo bash install xray middle b
sudo bash install xray m
sudo bash install xray a
```

## توپولوژی

| حالت | مسیر | ترتیب نصب |
|------|------|-----------|
| **مستقیم** (پیش‌فرض) | A → B | اول B، بعد A |
| **رله میانی** | A → M → B | B → M → A |

پروتکل و transport روی همهٔ hopها یکسان باشد.

**UUID (دو پای جدا — نباید یکی باشند):**

| پای | تولید | باید برابر باشد |
|-----|--------|------------------|
| **M → B** | نصب سرور B | UUID نصب B = outbound سرور M |
| **A → M** | نصب سرور M | UUID نصب M = outbound سرور A |

روی **سرور A** (حالت middle) UUID و کلید عمومی Reality را از خروجی **نصب M** وارد کنید — UUID مربوط به B را وارد نکنید.

## پروتکل‌های transport

| # | پروتکل |
|---|--------|
| 1 | XHTTP + Reality |
| 2 | XHTTP |
| 3 | TCP خام |
| 4 | TCP + Reality |
| 5 | WebSocket |
| 6 | gRPC |
| 7 | KCP (mKCP) — پیش‌فرض: MTU 1350، TTI 20ms، uplink/downlink 500، congestion روشن، بافر 32MB، پورت تونل 2053 |
| 8 | Hysteria 2 — QUIC + TLS + Salamander. همان رمز روی همه hopها. Xray 26.3.27+ |
| 9 | XHTTP/3 — XHTTP روی HTTP/3. نیاز به دامنه و Xray 26.3.27+ |
| 10–15 | Shadowsocks 2022 — روی همان منو: TCP، TLS، XHTTP، WebSocket، gRPC، KCP. همان انتخاب و کلید روی هر دو سرور |

## مسیرها و سرویس‌ها

- پیکربندی: `/etc/xray/` (`a.json`, `b.json`, `m.json`)
- سرویس‌ها: `xray-a`, `xray-b`, `xray-m`
- لاگ: `/var/log/xray/`

نصب‌کننده با Xray فعلی (26.11.9) سازگار است. خروجی hop به شکل تخت (`address`، `port`، `id` یا `method`) نوشته می‌شود، که همین نسخه می‌پذیرد و نسخه بعد لازم دارد. فوروارد به `127.0.0.1` با قانون `finalRules` آزاد می‌شود، و hop بدون TLS یا REALITY (TCP خام، XHTTP، WebSocket، gRPC، KCP) کلید رمزنگاری VLESS می‌گیرد. خط decryption یا encryption که چاپ می‌شود را روی سرور بعدی وارد کنید. Reality، Hysteria 2، XHTTP/3 و Shadowsocks مثل قبل می‌مانند.

## اسکریپت‌های کمکی

```bash
sudo bash scripts/status.sh quick
sudo bash scripts/troubleshoot.sh
sudo bash scripts/manage_ports.sh list
sudo bash scripts/apply_bbr_tcp_optimization.sh
```

## عیب‌یابی

1. نصب مجدد با `server.sh`
2. `systemctl status xray-a` (یا b / m)
3. `journalctl -u xray-a -n 50`
4. `scripts/troubleshoot.sh`

اگر خروجی ترمینال کاراکترهای عجیب (`\E[?12` و مشابه) داشت، فایل محلی `install` خراب است — از `server.sh` استفاده کنید.

## مستندات انگلیسی

[README.md](README.md)

## مجوز

MIT — [LICENSE](LICENSE)
