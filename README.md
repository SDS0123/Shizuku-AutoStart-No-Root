# Shizuku AutoStart (No Root Required)
Automatically start Shizuku at boot and keep it alive while running using Tasker, Termux, and AutoInput. No root required!

## Overview
Shizuku AutoStart is an Android automation project designed to automatically start Shizuku after a device reboot and restore it whenever its service stops unexpectedly.
When the device reboots, Tasker automatically enables Wireless Debugging once the device is connected to Wi-Fi. Termux then executes the necessary ADB commands to start Shizuku and activate TCP port 5555.
Once this initial setup is complete, Shizuku can be restarted whenever its service stops without having to enable Wireless Debugging again manually.
The entire process is automated using Tasker, Termux, and AutoInput, eliminating the need for root access.
### It uses three powerful Android automation tools:
**Tasker:** Handles boot automation and background monitoring.\
**Termux:** Executes shell scripts and commands.\
**AutoInput:** Automates UI interactions when needed, particularly for Wireless Debugging and ADB pairing with Termux.

## Features
**Automatic Shizuku startup:** Starts Shizuku automatically after device boot.\
**Continuous monitoring:** Monitors Shizuku service status while the device is running.\
**Automatic recovery:** Attempts to restart Shizuku whenever its service stops.\
**Automatic ADB pairing:** Automatically pairs Termux with Wireless Debugging again if authorization is revoked.\
**Tasker, Termux, and AutoInput integration:** Combines all three tools to handle automation, command execution, and UI interactions.\
**Detailed logging:** Logs each step performed by Termux for easier monitoring and troubleshooting.\
**No root required:** Works without requiring root access.

## Requirements
*Tasker apk\
*Termux apk\
*AutoInput apk\
*Shizuku installed and paired\
*Tasker project file(SHIZUKU.prj.xml)\
*Termux script files(adb_connect.sh, adb_pair.sh, adb_reset.sh, adb_start_shizuku.sh, open_wireless_debug.sh)

## Installation and Setup
**Termux Setup:**
1. Install Termux on your device.\
2. Grant Termux the Display over other apps permission.\
3. Download script.zip from this repository.
4. Extract the ZIP file and make sure all .sh files are located directly inside:\
              Download/script/
5. Open Termux and execute the following command to create the Tasker scripts directory, move the shell scripts, and grant execution permissions:

```bash
mkdir -p ~/.termux/tasker && mv ~/storage/shared/Download/script/*.sh ~/.termux/tasker/ && chmod +x ~/.termux/tasker/*.sh
```
**Note:** If Termux cannot access your Download folder, first execute:
```bash
termux-setup-storage
```
6. Install the required packages one by one:
```bash
   pkg update
   pkg install android-tools
   pkg install curl
   pkg install netcat-openbsd
   pkg install coreutils
   pkg install expect
```
7. Verify that the required commands are available:
```bash
command -v adb curl nc timeout bash expect
```
8. Open the Termux properties file:
```bash
nano ~/.termux/termux.properties
``` 
Add or modify the following setting:
```bash
allow-external-apps=true
```
9. Save the file and completely restart Termux for the changes to take effect.

**Tasker Setup:**
1. Install Tasker on your device.
2. Open Tasker and complete its initial setup.
3. Download the Tasker project file SHIZUKU.prj.xml from this repository.
4. Import the project into Tasker.
5. Grant all necessary permissions requested by Tasker.
6. Make sure Tasker is allowed to run in the background and is not restricted by battery optimization.

**AutoInput Setup:**
1. Install AutoInput on your device.
2. Open AutoInput and complete its initial setup.
3. Grant the required permissions: Accessibility, Background autostart, and any other permissions requested by AutoInput.
4. Make sure AutoInput is allowed to run in the background.

**A few important recommendations:**\
**Termux storage:** The termux-setup-storage command is important because a fresh Termux installation generally cannot access shared storage until permission is granted.\
**External apps:** allow-external-apps=true allows external applications such as Tasker to invoke Termux commands. Only enable it for trusted applications.\
**Script directory:** mv command assumes the ZIP contains .sh files directly inside Download/script/, not inside another nested folder.

## Initialization:
1. Reboot your device and connect to WIFI.
2. Follow the pairing process.
