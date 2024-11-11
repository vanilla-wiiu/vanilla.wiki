> **Remember**: You should try connecting, disconnecting, and rebooting a few times before tinkering with stuff.

> **WARNING**: Be careful when adjusting system configuration. Wrong moves may prove fatal!

| Distro/System | Information |
| ------------- | ----------- |
| Steam Deck (OLED) (SteamOS 3)   | Black screen by default, but can be fixed [using this guide](#steam-deck). |
| Steam Deck (LCD) (SteamOS 3)   | Black screen by default, but can be fixed [using this guide](#steam-deck). |

# Steam Deck
> I have not been able to get Vanilla to work on my Steam Deck so far, but this is what works for some people according to [issues](https://github.com/vanilla-wiiu/vanilla/issues?q=steam+deck).
* Install normally in desktop mode
* Run these commands:
```
sudo mv /etc/NetworkManager/conf.d/wifi_backend.conf /etc/NetworkManager/conf.d/wifi_backend.conf.bak 
sudo systemctl restart NetworkManager
```
* Profit??

Alternatively, you can enable "Force WPA Supplicant WiFi backend" in Steam's developer options and reboot.