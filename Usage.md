This page explains how to use some of the nice features included in this shell.

> [!warning]
> Wireless Network(Wi-Fi) is not supported yet. Please contribute if you have a
> Wi-Fi card.

## Changing the Wallpaper
It's possible to do so by pressing <kbd>SUPER</kbd> + <kbd>W</kbd> or by [opening the control center](#opening-the-control-center) and clicking on the small image button on top.
Not seeing your wallpapers? Set the environment variable `$WALLPAPERS` in your Hyprland config to your wallpapers directory and restart your Hyprland session!

## Taking a Screenshot
You can do that by simply pressing <kbd>SUPER</kbd> + <kbd>Print</kbd> OR select a specific region by only pressing <kbd>Print</kbd>

## Don't Disturb
Want to hide the notification popups? Enable the DND mode by [opening the control center](#opening-the-control-center) and toggling the "Don't Disturb" tile.

## Managing Audio
### Per-app volume mixer
To do so, [open the Control Center](#opening-the-control-center) and click on the right-arrow button on the speaker slider.

### Changing output(speaker)
You can change the default speaker inside the Audio page, to do so, [open the Control Center](#opening-the-control-center) and click on the right-arrow button on the speaker volume slider. There's a device list there.

### Changing input(microphone)
You can change the default microphone inside the Microphone page. [Open the Control Center](#opening-the-control-center) and click on the right-arrow button on the microphone volume slider. There's a device list there.


## Screen Recording
You can start recording your screen by clicking the "Screen Recording" tile in the [Control Center](#opening-the-control-center). Stop it by clicking in the top bar screen-recording timer or by clicking in the screen recording tile again.

## Night Light and Gamma Control
[Open the Control Center](#opening-the-control-center), click on the "more" button on the "Night Light" tile, there you can control the Night Light temperature and gamma. (These settings are saved on shutdown)

## Creating command aliases
colorshell supports creating command aliases, so you can change it from the config file and it will work everywhere!
Just add an item to the `"aliases"` part in your config with the name and command you want to execute, then you can run it anywhere with `colorshell run %alias_name`, where `alias_name` is the name of the alias you chose.
Example:
```jsonc
"aliases": {
    "hello": "echo 'hello world!'"
}
```
```bash
$ colorshell run %hello

hello world!
```
_psst! if you're using [UWSM], the command will automatically run with it!_ <br>
Learn more on [Configuration#aliases](https://github.com/retrozinndev/colorshell/wiki/Configuration#aliases)

## Managing Bluetooth
[Open the Control Center](#opening-the-control-center) and click on the more(right-arrow) at the right side of the Bluetooth Tile.

### Adding new Devices
Click on the spinning arrow button inside the Bluetooth page to enable device discovery, 
wait for your new device to show up and click on it.

### Remove a device
In the bluetooth page, click on the 'x' button of the desired device.


## Reloading colorshell
This will reload the entire shell! You can do that by pressing <kbd>SUPER</kbd> + <kbd>F7</kbd> OR by running `colorshell reload` on your [terminal](#opening-the-terminal).

## Opening the Terminal
The default terminal is `kitty`, you can start it by pressing <kbd>SUPER</kbd> + <kbd>K</kbd>

## Opening the Control Center
You can click in the top-right button in the top bar, or via key combination: <kbd>SUPER</kbd> + <kbd>N</kbd>

## Opening the Date/Media Window
You can do so by pressing <kbd>SUPER</kbd> + <kbd>M</kbd>

## Searching your apps
Click the four-squares icon on the top bar to open the full-screen app search. You can close it by pressing the <kbd>Esc</kbd>(Escape) key, or by clicking outside of it.
Want to do it in a quicker way? Open the [multi-functional runner](#opening-the-runner) and search for your applications right-away!

## Opening the Runner
Colorshell's Runner has a lot of built-in functions! 
You can start it by pressing <kbd>SUPER</kbd> + <kbd>SPACE</kbd>

### Search your Applications
Just open the runner and start typing the application name you want to find! 
If it's not the first option, scroll through the results by using the arrow keys, then 
press <kbd>Enter</kbd>/<kbd>Return</kbd> to start the application.

### Running shell commands
Yes, it's possible to do that here as well! Run any shell commands directly from runner by adding the `!` prefix.<br>
> [!tip]
> Add a second `!` to show the command output on a notification!

### Selecting wallpaper
You can select image files to apply as wallpapers inside the runner too! The default wallpapers directory is `~/wallpapers`. You can set it to your preference by setting the `WALLPAPERS` environment variable in Hyprland.
Add the `#`(hashtag) prefix to your wallpaper search, or press <kbd>SUPER</kbd> + <kbd>W</kbd>

### Clipboard History
This one's very useful! You can search through your history by adding `>` as a prefix, or better, by pressing <kbd>SUPER</kbd> + <kbd>V</kbd>

### Controlling media
You can quickly control the currently-playing media by adding the `:` prefix.

### Search the web
Quickly start a search in the web by adding `?` as a prefix to your search.


## Quick-lock
You can quickly lock access to your user by pressing <kbd>SUPER</kbd> + <kbd>L</kbd> OR by clicking the lock button on control center.

## Controlling windows
### Toggle floating
To make the current window float(removes the window from tiling), press <kbd>SUPER</kbd> + <kbd>F</kbd>

### Changing focus
Change focus from window to window by pressing <kbd>SUPER</kbd> + Arrow Keys(direction).

### Moving
You can do that by pressing <kbd>SUPER</kbd> + <kbd>Shift</kbd> + Arrow Keys(direction).

### Toggling tiling orientation
Toggle the Tiling orientation by pressing <kbd>SUPER</kbd> + <kbd>J</kbd>

### Pseudo-tiling
Toggle pseudo-tiling for the current window by pressing <kbd>SUPER</kbd> + <kbd>P</kbd>


<!-- External Links -->
[uwsm]: https://wiki.hypr.land/Useful-Utilities/Systemd-start