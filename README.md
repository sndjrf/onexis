<img src="images/logo.svg" alt="Onexis" width="240">

Open one Windows device from another over your own WiFi. See its screen, hear its sound, and play its games with a mouse, keyboard, or controller.

**[Download the latest version](https://github.com/sndjrf/onexis/releases/latest)**

![The Connect page, ready to open another device](images/connect.png)

## Install

1. Download `Onexis-Setup` from the link above, on both devices.
2. Open it and follow the steps. Windows asks for permission once.

Windows may say the publisher is unknown, because Onexis isn't signed with a certificate yet. If you downloaded it from this page, choose **More info**, then **Run anyway**.

## Connect two devices

1. On the device you want to open, choose **Share**, click **Start sharing**, then **Add device**. A PIN appears.
2. On the other device, choose **Connect**, pick the first device, and enter the PIN.

![The Share page showing a PIN](images/share.png)

You only need the PIN once. After that, click **Connect**.

## What you need

- Two devices with 64-bit Windows 11, on the same network. Windows 10 hasn't been tested.
- 5 GHz WiFi or a network cable. 2.4 GHz works, but the picture can stutter.
- For controllers: a small driver on the device that runs the game. Onexis offers to set it up.

## Check your setup

The **Network** page tells you if your WiFi is fast enough, and the **Controller** page shows every button as you press it.

| Network | Controller |
|---|---|
| ![The Network page](images/network.png) | ![The Controller page](images/controller.png) |

## Good to know

- Onexis works on your local network only. The connection is encrypted and doesn't go through a server.
- It is made for single-player games, and pauses sharing while a game with anti-cheat is running.
- The installed app checks here for new versions and asks before updating. You can also check yourself in **Settings > Updates**.
- Uninstalling removes your settings and paired devices too.
- The app is in English and Indonesian. You can switch in **Settings > General**.

## Credits

Onexis uses [Tauri](https://tauri.app), [ViGEmBus](https://github.com/nefarius/ViGEmBus) by Nefarius, and the [Hanken Grotesk](https://github.com/marcologous/hanken-grotesk) font. The iPhone page uses [UxPlay](https://github.com/FDH2/UxPlay), [GStreamer](https://gstreamer.freedesktop.org), and [FFmpeg](https://ffmpeg.org) as a separate download.

Onexis is not affiliated with Apple, Microsoft, or Sony. AirPlay and iPhone are trademarks of Apple Inc.
