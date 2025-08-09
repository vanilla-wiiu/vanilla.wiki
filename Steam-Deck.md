The Steam Deck, as essentially a portable Linux PC with a tablet form factor, is a natural fit for a Wii U gamepad replacement. This guide will cover overall installation as well as some limitations that the Steam Deck imposes on Vanilla.

# Getting Started

## Force WPA Supplicant Backend (Required)

Vanilla needs to be able to acquire direct access to the Wi-Fi hardware to connect to the Wii U. By default, SteamOS utilizes `iwd` as its Wi-Fi backend, which interferes with Vanilla's inability to do this. As such, you need to disable certain system configuration files to revert the system back to `wpa_supplicant`. They are considered protected system files so renaming them requires elevated permissions.

1. Open a Terminal (Konsole).
1. If you've never used `sudo` on the Steam Deck, you may need to set a password by entering the following command into the terminal:
   ```
   passwd
   ```
1. As of SteamOS 3.7.13, Valve provides a command-line utility to change the WiFi backend from Desktop Mode.
   ```
   sudo steamos-wifi-set-backend --check # it should show up as iwd
   sudo steamos-wifi-set-backend wpa_supplicant
   ```
   Enter the password you set above when prompted.
1. After setting the WiFi backend, restart NetworkManager and make sure all instances of `iwd` are terminated so they don't conflict with Vanilla:
   ```
   sudo systemctl restart NetworkManager
   sudo systemctl stop iwd
   ```
   Your internet connection will briefly reset, but once it restores you should be able to proceed to the next step.
   If your internet connection doesn't automatically reconnect, manually reconnect to your network from the system tray.

To set your WiFi backend to `wpa_supplicant` in Gaming Mode, there exists a simple toggle in the Developer settings.
1. Navigate to `Settings > System`, and tick `Enable Developer Mode.`
1. Scroll to `Settings > Developer`, and tick `Force WPA Supplicant WiFi backend`. 

Note that there are minor issues that can occur when disabling `iwd` on the Steam Deck, hence why it is enabled by default. As such, you may want to toggle it back off when not using Vanilla. To do so, this process can be undone using the following commands:

   - Reset the WiFi backend to `iwd` with the following commands:
     ```
     sudo steamos-wifi-set-backend iwd
     sudo systemctl stop wpa_supplicant
     ```

   - Restart NetworkManager. `iwd` should automatically be loaded.
     ```
     sudo systemctl restart NetworkManager   
     ```
    
   - Finally, to disable it in Gaming Mode, navigate back to `Settings > Developer`, and untick `Force WPA Supplicant WiFi backend`.


## Installation

1. For installation, you will need to switch into **Desktop Mode**. This can be done by pressing the "STEAM" button, selecting the "Power" option, and selecting "Switch to Desktop".
1. Download Vanilla for x86_64 Linux from the [Releases](https://github.com/vanilla-wiiu/vanilla/releases/tag/continuous) section of this repository.
1. Extract the files to a folder somewhere. It is recommended you extract them somewhere within your home folder (`/home/deck`) so you have full permissions to it and it doesn't get wiped from your system upon update. For the remainder of this guide, it will be assumed you extracted the files to a folder called `/home/deck/vanilla`.

## Skip password prompt with Polkit (optional but highly recommended, and required for Gaming Mode)

Vanilla requires some low-level access to your system's wireless hardware to connect to the Wii U. This requires a small portion of it to run as root/superuser. Ordinarily, Vanilla will prompt the user for the root password when necessary, however this can be inconvenient, especially on a device without a keyboard like the Steam Deck. Additionally, in Gaming Mode, the Steam Deck is unable to show the password prompt at all, causing a `-1` error to occur in Vanilla when syncing/connecting.

As such, a Polkit rule is provided which will tell SteamOS to always allow running `vanilla-pipe` as root without needing to enter a password. Note that there are **inherent security risks** with allowing an executable to run as root without user intervention, and while vanilla-pipe doesn't do anything explicitly dangerous, we cannot make any security guarantees when doing this.

**This section assumes you've set the `passwd` and disabled read-only as described in the "force WPA Supplicant backend" section.**

1. `cd` to the `bin` folder of the extracted Vanilla files like so:
   ```
   cd /home/deck/vanilla/bin
   ```
   Change this if you extracted the files somewhere other than `/home/deck/vanilla`.
1. Enable executing the Polkit installation script:
   ```
   sudo chmod +x vanilla-polkit-install.sh
   ```
1. Run the Polkit installation script:
   ```
   sudo ./vanilla-polkit-install.sh
   ```
   Follow the prompts. Crucially, you'll need to provide the absolute path to `vanilla-pipe`, which in this guide will be located at `/home/deck/vanilla/bin/vanilla-pipe`. This may be a different location if you extracted the files somewhere else.

If there are no errors, Vanilla should now be able to run without needing to enter a password.

Note that the SteamOS system is effectively reset to defaults upon update, so every time you update, you'll need to disable read-only and run the script to reinstall the Polkit rule again. Additionally, if you ever move the extracted Vanilla files elsewhere, you'll need to run the script again because it uses an absolute path to `vanilla-pipe`.

### Uninstall

If for some reason you want to undo the Polkit rule installation, you can do so by deleting the following files:

```
/usr/share/polkit-1/actions/com.mattkc.vanilla.policy
/usr/share/polkit-1/rules.d/com.mattkc.vanilla.rules
```

# Running

While it is possible to just open `bin/vanilla` to run Vanilla, you may wish to add it to Steam for easier access. This section covers this process, as well as some downsides you may encounter if you do so.

## Adding Vanilla to Steam

1. While in Desktop Mode, open Steam.
1. In the bottom-left corner, click "Add a Game".
1. From the popup menu, select "Add a Non-Steam Game...".
1. Click the "Browse" button.
1. Browse to the location of `vanilla` (e.g. `/home/deck/vanilla/bin/vanilla`). You may need to set the "Filter:" from "Applications" to "All Files".
1. After selecting `vanilla`, click the "Add Selected Programs" button.

Vanilla will now be available in your Gaming Mode library under the "NON-STEAM" section. You can return to Gaming Mode from Desktop Mode by clicking the "Return to Gaming Mode" button on the desktop.

## Configuring the Home button

The Wii U makes extensive use of its "Home" button, however there is no direct analog on the Steam Deck. When not using Steam (i.e. launching `bin/vanilla` directly), the STEAM button will be mapped to the Home button, however when using Steam, it is reserved for the Steam main menu.

As such, to use the Home button in Vanilla while using Steam/Gaming Mode, it is recommended to map its keyboard key to one of the additional Back Grip buttons.

1. Select Vanilla in your library.
1. Towards the right, there should be a button with a game controller icon on it. Press it to enter "Controller Settings".
1. A tutorial may appear, skip it by pressing A.
1. In Controller Settings, toggle "Enable Back Grip Buttons" on.
1. Set whichever one you want to map to the "H Key", the default key mapped to the "Home" button in Vanilla.
1. For the remaining buttons, it is recommended to either clear them so they can't be mistakenly pressed, or set them to something else. Here is a list of additional keys/functions you can set them to:

| Key           | Function                               |
| ------------- | -------------------------------------- |
| Escape        | Disconnect from Wii U / Close Vanilla  |
| F5            | Start/Stop Video Recording             |
| F12           | Take Screenshot                        |

## Gyroscope

Vanilla can utilize the gyroscopes on the Steam Deck, however by default the Steam Deck assumes the game has no support for them and attempts to intercept and pass the data through to game as either joystick or mouse data. Since Vanilla supports the Steam Deck's gyroscopes natively, we need to make some modifications to ensure it has direct access to them.

- In Desktop Mode, Vanilla is able to access the gyroscopes, but only if Steam is **COMPLETELY** closed (it will automatically run in the background by default). This can be done by tapping the Steam icon in the bottom right and selecting "Exit Steam" from the popup menu. Otherwise, Steam will reserve them and block Vanilla's access.
- In Gaming Mode, Steam is always running, but you can disable Steam's interference by modifying Vanilla's launch options:
  1. Enter Desktop Mode.
  1. Open Steam.
  1. Browse to the Vanilla entry you made in your Library.
  1. Click the cogwheel button, or right click the entry in the list, and in the popup menu, click "Properties..."
  1. Set "Launch Options" to the following:
     ```
     SDL_GAMECONTROLLER_ALLOW_STEAM_VIRTUAL_GAMEPAD="0" SDL_GAMECONTROLLER_IGNORE_DEVICES="" %command%
     ```
  1. Close the window.
  You should now be able to re-enter Gaming Mode and run Vanilla with full accelerometer/gyroscope support.

# Usage

From here, usage should be fairly straightforward. For reference, if Vanilla prompts you for Connection setup, you will want a "Local" connection using interface "wlan0".