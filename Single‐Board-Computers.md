Single-board computers (e.g. Raspberry Pi) make for very attractive cores for a building a custom Wii U gamepad clone from scratch, being small and cheap with low power consumption, while also capable and extensible enough to handle all major gamepad functionality. This page is intended to assist anyone intending to use Vanilla with a single-board computer to do so.

# Hardware Considerations

While most Wii U gamepad can be trivially replicated by almost all SBCs, there are some major concerns that affect which one you should choose:

- **Display output:** A gamepad obviously needs some kind of display, and while many are equipped with some form of HDMI, some utilize an alternate interface such as MIPI DSI, and some have no video output at all. You will want to ensure whatever screen 
- **Hardware video decoding:** Generally these low-powered systems are not powerful enough to decode the gamepad's video feed purely in software, and will need at minimum to be capable of decoding 480p60 (854x480). Thankfully most single-board computers with any video capability can at least decode 1080p30, which is more than enough for our purposes. However, many low-power hardware video decoders used single-board computers may introduce a certain amount of latency, making them unsuitable for gaming, that is frequently undocumented. Check the "Hardware Recommendations" section for more information.
- **5GHz Wi-Fi (semi-optional):** 5GHz Wi-Fi is a hard requirement for communicating to the Wii U as a gamepad, and is unfortunately rare on single-board computers (most of which stick to 2.4GHz). However, as long as your SBC has USB 2.0 (or faster) support, you should be able to connect any compatible off-the-shelf Wi-Fi adapter and use that instead.

In general, you should research and plan out what parts you intend to use in advance to ensure they're all compatible before you invest in any particular part.

# Hardware Recommendations

There is a wide range of single-board computers out there and many constantly being developed and released. This page may not be up-to-date with the latest hardware offerings, so it is recommended to research others 

### Raspberry Pi Zero / Zero 2 (Not Recommended)

The Raspberry Pi is by far the most popular and widely supported family of single-board computers, and in theory, even the cheapest models, Raspberry Pi Zero (2015) and the Raspberry Pi Zero 2 (2022), has enough power to handle the workload of a Wii U gamepad. Unfortunately, the Raspberry Pi Zero/Zero 2's hardware decoder introduces roughly 4 frames of latency into the video feed, making it workable but ultimately suboptimal for gaming. Their Wi-Fi chip is also limited to 2.4GHz, requiring an external USB 5GHz Wi-Fi adapter to connect to the Wii U.

### Orange Pi Zero 2W / 3 (Mostly Recommended)

The Orange Pi is a lesser-known but quite capable single-board computer family. The Orange Pi Zero 2W in particular is very clearly modeled on the Raspberry Pi Zero/Zero 2 design, however it is considerably more powerful, and both the Orange Pi Zero 2W / 3 even feature 5GHz Wi-Fi on the board. However, the 5GHz Wi-Fi is unfortunately unusable for Vanilla. While it is possible to patch the firmware to accept a connection to the Wii U, the Wi-Fi chip has a hard maximum frame size of 1500 bytes, while the Wii U frequently sends larger packets ~1700-1800 bytes. So much like the Raspberry Pi, it still requires an external USB Wi-Fi adapter to connect to the Wii U, however the Orange Pi's hardware video decoder introduces zero latency, making it a preferable option.

# Hardware

Vanilla currently officially supports the **Raspberry Pi Zero W**, however **it requires an external Wi-Fi adapter** connected via USB because the Pi's is only 2.4GHz and the Wii U requires 5GHz.

The image currently comes with drivers/firmware for Ralink RT28XX wireless cards. For other cards that need additional wireless firmware/drivers, you may need to either build the image yourself or [make an issue](https://github.com/vanilla-wiiu/vanilla/issues/new) requesting it.

# Flashing

Images are available in the [Releases](https://github.com/vanilla-wiiu/vanilla/releases/latest) section.

To flash to your Pi's SD card, use `dd`:

```
sudo dd if=sdcard.img bs=1M of=/dev/sdX
```

**CAUTION:** `dd` used improperly can lead to **SEVERE** data loss. Use with caution.

Replace `/dev/sdX` with the correct identifier for your SD card. You can determine this using `lsblk`.

**NOTE:** The image provides a system partition of roughly 100MB, which is enough for Vanilla, however if you intend to record a lot of videos or screenshots, you may want to expand this partition to fill the rest of your SD card with a tool like GParted.

# Compiling

Vanilla uses the Buildroot system.

## Docker (recommended)

If you have Docker set up, you can build with the following commands:

```
cd docker/raspberrypi0w
docker build . -t vanilla-raspberrypi0w:latest
docker run -v <VANILLA-SOURCE>:/vanilla -v <OUTPUT-DIR>:/install vanilla-raspberrypi0w:latest
```

Replace `<VANILLA-SOURCE>` to the absolute path that Vanilla's source code is located in. Replace `<OUTPUT-DIR>` with a directory you want `sdcard.img` to be output to.

Once `sdcard.img` has been generated, you can proceed with the "Flashing" instructions above.

## Manual

1. Clone the Buildroot repository and switch to version `2025.11-rc2`:
   ```
   git clone https://github.com/buildroot/buildroot.git
   cd buildroot
   git checkout 2025.11-rc2
   ```
1. Initialize Buildroot with Vanilla's defconfig:
   ```
   make BR2_EXTERNAL="<VANILLA-SOURCE>/buildroot" vanilla_raspberrypi0w_defconfig
   ```
   Replace `<VANILLA-SOURCE>` to the absolute path that Vanilla's source code is located in.
1. **OPTIONALLY:** You can make modifications to the system if you'd like using Buildroots config options:

   ```
   make menuconfig
   ```
   OR
   ```
   make xconfig
   ```
1. Finally, build the system:
   ```
   make
   ```

On success, this should produce an image at `build/images/sdcard.img`. Using that image, follow the "Flashing" instructions above to apply it to your SD card.