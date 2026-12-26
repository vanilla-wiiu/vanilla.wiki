While most modern wireless hardware is theoretically capable of connecting to the Wii U, there are factors that can complicate or make this impossible.

Firstly, the hardware must support **5GHz** 802.11n. It is possible for some hardware to support the 802.11n (and newer) standard, but still only support 2.4GHz. These are fundamentally incompatible with the Wii U's gamepad access point.

Secondly, Wii U gamepad communication is based on a [slightly obfuscated variant](Pipe) of 802.11n. While the modifications are very minor, they require direct low-level access to implement them. If the hardware is "[SoftMAC](https://wireless.docs.kernel.org/en/latest/en/developers/documentation/glossary.html#term-SoftMAC)", then the 802.11 communication is handled by software on the CPU, giving us the full control that we need to implement the minor obfuscations. However, if the hardware is "[FullMAC](https://wireless.docs.kernel.org/en/latest/en/developers/documentation/glossary.html#term-FullMAC)", then the 802.11 communication is handled on the hardware itself, and any modifications we attempt to make will be overridden without modification to the firmware.

Due to these factors, the community maintains a list of hardware that is known to work or not work, as well as steps that can make incompatible hardware work.

---
# Compatibility List

✅ **Working** -- All major communication between console and device is functional (video, audio, and input).

⚠️ **Partially Working** -- Able to sync and connect, but some or all major functionality is broken (e.g. audio works but not video).

❌ **Not Working** -- Unable to sync or connect.

| Manufacturer     | Chipset          | Status               | Notes |
| ---------------- |------------------|----------------------|-------|
| Broadcom         | BCM43224         | ✅ Working           | Used in the MacBook Air (2011) |
| Broadcom         | BCM4324          | ❌ [Not Working](/vanilla-wiiu/vanilla/discussions/23#discussioncomment-9777740) | |
| Broadcom         | BCM43241         | ❌ Not Working       | Used in the Acer Aspire Switch 10 |
| Broadcom         | BCM4331          | ❌ Not Working       | Used in the MacBook Pro (2011) and Mac mini (2012) |
| Broadcom         | BCM4339          | ❌ Not Working       | Used in the LG G3 |
| Broadcom         | BCM43455         | ❌ Not Working       | Used in the Exynos model of the Samsung Galaxy Tab E 8.0 |
| Broadcom         | BCM4350          | ❌ [Not Working](/vanilla-wiiu/vanilla/discussions/17) | Used in Dell DW1820A M.2 Wireless Card(s) |
| Broadcom         | BCM4356          | ✅ Working | Used in the Nintendo Switch, but it requires [these patches](https://github.com/vanilla-wiiu/nexmon) |
| Broadcom         | BCM4360          | ❌ Not Working       | Used in the MacBook Air (Early 2015) |
| Broadcom         | BCM43602         | ❌ Not Working       | Used in the MacBook Pro (Early 2015) |
| Broadcom         | BCM4378          | ❌ Not Working       | Used in all Macs with the M1 chipset |
| Broadcom         | BCM4389          | ✅ [Working](https://github.com/vanilla-wiiu/vanilla/discussions/457)| Used in the Google Pixel 7 |
| Infineon         | CYW43455         | ❌ Not Working       | Used in the Raspberry Pi 5 |
| Intel            | AC 3165          | ✅ Working           | |
| Intel            | AC 3168          | ✅ Working           | |
| Intel            | AC 7265          | ✅ Working           | |
| Intel            | AC 8260          | ✅ [Working](/vanilla-wiiu/vanilla/discussions/17) | Used in the Thinkpad T470 (depending on configuration) |
| Intel            | AC 8265          | ✅ [Working](/vanilla-wiiu/vanilla/discussions/42) | Used in the Thinkpad T470 (depending on configuration), the Thinkpad T480, the Thinkpad X280, the Latitude 7490 (depending on configuration) and the HP Spectre x360 13-ae0xx |
| Intel            | AC 9260          | ✅ Working           | |
| Intel            | AC 9462          | ✅ Working           | Used in the Samsung Book (2021) |
| Intel            | AC 9560          | ✅ [Working](/vanilla-wiiu/vanilla/discussions/23) | Used in the Lenovo 500e Chromebook 2nd Gen |
| Intel            | AX101           | ✅ Working | Used in the Chuwi Gemibook Plus |
| Intel            | AX200           | ✅ [Working](/vanilla-wiiu/vanilla/discussions/18) | Used in the Thinkpad X13 Gen 1 |
| Intel            | AX201           | ✅ [Working](/vanilla-wiiu/vanilla/discussions/44) | Used in the Thinkpad E14 Gen 2 (Intel) |
| Intel            | AX210           | ✅ [Working](/vanilla-wiiu/vanilla/discussions/22) | Used in the Samsung Book Pro (2021) |
| Intel            | AX211           | ✅ Working           | Used in the Surface Pro 9 (2023) and Latitude 5440 |
| Intel            | BE201           | ✅ Working           | Used in ThinkPad X1 2-in-1 Gen 10 |
| Intel            | Advanced-N 6205  | ✅ [Working](/vanilla-wiiu/vanilla/discussions/23) | Used in the Thinkpad T430 |
| Intel            | Advanced-N 6235  | ✅ Working           | Used in the Toshiba Satellite R945-P440 |
| Intel            | Cannon Point-LP CNVi | ✅ [Working](https://github.com/vanilla-wiiu/vanilla/issues/494)           | Used in the Dell Latitude 7200 2-in-1 Tablet |
| Intel            | PRO/Wireless 5100 AGN | ❌ [Not Working](/vanilla-wiiu/vanilla/discussions/38) | Used in the HP Pavilion DV7 1060ec |
| Intel            | WiFi Link 5100 AGN | ✅ Working           | |
| Intel            | Centrino Ultimate-N 6300 | ✅ [Working](/vanilla-wiiu/vanilla/discussions/511) | Used in the ThinkPad X220 ([whitelist-removed BIOS](https://www.bios-mods.com/forum/Thread-REQUEST-Lenovo-X220-8DETxxWW-Whitelist-Removal?pid=141098#pid141098)) |
| MediaTek         | MT6761           | ❌ Not Working         | The MT6761 is an ARM SoC with built-in WiFi, the built in Wi-Fi does not have a model number. Used in a lot of cheap Android devices. |
| MediaTek         | MT7668           |  ❌ Not Working        | Used in Amazon Fire Stick 4K first gen
| MediaTek         | MT76x0           | ✅ [Working](/vanilla-wiiu/vanilla/discussions/19) | Used in TP-Link Archer T2UH AC600 USB Wireless Adapter(s) and TP-Link Archer T3U Plus AC1300 USB Wireless Adapter(s) |
| MediaTek         | MT7610U          | ✅ [Working](vanilla-wiiu/vanilla/discussions/75) | Used in ASUSTek Computer, Inc. USB-AC50 Wireless Adapter(s) |
| MediaTek         | MT7612U          | ⚠️ [Partially Working](/vanilla-wiiu/vanilla/discussions/531) | Used in the Netgear A6210. Connects but quickly disconnects and drops frames |
| MediaTek         | MT7921           | ✅ [Working](/vanilla-wiiu/vanilla/discussions/17) | Used in the ASUS ROG Zephyrus G14 (2021), the ASUS ROG Strix G15 (2021), and the ASUS TUF Gaming F15 (2021) |
| MediaTek         | MT7922           | ❌ [Not Working](/vanilla-wiiu/vanilla/discussions/38) | Used in the ASUS ROG Ally (2023); Also known as AMD RZ616 on some laptops |
| Qualcomm         | Atheros AR9462   | ✅ [Working](/vanilla-wiiu/vanilla/discussions/30) | |
| Qualcomm         | QCA206X          | ✅ Working           | Used in the Steam Deck OLED |
| Qualcomm         | QCA6174          | ⚠️ [Partially Working](/vanilla-wiiu/vanilla/discussions/17) | Used in the Surface Go (1st Gen); Working audio and input but no video, as below |
| Qualcomm         | QCA9377          | ⚠️ [Partially Working](/vanilla-wiiu/vanilla/discussions/20) | Same as above, but disconnects after ~45 seconds |
| Qualcomm         | QCNFA765         | ✅ Working           | |
| Qualcomm         | WCN3660A         | ❌ Not Working       | Used in Samsung Galaxy Tab 4 10.1 |
| Qualcomm         | WCN3680          | ❌ Not Working       | Used in LG Stylo 3 Plus |
| Qualcomm         | WCN3990          | ✅ [Working](https://github.com/vanilla-wiiu/vanilla/issues/481) | Works with a driver patch to the `qcacld` driver. Other chipsets that use this driver not tested yet. |
| Qualcomm         | WCN6856-102      | ❌ Not Working       |Used on the Quest 3 and Quest 3s|
| Qualcomm         | WCN785x          | ✅ Working           | Used in the Steam Frame |
| Ralink           | RT5572           | ✅ Working           | Used in TP-Link TL-WDN3200 USB Wireless Adapter(s) |
| Realtek          | RTL8811AU        | ✅ Working           | Requires [this driver](https://github.com/lwfinger/rtw88) |
| Realtek          | RTL8812AU        | ✅ Working           | Requires [this driver](https://github.com/lwfinger/rtw88) |
| Realtek          | RTL8814AU        | ✅ Working           | Requires [this driver](https://github.com/lwfinger/rtw88) |
| Realtek          | RTL8821AU        | ✅ Working           | Requires [this driver](https://github.com/lwfinger/rtw88) |
| Realtek          | RTL8821CE        | ✅ Working           | Used in many HP devices; Might require [this driver](https://github.com/lwfinger/rtw88), but is most likely working, though [results are currently unconfirmed](https://github.com/vanilla-wiiu/vanilla/issues/11#issuecomment-2174790085) |
| Realtek          | RTL8821CU        | ✅ Working           |  |
| Realtek          | RTL8822BE        | ✅ [Working](/vanilla-wiiu/vanilla/discussions/18) |  |
| Realtek          | RTL8822C         | ✅ [Working](/vanilla-wiiu/vanilla/discussions/14) | Used in the Steam Deck |
| Realtek          | RTL8822CE        | ✅ [Working](/vanilla-wiiu/vanilla/discussions/84) | Used in the HP Chromebook 14A and the Lenovo V14/V15 G4 ABP |
| Realtek          | RTL8832CU        | ✅ Working           | Used in the Steam Frame Wireless Adapter |
| Realtek          | RTL8852AE        | ✅ Working           | |
| Realtek          | RTL8852BE        | ✅ Working           | Used in the ASUS TUF Gaming B650 Plus Wifi Motherboard, TP-Link Archer TX20E PCIe Wireless Card(s) and Latitude 5440|
| Realtek          | RTL8852BE-VT     | ✅ Working           | |
| Realtek          | RTL8852BU        | ✅ Working           | Used in the TP-Link Archer TX1800U Nano USB Wireless Adapter |
| Realtek          | RTL8852CU        | ✅ Working           | Used in the TP-Link Archer TXE70UH AXE5400 USB Wireless Adapter (V1) |
| Realtek          | RTW8821CU        | ✅ Working           | Used in TP-Link Archer T600UB Nano USB Wireless Adapter(s)
| AICSemi          | AIC8800          | ✅ Working           | Found in many cheap USB Wi-Fi adapters on AliExpress.
| Realtek          | RTL8812BU        | ✅ [Working](/vanilla-wiiu/vanilla/discussions/151) | Used in the TP-Link Archer T3U Plus AC1300 USB Adapter and some versions of the TP-Link Archer T4U Plus. Requires [this driver](https://github.com/lwfinger/rtw88) |
| Realtek          | RTL8922AE        | ✅ [Working](/vanilla-wiiu/vanilla/discussions/458) | Used in the GIGABYTE B850 EAGLE WIFI7 ICE motherboard
