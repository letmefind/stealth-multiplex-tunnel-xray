# تونل Stealth Multiplex

یک نصب‌کننده برای مسیر از سرور ورودی تا سرور خروجی. کلاینت به ورودی وصل می‌شود. خروجی هر پورت را به سرویس محلی روی `127.0.0.1` می‌رساند (مثلاً پنلی مثل XMPlus، یا هر برنامه‌ای که از قبل روی همان پورت گوش می‌دهد).

سه ابزار در یک منو:

| گزینه | ابزار | کی به کار می‌آید |
|--------|------|------------------|
| **1** | [Xray-core](https://github.com/XTLS/Xray-core) | هاپ رمزشده: Reality، XHTTP، Hysteria 2، Shadowsocks 2022 و بقیه |
| **2** | [Easy-paqet](https://github.com/letmefind/Easy-paqet) | تونل Paqet. منو نصب‌کنندهٔ همان مخزن را دانلود و اجرا می‌کند |
| **3** | [ReverseTlsTunnel](https://github.com/radkesvat/ReverseTlsTunnel) نسخه V7.1 | خروجی مستقیم در دسترس نیست. ایران گوش می‌دهد، خارج به ایران وصل می‌شود، و هر پورت کلاینت روی خارج باز می‌شود |

## نصب

روی هر سرور لینوکس، با root:

```bash
curl -fsSL -H "Cache-Control: no-cache" "https://raw.githubusercontent.com/letmefind/stealth-multiplex-tunnel-xray/main/server.sh?$(date +%s)" -o server.sh
sudo bash server.sh
```

`server.sh` همیشه فایل `install` تازه را می‌گیرد. اگر `server.sh` قدیمی روی سرور مانده، قبل از نصب دوباره دانلودش کنید.

## تونل Xray

**مستقیم.** اول **سرور B** (خروجی) را نصب کنید، بعد **سرور A** (ورودی). A به B وصل می‌شود. B هر پورت کلاینت را به `127.0.0.1` روی همان پورت می‌فرستد.

**میانی.** ترتیب نصب **B**، بعد **M**، بعد **A** است. مسیر A → M → B است. لینک A→M و لینک M→B هر کدام UUID جدا دارند. روی A مقدارهایی را بگذارید که نصب M چاپ کرده است.

پایان هر نصب، آدرسی را چاپ می‌کند که مرحلهٔ بعد لازم دارد:

- سرور B آدرس **Server B IP** را برای A (یا برای M) چاپ می‌کند
- سرور M آدرس **Server M IP** را برای A چاپ می‌کند
- سرور A آدرس **Server A IP** را برای کلاینت چاپ می‌کند

این خلاصه را فقط به سرور بعدی ببرید. در چت عمومی، تیکت، یا اسکرین‌شات نگذارید.

همان transport را روی همهٔ hopها انتخاب کنید:

| # | Transport |
|---|-----------|
| 1 | XHTTP + Reality |
| 2 | XHTTP |
| 3 | TCP |
| 4 | TCP + Reality |
| 5 | WebSocket |
| 6 | gRPC |
| 7 | KCP (UDP، پورت تونل 2053) |
| 8 | Hysteria 2 |
| 9 | XHTTP/3 (نیاز به دامنه) |
| 10–15 | Shadowsocks 2022 روی TCP، TLS، XHTTP، WebSocket، gRPC یا KCP |

Reality، Hysteria 2، XHTTP/3 و Shadowsocks خودشان محافظت دارند. هاپ سادهٔ VLESS (TCP، XHTTP، WebSocket، gRPC، KCP) یک خط رمز از `xray vlessenc` می‌گیرد. مقدار decryption یا encryption چاپ‌شده را روی سرور بعدی وارد کنید.

نصب‌کننده با Xray فعلی (26.11.9) نوشته شده است. فوروارد پورت شامل اجازهٔ freedom برای `127.0.0.1` است، چون این نسخه آن را لازم دارد.

```bash
sudo bash install xray b
sudo bash install xray middle b
sudo bash install xray m
sudo bash install xray a
```

## تونل Reverse TLS

اول ایران را نصب کنید، بعد خارج. SNI و رمز روی هر دو یکی است. ایران این‌ها را چاپ می‌کند:

- **Iran server IP** — این را روی خارج وارد کنید
- **Iran control port** — پورتی که خارج با آن به ایران وصل می‌شود

**یک پورت.** ایران روی یک پورت گوش می‌دهد. خارج تونل را به یک پورت محلی می‌فرستد.

**چند پورت.** پورت‌هایی که روی خارج از قبل باز هستند را وارد کنید، مثلاً `2053,8080,8443`. ایران فقط همان پورت‌ها را باز می‌کند. کمترین شماره، پورت کنترل است. کلاینتی که به ایران روی `8080` وصل شود به `127.0.0.1:8080` روی خارج می‌رسد. روی هر دو سرور حالت چند پورت را انتخاب کنید.

سرویس بعد از خطا دوباره بالا می‌آید، اتصال را هر ۴۸۰۰ ثانیه تازه می‌کند، و فایروال را خاموش نمی‌کند. پورت SSH یعنی ۲۲ در فهرست گوش دادن نیست.

## بعد از نصب

| مسیر | دسترسی |
|------|--------|
| `/etc/xray/a.json` و `b.json` و `m.json` | `600`، فقط root |
| `/etc/rtt/rtt.env` | `600`، فقط root. رمز RTT و IP ایران اینجاست |
| `/var/log/xray/` | `700`، فقط root |
| سرویس‌ها | `xray-a`، `xray-b`، `xray-m`، `rtt-iran`، `rtt-kharej` |

رمز RTT داخل فایل systemd نوشته نمی‌شود. تا وقتی برنامه در حال اجراست، root آن را در فهرست فرایندها می‌بیند، چون خود برنامه رمز را به‌صورت آرگومان می‌گیرد.

اسکریپت‌های کمکی، از کلون همین مخزن:

```bash
sudo bash scripts/status.sh quick
sudo bash scripts/troubleshoot.sh
sudo bash scripts/manage_ports.sh list
```

## اگر بالا نیامد

```bash
sudo systemctl status xray-a
sudo journalctl -u xray-a -n 50 --no-pager
sudo xray run -test -config /etc/xray/a.json
```

برای `xray-b`، `xray-m`، `rtt-iran` یا `rtt-kharej` همین کار را بکنید. خروجی به‌هم‌ریختهٔ ترمینال یعنی فایل محلی `install` خراب است. `server.sh` را دوباره دانلود کنید.

## نیازها

لینوکس با systemd، root، bash و curl. نصب‌کننده در حد امکان ابزارهای لازم را اضافه می‌کند (`jq`، unzip، و برای چند پورت RTT بسته‌های `iptables` و `lsof`). پورت‌هایی که انتخاب کردید را باز بگذارید. برای transport دامنه‌ای، DNS را به سروری بدهید که آن نام را نشان می‌دهد.

## مجوز

MIT. راهنمای انگلیسی: [README.md](README.md).
