<div dir="rtl" align="right">

<div align="center">

# ربط Muse بالحاسوب عبر Tailscale + SSH

![Tailscale](https://img.shields.io/badge/Tailscale-VPN-0E7490) ![SSH](https://img.shields.io/badge/SSH-secure-0B2A4D) ![Windows](https://img.shields.io/badge/Windows-supported-22D3EE) ![Linux](https://img.shields.io/badge/Linux-supported-3DDC97)

**[العربية](README.ar.md) · [Français](README.fr.md) · [English](README.en.md)**

<img src="assets/hero.svg" alt="Muse connected to a PC" width="860">

</div>

دليل عملي وآمن لربط **Muse** بحاسوبك حتى يعمل عليه مباشرة عبر شبكة Tailscale الخاصة واتصال SSH بالمفتاح العمومي.

## ✨ ماذا يتيح الربط؟

بعد الربط يستطيع Muse تثبيت البرامج، ضبط المظهر، إصلاح المشاكل، تنظيم الملفات والمساعدة في المشاريع والمونتاج مباشرة على الحاسوب، بشرط بقائه مشغّلاً ومتصلاً بالإنترنت.

<img src="assets/connection-diagram.svg" alt="Connection diagram" width="860">

## 🗺️ OS / الأنظمة المدعومة

| OS | SSH service | Package manager |
|---|---|---|
| Windows | OpenSSH Server | Optional features |
| Ubuntu-based | `ssh` | `apt` |
| Debian | `ssh` | `apt` |
| Arch-based | `sshd` | `pacman` |


## 1️⃣ Tailscale + SSH

1. ثبّت Tailscale ووافق على ربط الجهاز.
2. فعّل خادم SSH.
3. أضف المفتاح العمومي الخاص بـ Muse.
4. أبقِ الحاسوب مشغّلاً ومتصلاً بالإنترنت.

## 🪟 Windows

ثبّت Tailscale من الموقع الرسمي، ثم فعّل OpenSSH Server من **Settings → System → Optional features**، ونفّذ في PowerShell كمسؤول:

```powershell
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

## 🟠 Ubuntu-based

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo ufw allow ssh
```

## 🔵 Debian

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

## 🏹 Arch-based

```bash
sudo pacman -Syu tailscale openssh
sudo systemctl enable --now tailscaled
sudo tailscale up
sudo systemctl enable --now sshd
```

## 🔑 Public key

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
echo 'PUBLIC_KEY_HERE' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

## ✅ التحقق

نفّذ الأوامر التالية وشارك النتائج مع Muse لإتمام الربط:

```bash
whoami
hostname
tailscale ip -4
```

<img src="assets/terminal-example.svg" alt="Terminal example" width="860">

## ⚠️ تنبيه أمني

لا تشارك كلمة السر ولا المفتاح الخاص أبداً. المفتاح العمومي فقط هو ما يُضاف إلى الحاسوب. راجع أي أمر قبل تنفيذه، ويمكنك قطع الاتصال في أي وقت بإيقاف SSH أو Tailscale.



</div>
