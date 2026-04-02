---
format: gfm
eval: false
toc: true
title: Install tools for Edubuntu 2026
---

This repository contains instructions and scripts for setting up a Dell Latitude 3140 with Edubuntu 26.04 'Resolute Raccoon'.
It assumes a **minimal install** was performed to keep the system lean.

## Getting Add-ons from the Command Line

Edubuntu comes with many great educational apps, but you can install more using `apt` or `flatpak`.

### Educational Apps via apt

I have installed `gcompris-qt` and `tuxpaint` as examples:

```bash
sudo apt update
sudo apt install gcompris-qt tuxpaint -y
```

### System Utilities

Essential tools like `curl`, `git`, `gh`, `ripgrep`, and `fd-find` are also installed:

```bash
sudo apt install curl git gh ripgrep fd-find -y
```

## User Management

Managing users for your family can be done efficiently from the command line.

### Adding Children (Standard Users)

The users `kit` and `rosa` have been added as standard users:

```bash
# Add user Kit
sudo adduser kit --disabled-password --gecos ""
# Add user Rosa
sudo adduser rosa --disabled-password --gecos ""
```

### Adding Admins (Parent Users) with Passwordless Sudo

The user `elif` has been added as an admin with passwordless sudo:

```bash
# Add user elif
sudo adduser elif --disabled-password --gecos ""
# Grant sudo access
sudo usermod -aG sudo elif
# Enable passwordless sudo for elif
echo "elif ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/elif
```

I've also enabled passwordless sudo for `robin`:

```bash
echo "robin ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/robin
```

## Installing Waydroid

Waydroid allows you to run Android apps on Linux with near-native performance.

### Installation

The Waydroid repository for `resolute` is set up and the package is installed:

```bash
# Set up repository (supports 'resolute' natively now!)
curl https://repo.waydro.id | sudo bash -s resolute
sudo apt install waydroid -y
```

### Initialization (GAPPS Version)

I have initialized Waydroid with the **GAPPS** image, which includes the **Google Play Store** and Google Mobile Services (GMS):

```bash
# Force initialize with GAPPS image
sudo waydroid init -f -s GAPPS
```

### Starting Waydroid

To start using Waydroid, you can run:

```bash
# Start the session (from your user account)
waydroid session start
```

And then in another terminal or via the application launcher:

```bash
# Show the Android UI
waydroid show-full-ui
```

# Installing Apps in Waydroid

Now that Waydroid is running, you can install Android apps (`.apk` files) using these methods.

### 1. Command Line Installation
If you have an APK file on your Ubuntu system:

```bash
waydroid app install path/to/app.apk
```

### 2. Installing an App Store (Recommended)
For browsing apps directly inside Waydroid, install F-Droid:

```bash
wget https://f-droid.org/F-Droid.apk
waydroid app install F-Droid.apk
```

### 3. Google Play Store & GMS

The standard Waydroid install is "Vanilla" (no Google Services). For official apps like *YouTube Kids*, you have two options:

#### Option A: Fresh Install with GAPPS (Easiest)
Wipe your current Waydroid setup and re-initialize with the GAPPS image:
```bash
sudo waydroid init -f -s GAPPS
```

#### Option B: Add Google Services (MindTheGapps)
Use a script to install Google Services on your existing Vanilla image:
```bash
# 1. Install dependencies
sudo apt install python3-lxml -y
# 2. Clone the helper script
git clone https://github.com/casualsnek/waydroid_script
cd waydroid_script
# 3. Install MindTheGapps
sudo python3 main.py install libhoudini gapps
```
*(Note: `libhoudini` provides ARM translation for running ARM-only Android apps on your Intel N200 chip).*
