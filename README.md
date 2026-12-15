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
