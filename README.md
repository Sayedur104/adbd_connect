# WiFi দিয়ে ADB (Developer Options ছাড়া) — Step by Step

ফোন: Infinix X6876 (rooted, KernelSU) | ল্যাপটপ: Windows

---

## ০. যা যা লাগবে

- Root করা ফোন (KernelSU / Magisk), Termux-এ root অনুমতি
- ল্যাপটপ ও ফোন **একই WiFi**-তে
- ল্যাপটপে ইন্টারনেট (platform-tools নামাতে)

---

## ১. ফোনে — Termux খুলে root নাও

```bash
su
```

প্রম্পট `#` হলে বুঝবে root হয়েছে।

---

## ২. ফোনে — adbd কে TCP পোর্টে চালু করো

```bash
settings put global development_settings_enabled 1
settings put global adb_enabled 1
setprop service.adb.tcp.port 5555
setprop persist.adb.tcp.port 5555
setprop ctl.restart adbd
```

`ctl.restart` কাজ না করলে:

```bash
stop adbd
start adbd
```

যাচাই:

```bash
getprop service.adb.tcp.port
ss -lntp | grep 5555
```

`5555` আর `LISTEN ... *:5555 ... adbd` দেখাবে।

ফোনের IP নাও:

```bash
ip -4 addr show wlan0 | grep inet
```

যেমন: `inet 192.168.0.102/24` → IP = `192.168.0.102`

---

## ৩. ল্যাপটপে — platform-tools ইনস্টল

PowerShell খুলে:

```powershell
$zip = "$env:TEMP\platform-tools.zip"
Invoke-WebRequest -Uri 'https://dl.google.com/android/repository/platform-tools-latest-windows.zip' -OutFile $zip -UseBasicParsing
Expand-Archive -Path $zip -DestinationPath 'C:\' -Force
Remove-Item $zip -Force
```

PATH-এ যোগ করো (একবারই):

```powershell
[Environment]::SetEnvironmentVariable('Path', [Environment]::GetEnvironmentVariable('Path','User') + ';C:\platform-tools', 'User')
```

নতুন PowerShell খুলে যাচাই:

```powershell
adb version
```

---

## ৪. ল্যাপটপে — keypair তৈরি

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.android" | Out-Null
adb keygen "$env:USERPROFILE\.android\adbkey"
```

পাবলিক key দেখো:

```powershell
Get-Content "$env:USERPROFILE\.android\adbkey.pub"
```

আউটপুট হবে এমন: `QAAAAD2d...AAQA= allid@SAYEDUR`
→ **শুধু প্রথম অংশটা** (`QAAAAD2d...AAQA=`) কপি করো, `allid@SAYEDUR` বাদ।

---

## ৫. ফোনে — key বসাও (root)

Termux-এ (root):

```bash
mkdir -p /data/misc/adb

cat > /data/misc/adb/adb_keys <<'EOF'
এখানে-কপি-করা-key-পেস্ট-করো
EOF
```

---

## ৬. ফোনে — permission ও SELinux ঠিক করো

```bash
chown system:shell /data/misc/adb/adb_keys
chmod 640 /data/misc/adb/adb_keys
restorecon -R /data/misc/adb
chcon u:object_r:adb_keys_file:s0 /data/misc/adb/adb_keys 2>/dev/null
```

যাচাই:

```bash
ls -lZ /data/misc/adb/adb_keys
```

এরকম দেখাবে:
`-rw-r----- 1 system shell u:object_r:adb_keys_file:s0 701 ... adb_keys`

---

## ৭. ফোনে — adbd রিস্টার্ট

```bash
setprop ctl.restart adbd
```

---

## ৮. ল্যাপটপে — কানেক্ট

```powershell
adb kill-server
adb connect 192.168.0.102:5555
adb devices
```

`device` দেখালে সফল। `unauthorized` এলে ১০ নম্বর দেখো।

---

## ৯. যাচাই (root শেল)

```powershell
adb shell id
```

`uid=0(root)` দেখাবে।

---

## ১০. সমস্যা হলে

| সমস্যা | সমাধান |
|---|---|
| `cannot connect` | একই WiFi কিনা, রাউটারে AP isolation বন্ধ, Windows Firewall Allow |
| `unauthorized` | `su` → `resetprop ro.adb.secure 0` → `setprop ctl.restart adbd` → আবার connect |
| `offline` | `adb kill-server` → `adb connect <ip>:5555` |
| পোর্ট লিসেন না | `setprop service.adb.tcp.port 5555` → `setprop ctl.restart adbd` |
| রিবুটের পর | `persist.adb.tcp.port=5555` থাকায় পোর্ট খুলবে; শুধু IP বদলালে নতুন IP দিয়ে connect |

---

## ১১. বন্ধ করা (নিরাপত্তা)

```bash
su
setprop service.adb.tcp.port -1
setprop persist.adb.tcp.port -1
setprop ctl.restart adbd
```

`adb_keys` ফাইলটা রেখে দাও — পরেরবার কানেক্ট করলে আর কোনো ডায়ালগ আসবে না।

---

## ১২. পরেরবার শুধু

```bash
# ফোনে
su
setprop service.adb.tcp.port 5555
setprop ctl.restart adbd
ip -4 addr show wlan0 | grep inet
```

```powershell
# ল্যাপটপে
adb connect <ip>:5555
```
