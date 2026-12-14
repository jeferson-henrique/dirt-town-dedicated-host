# Dirt Town Dedicated Host

Run a persistent Valley room for Dirt Town players. The coordinator keeps the latest map save and shares an invite link. When someone joins an empty room, Connect loads the save and starts the Steam lobby in their game. When the host leaves, another available player can take over.

## Windows

1. Close Dirt Town and download the [Windows Direct Setup 0.6.10](https://github.com/jeferson-henrique/dirt-town-dedicated-host/releases/download/v0.6.10/DirtTown-Direct-Setup-0.6.10.exe).
2. Choose **Connect** to join a room or **Dedicated Host** to run the coordinator. The setup locates Dirt Town through Steam and installs the game mod for Connect.
3. For **Connect**, paste the invite link and click **Join**. For **Dedicated Host**, select the Valley save and choose your public IPv4 or Radmin VPN. Send the invite privately to the players.

Connect Setup installs the official Dirt Town Mod Loader 4.0.1 and upgrades recognized older versions. Automatic Valley hosting supports Steam builds 27366926, 27290801, and 27184849. To receive signed updates on startup, select **Allow automatic updates** in Connect or Dedicated Host. The choice is saved for each app and can be turned off at any time. Updates are installed when Dirt Town is closed.

## Linux x64

Download the [Linux host 0.6.9](https://github.com/jeferson-henrique/dirt-town-dedicated-host/releases/download/v0.6.9/dirttown-dedicated-host-0.6.9-linux-x64) on an x86_64 Linux machine with glibc and OpenSSL. This coordinator uses public IPv4. Allow inbound TCP port 47852. On a home network, forward it to the Linux machine.

Save the download in `~/dirttown-host` as `dirttown-dedicated-host`, save a copy of your map as `~/dirttown-host/valley.save`, and run the commands below.

```sh
chmod +x ~/dirttown-host/dirttown-dedicated-host
mkdir -p ~/.config/systemd/user
```

Create `~/.config/systemd/user/dirttown-host.service` with the following contents. Replace `YOUR_PUBLIC_IPV4` with your public IPv4 address.

```ini
[Unit]
Description=Dirt Town Dedicated Host

[Service]
ExecStart=%h/dirttown-host/dirttown-dedicated-host --public-ip YOUR_PUBLIC_IPV4 --save %h/dirttown-host/valley.save
Restart=on-failure
RestartForceExitStatus=75
RestartSec=5
UMask=0077

[Install]
WantedBy=default.target
```

```sh
systemctl --user daemon-reload
systemctl --user enable --now dirttown-host.service
sudo loginctl enable-linger "$USER"
systemctl --user status dirttown-host.service
```

Copy the invite from `~/.local/share/dirt-town-dedicated-host/convite-amigos.txt` and send it privately to players. The Linux Direct edition checks this repository for signed updates at startup and every 15 minutes. It waits for the room to empty before installing and restarting.

[.NET runtime license](licenses/dotnet-linux/LICENSE.TXT) · [Third-party notices](licenses/dotnet-linux/THIRD-PARTY-NOTICES.TXT)