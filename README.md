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

The Waydroid repository for `resolute` is now set up and the package is installed:

```bash
# Set up repository (supports 'resolute' natively now!)
curl https://repo.waydro.id | sudo bash -s resolute
sudo apt install waydroid -y
```

### Initialization

I have already initialized Waydroid with the system and vendor images:

```bash
sudo waydroid init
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

### Testing Waydroid

Waydroid is now ready for you to test. You can find it in your application menu or launch it from the terminal.
