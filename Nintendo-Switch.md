The Nintendo Switch is both the successor and spiritual evolution of the Wii U gamepad. Its form factor, controller layout, and overall design philosophy are all very similar, making it a natural fit for a Wii U gamepad replacement. As such, it is an officially supported target for Vanilla.

Since, like most game consoles, the Switch only officially allows software authorized by Nintendo, your Switch must be modded to allow unsigned code for Vanilla to operate. Modding a Nintendo Switch is out of scope for this article and the rest of it will assume your Switch is already modded.

# Set up Vanilla for Nintendo Switch (Easy)

The easiest way to run Vanilla on the Nintendo Switch is to download the official premade homebrew app for the Hekate bootloader.

1. Go to the [Releases](https://github.com/vanilla-wiiu/vanilla/releases) section.
1. Download `vanilla-nintendoswitch-image.zip`.
1. Extract the contents of the zip to the root of your SD card.
1. In Hekate, open "More Configs".
1. A new option for "Vanilla" should be available. Tap it to launch.

Vanilla should load and from then onwards you should be able to use it as normal.

> [!NOTE]
> The Vanilla app for Hekate requires no installation or partitioning, just click it in the "More Configs" menu and it will run. Any permanent data (e.g. configuration files, screenshots, video recordings) will be stored on your SD card at `/switchroot/vanilla/data`.

# Manually set up a Linux distribution for the Nintendo Switch (Advanced)

Vanilla's "homebrew app" for the Nintendo Switch is technically not an "app" per se, it's a self-contained extremely lightweight Linux distribution with all necessary drivers/patches/etc. pre-installed to allow Vanilla to connect to the Wii U as a gamepad. If for whatever reason you would prefer not to use it, it is possible to set up most standard Linux distributions to run Vanilla too, however the process is complicated.

Since the Nintendo Switch uses a Broadcom FullMAC wireless chipset (BCM4356), Vanilla is blocked from connecting to the Wii U under normal circumstances. To circumvent this, we must patch the Broadcom firmware, and install a modified driver that allows modified firmwares to load. A guide for doing this can be found [here](https://github.com/vanilla-wiiu/nexmon), but be warned it is fairly involved.

Once your Broadcom firmware is correctly patched, Vanilla should be able to connect to the Wii U. If you use the pre-built Vanilla binary from the [Releases](https://github.com/vanilla-wiiu/vanilla/releases) section (`vanilla-linux-aarch64.tar.gz`), everything should be functional.

However, if you have compiled Vanilla from scratch, you may encounter another issue. Vanilla is not currently compatible with the Nintendo Switch's hardware decoder (`h264_nvv4l2`). Many distros default to this decoder, and if it is selected, Vanilla will not be able to display video. This issue may be resolved in a future version of Vanilla, however for now, you may have to compile a new version of FFmpeg _without_ `h264_nvv4l2` too, and link Vanilla with that build instead to achieve video display.