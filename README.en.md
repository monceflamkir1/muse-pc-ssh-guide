<div align="center">

# Connect Muse to Your PC with Tailscale + SSH

![Tailscale](https://img.shields.io/badge/Tailscale-VPN-0E7490) ![SSH](https://img.shields.io/badge/SSH-secure-0B2A4D) ![Windows](https://img.shields.io/badge/Windows-supported-22D3EE) ![Linux](https://img.shields.io/badge/Linux-supported-3DDC97)

**[العربية](README.ar.md) · [Français](README.fr.md) · [English](README.en.md)**

<img src="assets/hero.svg" alt="Muse connected to a PC" width="860">

> **Jump straight to your system:** [🪟 Windows](#windows) · [🟠 Ubuntu-based](#ubuntu-based) · [🔵 Debian](#debian) · [🏹 Arch-based](#arch-based)


</div>

A practical, secure guide to connecting **Muse** to your computer so it can work on it directly through your private Tailscale network and public-key SSH.

## ✨ What does the connection enable?

Once connected, Muse can install programs, customize the desktop, fix problems, organize files, and help with projects and video editing directly on the PC, as long as it stays on and online.

<img src="assets/connection-diagram.svg" alt="Connection diagram" width="860">

## 🧰 What will you need? / Required tools

| Tool | Why? |
|---|---|
| **Muse** | The assistant that will work on your computer |
| **A Tailscale account** | To connect Muse and your PC on a private, secure network |
| **A computer** | Windows, Ubuntu-based, Debian, or Arch-based, kept powered on |
| **An internet connection** | Required to keep the connection active |
| **An SSH server** | So Muse can access the PC securely |
| **Muse’s public key** | Added to `authorized_keys` — never the private key |
| **Admin / sudo rights** | To install Tailscale and SSH and enable the services |

## 🗺️ OS / Supported systems

| OS | SSH service | Package manager |
|---|---|---|
| Windows | OpenSSH Server | Optional features |
| Ubuntu-based | `ssh` | `apt` |
| Debian | `ssh` | `apt` |
| Arch-based | `sshd` | `pacman` |


## 1️⃣ Tailscale + SSH

1. Install Tailscale and approve the device.
2. Enable the SSH server.
3. Add Muse’s public key.
4. Keep the computer on and connected to the internet.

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
```

## ✅ Verify

Run these commands and share the output with Muse to finish connecting:

```bash
whoami
hostname
tailscale ip -4
```

<img src="assets/terminal-example.svg" alt="Terminal example" width="860">

## ⚠️ Security

Never share your password or private key. Only the public key is added to the computer. Review every command before running it; you can cut access at any time by stopping SSH or Tailscale.


