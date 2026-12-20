<div align="center">

# Muse PC SSH Guide

![Tailscale](https://img.shields.io/badge/Tailscale-VPN-0E7490) ![SSH](https://img.shields.io/badge/SSH-secure-0B2A4D) ![Windows](https://img.shields.io/badge/Windows-supported-22D3EE) ![Linux](https://img.shields.io/badge/Linux-supported-3DDC97)

**[العربية](README.ar.md) · [Français](README.fr.md) · [English](README.en.md)**

<img src="assets/hero.svg" alt="Muse connected to a PC" width="860">

> **Jump straight to your system:** [🪟 Windows](#windows) · [🟠 Ubuntu-based](#ubuntu-based) · [🔵 Debian](#debian) · [🏹 Arch-based](#arch-based)


**Connect Muse to your PC securely with Tailscale + SSH.**

**اربط Muse بحاسوبك بأمان عبر Tailscale + SSH.**

**Connectez Muse à votre PC en sécurité avec Tailscale + SSH.**

</div>

| العربية | Français | English |
|---|---|---|
| [اقرأ الدليل](README.ar.md) | [Lire le guide](README.fr.md) | [Read the guide](README.en.md) |

## 🧰 شنو غادي تحتاج؟ · De quoi aurez-vous besoin ? · What will you need?

| الأداة / Outil / Tool | علاش؟ / Pourquoi ? / Why? |
|---|---|
| **Muse** | المساعد · L’assistant · The assistant |
| **Tailscale account** | شبكة خاصة آمنة · Réseau privé sécurisé · Private secure network |
| **Computer** | Windows / Ubuntu-based / Debian / Arch-based — يبقى شاعل · reste allumé · kept on |
| **Internet** | اتصال دائم · Connexion active · Active connection |
| **SSH server** | دخول آمن · Accès sécurisé · Secure access |
| **Muse public key** | في `authorized_keys` فقط · dans `authorized_keys` · in `authorized_keys` only |
| **Admin / sudo** | للتثبيت والتفعيل · Installation et activation · Install and enable services |

| OS | SSH service | Package manager |
|---|---|---|
| Windows | OpenSSH Server | Optional features |
| Ubuntu-based | `ssh` | `apt` |
| Debian | `ssh` | `apt` |
| Arch-based | `sshd` | `pacman` |



<a id="windows"></a>

## 🪟 Windows

Install Tailscale from the official website, enable OpenSSH Server in **Settings → System → Optional features**, then run in PowerShell as administrator:

```powershell
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

<a id="ubuntu-based"></a>

## 🟠 Ubuntu-based

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo ufw allow ssh
```

<a id="debian"></a>

## 🔵 Debian

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

<a id="arch-based"></a>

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
whoami
hostname
tailscale ip -4
```

> ⚠️ Never share your password or private key. Only the public key goes on the computer.
