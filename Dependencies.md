> ℹ️ **Notice**: package names that are listed below are from the **Arch Linux** repos. Some can also have the **same name in your distro's package repo**, but others may not. You can check which packages are available for your distro **before applying the dotfiles** (you can build any if needed);


# 📦 Needed Packages

- [`hyprland`](/hyprwm/Hyprland): Of course 💀 
- [`hypridle`](/hyprwm/hypridle): Idle daemon for Hyprland
- [`hyprlock`](/hyprwm/hyprlock): Lock screen for Hyprland
- [`git`](/git/git): version control system, used on the shell
- [`hyprpaper`](/hyprwm/hyprpaper): Wallpapers for Hyprland
- [`gobject-introspection`](https://gitlab.gnome.org/GNOME/gobject-introspection): GObject Introspection libraries support
- [`hyprpicker`](/hyprwm/hyprpicker): Color Picker for Hyprland
- [`kitty`](/kovidgoyal/kitty): Terminal emulator with GPU acceleration that supports image rendering! 🐱 (You need this to open terminal windows in Hyprland)
- [`cliphist`](/sentriz/cliphist): Clipboard manager
- [`ttf-nerd-fonts-symbols-mono`](ryanoasis/nerd-fonts): nerd font symbols-only font(for some icon glyphs)
- [`wireplumber`](/PipeWire/wireplumber): Policy manager for pipewire
- [`networkmanager`](https://gitlab.freedesktop.org/NetworkManager/NetworkManager): Network Managing tool. Enable `NetworkManager` service on systemd after installing it with `sudo systemctl enable NetworkManager`.
- [`pipewire`](https://gitlab.freedesktop.org/pipewire/pipewire/): Audio server
- [`hyprpolkitagent`](/hyprwm/hyprpolkitagent): Hyprland's polkit agent
- [`hyprland-qtutils`](/hyprwm/hyprland-qtutils): Hyprland util QT libraries
- [`gjs`](/GNOME/gjs): GnomeJS, GObject Bindings for JavaScript
- [`typescript`](/microsoft/typescript): the TypeScript compiler
- [`aylurs-gtk-shell`](/Aylur/ags): cli to run the shell code
- [`libastal-meta`](/Aylur/astal): astal libraries
- [`dart-sass`](/sass/dart-sass): compile the sass stylesheets
- [`python-pywal16`](/dylanaraps/pywal): Amazing color scheme generator
- [`hyprshot`](/Gustash/Hyprshot): Screenshot tool for Hyprland
- [`hyprsunset`](/hyprwm/hyprsunset): Night Light for Hyprland

## Quick Install
Before running the command below, ensure you have [paru] installed!
This is the command to install all of the packages above (works only on Arch Linux!):
```nushell
paru -Syu --needed git gobject-introspection ttf-nerd-fonts-symbols-mono uwsm hyprland hypridle hyprlock hyprpaper hyprpicker kitty cliphist wireplumber networkmanager pipewire hyprpolkitagent hyprland-qtutils gjs typescript aylurs-gtk-shell libastal-meta python-pywal16 hyprshot hyprsunset bluez bluez-utils wf-recorder overskride
sudo systemctl enable --now NetworkManager
```

# 🌟 Optional
- [`uwsm`](/Vladimir-csp/uwsm): the universal wayland session manager, recommended way to start Hyprland
- [`pavucontrol`](https://freedesktop.org/software/pulseaudio/pavucontrol/): GUI volume manager
- [`overskride`](/kaii-lb/overskride): GTK4 Bluetooth manager - "More settings" in the bluetooth page
- [`wf-recorder`](/ammen99/wf-recorder): amazing screen recorder! (for screen recording in control center)
- [`bluez`](https://www.bluez.org/download): bluez bluetooth manager

<p>You can install all of them with your distro's package manager, or build them yourself if needed. Click the package name to go to their official source code.</p>

## 💡 Tips
If you can't find one of the listed packages in your package manager, here are some tips to get it for your distro!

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