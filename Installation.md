This is the installation guide for colorshell! Thanks for being interested on it ❤️

## Installing a Display Manager
Display Managers are the Login Screen you see when you bootup your GNU/Linux OS. Already have one? Skip to the [next step](#Dependencies)! <br>
If you want to know more, go to the Arch Linux's [Display Manager] Wiki page.

Some of them are:
- [sddm](https://wiki.archlinux.org/title/SDDM) **(recommended)**: QML-based DM, can be styled to your liking.
- [gdm](https://wiki.archlinux.org/title/GDM): Gnome's Display Manager.
- [lightdm](https://wiki.archlinux.org/title/LightDM): Can use various front-ends written in any toolkit. (from Arch Wiki)

Choose one of them, install and enable their respective systemd service.

## Dependencies
You'll need to install all the packages listed in [Wiki/Dependencies] for your system before installing colorshell, quickly install all of them if you're using an Arch Linux, or an Arch-based system, with the command available in [Wiki/Dependencies#Quick Install].

## Installing the Shell
Now you can start the installation! If you're using NixOS, you can jump to [Installing on Nix(experimental)](#installing-on-nix). <br>
You can both run:
```zsh
bash -c "bash <(curl -s https://raw.githubusercontent.com/retrozinndev/colorshell/refs/heads/ryo/install.sh)"
```
Or use a less-_URLed_ version:
```zsh
git clone https://github.com/retrozinndev/colorshell && cd colorshell && bash ./install.sh
```
...and you're done installing! Now, proceed to the [next step](#starting-hyprland).

### Installing on Nix
You can install colorshell as you would install any flake, simple as that! (thanks to [**@conroy-cheers**](/conroy-cheers))
Please note that this is still in the experimental state ;P

```zsh
nix profile add "github:retrozinndev/colorshell/ryo"
```
> [!warning]
> For Nix: Don't forget to use a valid [`hyprpaper`](https://wiki.hypr.land/Hypr-Ecosystem/hyprpaper) configuration before running the shell!

## Starting Hyprland
The recommended way was to start Hyprland by using UWSM(Universal Wayland Session Manager), but vaxry decided to not recommend it anymore, due to some issues. 
But, if you would like to use UWSM: If you installed a [Display Manager], select the `Hyprland (uwsm-managed)` session in the sessions list. 

Or, if you don't want to use Hyprland with UWSM, just use the regular session.
Not using a Display Manager? You can add to your user profile:

With UWSM:
```bash
if uwsm may-start && uwsm select; then
    uwsm start default
fi
```
No UWSM:
```bash
Hyprland
```

If you want an official guide, follow [Systemd Startup](https://wiki.hypr.land/Useful-Utilities/Systemd-start) in the Hyprland Wiki.

That's just it, now you can enjoy colorshell in your system!! If you run into an issue, consider creating a new issue in the [Issues] page.
<br>Thank you so much for using colorshell! ❤️ 

<!-- Wiki pages -->
[Wiki/Dependencies]: /retrozinndev/colorshell/wiki/Dependencies
[Wiki/Dependencies#Quick Install]: /retrozinndev/colorshell/wiki/Dependencies#quick-install

<!-- Arch Wiki pages -->
[Display Manager]: https://wiki.archlinux.org/title/Display_manager

<!-- Repository -->
[Issues]: /retrozinndev/colorshell/issues