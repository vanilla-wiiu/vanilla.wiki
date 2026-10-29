Vanilla fully supports controller motion sensors via SDL2, however since motion controls are still somewhat seldom used on Linux games, they are often implemented inconsistently. You may need to install or configure your system to ensure SDL2 can pick up your motion sensors.

## Debian-based distributions

Some Debian-based distributions may need the following package to allow user-level applications to access the necessary HID data:

```sh
sudo apt install steam-devices
```

## Fedora-based distributions

Some Fedora-based distributions may need the following package to allow user-level applications to access the necessary HID data:

```sh
sudo dnf install steam-devices
```

## Arch-based distributions

Some Arch-based distributions may need the following package to allow user-level applications to access the necessary HID data:

```sh
sudo pacman -S steam-devices
```