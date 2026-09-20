Vanilla officially supports Windows, ***but only as a frontend***. This is because there is currently no established way to achieve the 802.11n PTK rotation necessary to connect to the Wii U on Windows.

Therefore, a Windows frontend must be accompanied by a compatible [pipe](Pipe). Currently, this can either be another Linux PC on the network, or a Linux virtual machine with direct access to the Wi-Fi hardware.

## Virtual Machine

Running Linux in a virtual machine will generally be the most convenient way to run `vanilla-pipe`, however there are some caveats.

Firstly, the virtual machine must have direct access to your wireless **_hardware_**. Setting up standard NAT or bridged networking with the host will not work because the virtual machine will see it as an Ethernet connection. Direct hardware access is usually achieved through some kind of USB or PCI-e "passthrough".

Secondly, due to limitations in Windows, you will most likely only able to passthrough USB Wi-Fi devices. If your wireless hardware is PCI-e, you will not be able to pass it through to a virtual machine for usage with Vanilla (unless you happen to be using Windows Server and Hyper-V, which is not common). You will need to acquire a secondary compatible USB Wi-Fi adapter if you want to use Vanilla.

Further instructions for setting up a Linux virtual machine can be found on the [Pipe](Pipe) page.

### Can I use WSL?

No. WSL does not get direct access to Wi-Fi hardware, so it cannot be used for Vanilla.

### Can I use WSL2?

Yes, WSL2 can be used, but it requires some setup. By default, the kernel that comes with WSL2 does not include many of the kernel modules and kernel APIs needed to enable wireless support and support the WPA2 PTK generation. This means we will need to compile our own kernel to enable these missing features. More information to set up WSL2 for use with Vanilla can be found [here](Windows-%E2%80%90-WSL2).