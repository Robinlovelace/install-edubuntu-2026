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

It is recommended to have a generic `parents` account with a shared password for flexibility. This allows either parent to log in or perform administrative tasks without needing to switch accounts.

```bash
# Add user parents
sudo adduser parents --disabled-password --gecos ""
# Grant sudo access
sudo usermod -aG sudo parents
# Enable passwordless sudo for parents
echo "parents ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/parents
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

### Waydroid Shell & Configuration

You can access the Android shell to perform advanced configuration:

```bash
sudo waydroid shell
```

For example, to disable the lockscreen:

```bash
settings put secure lockscreendisabled 1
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

The system is now initialized with the **GAPPS** image, which includes the **Google Play Store**.

#### Troubleshooting the Play Store
- **"Device is not Play Protect certified":** If you see this, you must register your Android ID with Google.
  1. Get your ID: `sudo waydroid shell` then run `sqlite3 /data/data/com.google.android.gsf/databases/gservices.db "SELECT value FROM main WHERE name='android_id';"`
  2. Register it at [google.com/android/uncertified](https://www.google.com/android/uncertified/).
  3. Wait 10-20 minutes and restart Waydroid.

#### Connectivity & Setup
- **Wi-Fi Searching:** Waydroid uses your Linux host's internet. On the "Searching for Wi-Fi" screen, select **"Set up offline"** or **"Skip"**. If internet doesn't work, run:
  ```bash
  sudo ufw allow in on waydroid0
  sudo ufw route allow in on waydroid0 out on $(ip route | grep default | awk '{print $5}')
  sudo systemctl restart waydroid-container
  ```

#### Data Transfer
- **Cloud Sync:** Log in with the same Google account; most educational apps will sync progress automatically.
- **Manual File Transfer:** You can drop files directly into the Waydroid "SD Card" folder on Linux: `~/.local/share/waydroid/data/media/0/`

### 4. Aurora Store (Plan C & Failsafe)

If the Play Store hides apps (like *Khan Academy Kids*) due to architecture filtering, use the **Aurora Store**.

#### Installation
```bash
wget -O AuroraStore.apk https://f-droid.org/repo/com.aurora.store_45.apk
waydroid app install AuroraStore.apk
```

#### Initial Setup
1. Open **Aurora Store** and select **Session Installer**.
2. Log in using the **Anonymous** option.
3. **CRITICAL STEP (Spoofing):**
   - Go to **Settings** > **Networking** > **Spoof**.
   - Select a popular ARM tablet (e.g., **Samsung Galaxy Tab S8**).
   - This tricks the store into showing ARM-only and tablet-optimized apps.

#### How Apps Appear
- **In Waydroid:** Apps appear in the standard Android app drawer.
- **In Ubuntu:** Installed Android apps automatically appear in your **Ubuntu Application Menu** (Super/Windows key). You can pin them to your dock just like native Linux apps.

## ARM App Support (libhoudini)
...

Most Android apps (like *Khan Academy Kids*) are built for ARM processors. To run them on the Intel N200, you need a translation layer.

### Installing libhoudini
We use the community `waydroid_script` to install the translation layer:

```bash
sudo apt install python3-venv python3-pip lxml -y
git clone https://github.com/casualsnek/waydroid_script
cd waydroid_script
python3 -m venv venv
venv/bin/pip install -r requirements.txt
sudo venv/bin/python3 main.py install libhoudini
sudo systemctl restart waydroid-container
```

## System Maintenance & Optimization

### Firmware Updates
The Dell Latitude 3140 supports firmware updates via `fwupdmgr`. This is important for BIOS and Secure Boot updates.

```bash
sudo fwupdmgr get-updates
sudo fwupdmgr update
```

*Note: If the reboot command fails with an `InhibitorLock`, simply reboot manually from the GNOME menu or use `sudo reboot`.*

### Power Management (Battery Life)
The Intel N200 is efficient, but `tlp` helps maximize battery life on the Dell 3140:

```bash
sudo apt install tlp tlp-rdw -y
sudo tlp start
```

### Security (Firewall)
When using Waydroid, the firewall must be configured to allow network traffic to pass through the container:

```bash
sudo ufw enable
sudo ufw allow in on waydroid0
sudo ufw route allow in on waydroid0 out on $(ip route | grep default | awk '{print $5}')
```

### Cleanup
To keep the system lean (important for the minimal install), occasionally clean up old packages:

```bash
sudo apt autoremove -y
sudo apt clean
```

