> ℹ️ **Notice**: package names that are listed below are from the **Arch Linux** repos. Some can also have the **same name in your distro's package repo**, but others may not. You can check which packages are available for your distro **before applying the dotfiles** (you can build any if needed);

> 💡 **Tip for Arch Users**: packages with the [AUR] tag after it's name are only available inside the Arch Linux User Repository.

# 📦 Recommended

- [`hyprland`](/hyprwm/Hyprland): Of course 💀 
- [`hypridle`](/hyprwm/hypridle): Idle daemon for Hyprland
- [`hyprlock`](/hyprwm/hyprlock): Lock screen for Hyprland
- [`hyprpaper`](/hyprwm/hyprpaper): Wallpapers for Hyprland
- [`hyprpicker`](/hyprwm/hyprpicker): Color Picker for Hyprland
- [`kitty`](/kovidgoyal/kitty): Terminal emulator with GPU acceleration that supports image rendering! 🐱 (You need this to open terminal windows in Hyprland)
- [`mako`](/emersion/mako): Lightweight Notification Daemon for Wayland
- [`cliphist`](/sentriz/cliphist): Clipboard manager
- [`pavucontrol`](https://freedesktop.org/software/pulseaudio/pavucontrol/): GUI volume manager
- [`overskride`](/kaii-lb/overskride): GTK4 Bluetooth manager
- [`wireplumber`](/PipeWire/wireplumber): Policy manager for pipewire
- [`jq`](jqlang/jq): jq language cli for JSON
- [`playerctl`](/altdesktop/playerctl): mpris controller cli
- [`networkmanager`](https://gitlab.freedesktop.org/NetworkManager/NetworkManager): Network Managing tool. Enable `NetworkManager` service on systemd after installing it with `sudo systemctl enable NetworkManager`.
- [`wf-recorder`](/ammen99/wf-recorder): amazing screen recorder! (used in control center recording tile)
- [`bluez`](https://www.bluez.org/download): bluez bluetooth manager
- [`bluez-utils`](https://www.bluez.org/download): bluez manager utilities
- [`pactl`](https://gitlab.freedesktop.org/pulseaudio/pulseaudio): Pulse Audio manager
- [`pipewire`](https://gitlab.freedesktop.org/pipewire/pipewire/): Audio server
- [`pipewire-pulse`](https://gitlab.freedesktop.org/pipewire/pipewire): Pulse Audio layer for pipewire
- [`hyprpolkitagent`](/hyprwm/hyprpolkitagent): Hyprland's polkit agent
- [`hyprland-qtutils`](/hyprwm/hyprland-qtutils): Hyprland util QT libraries

## AUR Packages
- [`python-pywal16`](/dylanaraps/pywal): Amazing color scheme generator
- [`anyrun-git`](/anyrun-org/anyrun): Multi-functional and cool Application Launcher made on Rust 🦀 
- [`eww`](/elkowar/eww): Elkowar's Wacky Widgets, the gtk widget system used to make the interface you see in this dots!
- [`hyprshot`](/Gustash/Hyprshot): Screenshot tool for Hyprland
- [`hyprsunset`](/hyprwm/hyprsunset): Night Light for Hyprland

## Quick Install
Before running the command below, ensure you have [paru] installed!
This is the command to install all of the packages above (works only on Arch Linux!):
```nushell
$ paru -Syu --needed hyprland hyprpicker hyprpaper hyprsunset hypridle hyprlock kitty mako cliphist pavucontrol overskride wireplumber jq playerctl networkmanager wf-recorder bluez bluez-utils pactl pipewire pipewire-pulse hyprpolkitagent hyprland-qtutils python-pywal16 anyrun-git eww hyprshot ; sudo systemctl enable NetworkManager
```

# 🌟 Optional
- [`nvim`](/neovim/neovim): The best text editor(You can see my dotfiles for nvim [here](/retrozinndev/nvim-conf.lua))
- [`nushell`](/nushell/nushell): The amazing cross-platform shell powered by Rust and pipes!
- [`spotube-bin`](/KRTirtho/spotube)[AUR]: Amazing alternative client to Spotify that uses YouTube API to play music.
- [`spotify-launcher`](/kpcyrd/spotify-launcher): Spotify Client that updates by itself, so you can have the latest Spotify version!
- [`vesktop-bin`](/vencord/vesktop)[AUR]: Cutest alternative for the Discord client :3(supports Wayland Screen sharing).
- [`zen-browser-bin`](zen-browser/desktop)[AUR]: Super cool web browser based on Firefox that I daily drive!
- [`clapper`](/rafostar/clapper): Super pretty gtk4 media player
- [`fastfetch`](/fastfetch-cli/fastfetch): Very fast system fetch made in C, available for a lot of distros.

<p>You can install all of them with your distro's package manager, or build them yourself if needed. Click the package name to go to their official source code.</p>

## 💡 Tips
If you can't find a package, that is listed here, in your package manager, here are some tips to get it your distro!

### <img alt="logo" src="https://upload.wikimedia.org/wikipedia/commons/4/41/Fedora_icon_%282021%29.svg" width=18> Fedora
On Fedora, if the package is not available through [dnf], you can try searching in [copr](Fedora's community repos). But remember to get a trustful one! Or you can try building your own package if you have time to do so, it would be amazing to the distro community!

### Arch Linux and other Arch based distros
You can try searching for the packages in the Official Arch Repos([pacman]), or use any of the AUR Helpers(e.g.: [yay] or [paru])

<!-- External Links -->
[dnf]: https://docs.fedoraproject.org/en-US/quick-docs/dnf
[copr]: https://copr.fedorainfracloud.org

<!-- Repository references -->
[yay]: https://github.com/Jguer/yay
[paru]: https://github.com/Morganamilo/paru

<!-- Arch Linux Wiki -->
[pacman]: https://wiki.archlinux.org/title/Pacman
[aur helpers]: https://wiki.archlinux.org/title/AUR_helpers