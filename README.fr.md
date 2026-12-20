<div align="center">

# Connecter Muse à votre PC via Tailscale + SSH

![Tailscale](https://img.shields.io/badge/Tailscale-VPN-0E7490) ![SSH](https://img.shields.io/badge/SSH-secure-0B2A4D) ![Windows](https://img.shields.io/badge/Windows-supported-22D3EE) ![Linux](https://img.shields.io/badge/Linux-supported-3DDC97)

**[العربية](README.ar.md) · [Français](README.fr.md) · [English](README.en.md)**

<img src="assets/hero.svg" alt="Muse connected to a PC" width="860">

> **Aller directement à votre système :** [🪟 Windows](#windows) · [🟠 Ubuntu-based](#ubuntu-based) · [🔵 Debian](#debian) · [🏹 Arch-based](#arch-based)


</div>

Guide pratique et sécurisé pour connecter **Muse** à votre ordinateur afin qu’il puisse y travailler directement via le réseau privé Tailscale et SSH par clé publique.

## ✨ Que permet la connexion ?

Une fois connecté, Muse peut installer des programmes, personnaliser l’apparence, corriger des problèmes, organiser des fichiers et aider sur des projets et du montage directement sur le PC, tant qu’il reste allumé et connecté à Internet.

<img src="assets/connection-diagram.svg" alt="Connection diagram" width="860">

## 🧰 De quoi aurez-vous besoin ? / Outils nécessaires

| Outil | Pourquoi ? |
|---|---|
| **Muse** | L’assistant qui travaillera sur l’ordinateur |
| **Un compte Tailscale** | Pour relier Muse et le PC dans un réseau privé sécurisé |
| **Un ordinateur** | Windows, Ubuntu-based, Debian ou Arch-based, qui reste allumé |
| **Une connexion Internet** | Indispensable pour garder la connexion active |
| **Un serveur SSH** | Pour permettre à Muse d’accéder au PC en sécurité |
| **La clé publique de Muse** | À ajouter dans `authorized_keys` — jamais la clé privée |
| **Des droits admin / sudo** | Pour installer Tailscale et SSH et activer les services |

## 🗺️ OS / Systèmes pris en charge

| OS | SSH service | Package manager |
|---|---|---|
| Windows | OpenSSH Server | Optional features |
| Ubuntu-based | `ssh` | `apt` |
| Debian | `ssh` | `apt` |
| Arch-based | `sshd` | `pacman` |


## 1️⃣ Tailscale + SSH

1. Installez Tailscale et approuvez l’appareil.
2. Activez le serveur SSH.
3. Ajoutez la clé publique de Muse.
4. Gardez le PC allumé et connecté à Internet.

<a id="windows"></a>

## 🪟 Windows

Installez Tailscale depuis le site officiel, activez OpenSSH Server dans **Settings → System → Optional features**, puis exécutez dans PowerShell en administrateur :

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

## ✅ Vérification

Exécutez ces commandes et partagez le résultat avec Muse pour terminer la connexion :

```bash
whoami
hostname
tailscale ip -4
```

<img src="assets/terminal-example.svg" alt="Terminal example" width="860">

## ⚠️ Sécurité

Ne partagez jamais votre mot de passe ni votre clé privée. Seule la clé publique est ajoutée au PC. Relisez chaque commande avant exécution ; vous pouvez couper l’accès à tout moment en arrêtant SSH ou Tailscale.


