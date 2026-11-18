The hardest part of emulating the Wii U gamepad is making the connection. While the Wii U gamepad uses standard 802.11n for its wireless communication with the console, Nintendo used a slightly tweaked authentication protocol to prevent non-Nintendo hardware from connecting. While this authentication protocol is trivial to reimplement, many Wi-Fi systems are closed-source and provide no official way for users to define alternate Wi-Fi authentication protocols (which, admittedly, is a very niche thing for a user to do, but necessary in this situation).

This page serves to document which platforms do and don't, and what the best alternatives are for each.

# Direct connection

## Linux (including desktop, Raspberry Pi, and Steam Deck)

Linux, while not providing a "user" way of defining authentication protocols, is predominantly open-source, giving us the freedom to do whatever we want. By tweaking certain system components, we can indeed connect to a Wii U without any trouble.

Our official method of connecting is with a modified version of `wpa_supplicant`, the most common component used to connect to Wi-Fi networks on Linux. This is built into Vanilla, and will work out-of-the-box on almost all Linux distributions (assuming your Wi-Fi card supports **5GHz**).

The main blocker will be if your _Wi-Fi card itself_ contains closed-source firmware that doesn't cooperate with Nintendo's authentication protocol. This is primarily seen in chipsets from Broadcom and Qualcomm. See [Wireless Compatibility](https://github.com/vanilla-wiiu/vanilla/wiki/Wireless-Compatibility) to determine if your card is known to work or not (or have firmware patches available).

## Android (requires root)

Android, using the Linux kernel, provides much of the same facilities as desktop Linux when it comes to Wi-Fi hardware access. However, Android as an operating system is usually a lot more locked down. Vanilla requires root access to access the Wi-Fi hardware directly, which is not available on the vast majority of Android distributions.

If your phone is or can be rooted, and your phone has a compatible Wi-Fi chip, Vanilla should work out-of-the-box. See the [Android](https://github.com/vanilla-wiiu/vanilla/wiki/Android) page for phones known to work or not work (or have firmware patches available).

## What about \_\_\_?

No other platform is known to be capable of connecting directly with its own built-in hardware. Not that it couldn't be with reverse engineering work, there just isn't any known or consistent way of doing it at this time.