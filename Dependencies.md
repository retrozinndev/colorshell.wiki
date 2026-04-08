> ℹ️ **Notice**: package names that are listed below are from the **Arch Linux** repos. Some can also have the **same name in your distro's package repo**, but others may not. You can check which packages are available for your distro **before applying the dotfiles** (you can build any if needed);


# 📦 Needed Packages

- [`hyprland`](/hyprwm/Hyprland): of course 😝 
- [`hypridle`](/hyprwm/hypridle): idle daemon for Hyprland
- [`hyprlock`](/hyprwm/hyprlock): lock screen for Hyprland
- [`curl`](/curl/curl): fetch stuff via http. it's used to fetch the installation script(you may not remove it after installation)
- [`git`](/git/git): version control system, used in the installation(you probably want this)
- [`jq`](/jqlang/jq): json interpreter, used in the installation process and update script(you should also not remove it after installation)
- [`hyprpaper`](/hyprwm/hyprpaper): wallpaper daemon for Hyprland
- [`gobject-introspection`](https://gitlab.gnome.org/GNOME/gobject-introspection): GObject Introspection libraries support
- [`hyprpicker`](/hyprwm/hyprpicker): color picker for Hyprland
- [`kitty`](/kovidgoyal/kitty): terminal emulator with GPU acceleration that supports image rendering! 🐱 (You need this to open terminal windows in Hyprland in the first time)
- [`esbuild`](https://github.com/evanw/esbuild): bundle the shell executable ;P
- [`procps-ng`](https://gitlab.com/procps-ng/procps): process locating tools
- [`cliphist`](/sentriz/cliphist): clipboard manager
- [`socat`](https://repo.or.cz/socat.git): socket communication support for the shell(makes CLI calls faster)
- [`ttf-nerd-fonts-symbols-mono`](ryanoasis/nerd-fonts): nerd font symbols-only font(for some icon glyphs)
- [`wireplumber`](/PipeWire/wireplumber): policy manager for pipewire
- [`glycin`](https://gitlab.gnome.org/GNOME/glycin): image processing library (used in wallpapers plugin)
- [`glycin-gtk4`](https://gitlab.gnome.org/GNOME/glycin): library that better integrates glycin with gtk4
- [`networkmanager`](https://gitlab.freedesktop.org/NetworkManager/NetworkManager): network managing tool. enable `NetworkManager` service on systemd after installing it with `sudo systemctl enable NetworkManager` for the network to work correctly.
- [`nm-connection-editor`](https://gitlab.gnome.org/GNOME/network-manager-applet): manage networkmanager connections
- [`pipewire`](https://gitlab.freedesktop.org/pipewire/pipewire/): Audio server
- [`hyprpolkitagent`](/hyprwm/hyprpolkitagent): polkit agent for Hyprland (if it's not working, use [`polkit-gnome`](https://gitlab.gnome.org/Archive/policykit-gnome))
- [`gjs`](/GNOME/gjs): GnomeJS, GObject Bindings for JavaScript
- [`typescript`](/microsoft/typescript): The TypeScript compiler
- [`fcitx5`](/fcitx/fcitx5): Input bus, allows composing special characters in linux apps (needed for accurate composing)
- [`fcitx5-configtool`](/fcitx/fcitx5): Configuration tool for fcitx5
- [`fcitx5-qt`](/fcitx/fcitx5): Fcitx5 module for QT
- [`fcitx5-gtk`](/fcitx/fcitx5): Fcitx5 module for GTK
- [`aylurs-gtk-shell-git`](/Aylur/ags): cli to compile colorshell
- [`libastal-meta`](/Aylur/astal): astal libraries(bluetooth, network, mpris...)
- [`dart-sass`](/sass/dart-sass): compile the sass stylesheets(needed at runtime)
- [`python-pywal16`](/dylanaraps/pywal): color scheme generator used in the shell
- [`grim`](https://sr.ht/~emersion/grim): screenshot tool
- [`slurp`](/emersion/slurp): screen area-selection tool
- [`hyprsunset`](/hyprwm/hyprsunset): blue light filters for Hyprland
- [`pnpm`](/pnpm/pnpm): package manager for node, used at compile-time

## Quick Install
Before running the command below, ensure you have [yay] installed, or replace it with your preferred one of the [AUR helpers]. <br>
This is the command to install all of the packages above **(will only work with Arch Linux or an Arch-based distro!)**:
```nushell
yay -Syu --needed git gobject-introspection ttf-nerd-fonts-symbols-mono curl uwsm hyprland hypridle hyprlock hyprpaper socat hyprpicker kitty cliphist wireplumber networkmanager pipewire dart-sass glycin glycin-gtk4 fcitx5 fcitx5-qt fcitx5-configtool fcitx5-gtk nm-connection-editor procps-ng hyprpolkitagent jq pnpm gjs typescript aylurs-gtk-shell-git libastal-meta esbuild python-pywal16 grim slurp hyprsunset wf-recorder overskride 
sudo systemctl enable --now NetworkManager hyprpolkitagent
```

# 🌟 Optional
- [`uwsm`](/Vladimir-csp/uwsm): the universal wayland session manager, recommended way to start Hyprland
- [`pavucontrol`](https://freedesktop.org/software/pulseaudio/pavucontrol/): dedicated volume manager app
- [`overskride`](/kaii-lb/overskride): dedicated bluetooth app
- [`wf-recorder`](/ammen99/wf-recorder): screen recording(needed for the recording feature in the shell)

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