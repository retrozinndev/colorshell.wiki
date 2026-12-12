This page explains how to use some of the nice features included in this shell.

> [!note]
> Wireless Network(Wi-Fi) is not supported yet. Please contribute if you have a
> Wi-Fi card.

## Changing the Wallpaper
[Open the control center](#opening-the-control-center) and click in the small image button on top.
Not seeing your wallpapers? Set the environment variable `$WALLPAPERS` in your Hyprland config
to your wallpapers directory and restart your Hyprland session!

## Taking a Screenshot
See `colorshell screenshot --help`. You need `grim` and `slurp` installed for it to work ;)

## Don't Disturb (DND)
Enable DND by [opening the control center](#opening-the-control-center) and toggling the
"Don't Disturb" tile.

## Running apps/commands
You can run commands with `colorshell run -c "command"`.
It also supports executing desktop entries!!

## Managing Audio
### Per-app volume mixer
[Open the Control Center](#opening-the-control-center) and click on the right-arrow button on 
the right of the speaker slider.

### Changing output(speaker)
You can change the default speaker inside the Audio page. To do so, 
[open the Control Center](#opening-the-control-center) and click on the right-arrow button on
the speaker volume slider. There's a device list there.

### Changing input(microphone)
You can change the default microphone inside the Microphone page.
[Open the Control Center](#opening-the-control-center) and click on the right-arrow button on
the microphone volume slider. There's a device list there.


## Screen Recording
You can start recording your screen by clicking the "Screen Recording" tile in the [Control Center](#opening-the-control-center). Stop it by clicking in the top bar screen-recording timer or by clicking in the screen recording tile again.

P.S.: You need `wf-recorder` installed for this feature to work.

## Night Light and/or Gamma Control
[Open the Control Center](#opening-the-control-center), click on the "more" button on the "Night Light" tile, there you can control the Night Light temperature and gamma. (These settings are saved on shutdown)

P.S.: You need `hyprsunset` installed in order to make this work.

## Creating command aliases
Colorshell supports creating command aliases, so you can change it from the config file and it will work everywhere!
Just add an item to the `"aliases"` part in your config with the name and command you want to execute, then you can run it anywhere with `colorshell run --alias alias_name`, where `alias_name` is the name of the alias you chose.
Example:
```jsonc
"aliases": {
    "hello": "echo 'hello world!'"
}
```
```bash
$ colorshell run --alias hello

hello world!
```
_psst! if you're using [UWSM], the command will automatically run with it!_ <br>
Learn more on [Configuration#aliases](https://github.com/retrozinndev/colorshell/wiki/Configuration#aliases)

## Managing Bluetooth
[Open the Control Center](#opening-the-control-center) and click on the more(right-arrow) at the right side of the Bluetooth Tile.

### Adding new Devices
Click on the spinning arrow button inside the Bluetooth page to enable device discovery, 
wait for your new device to show up and choose it.

### Remove a device
In the Bluetooth page, click on the 'x'(or trash) button of the desired device.


## Reloading the shell
> [!warning]
> This will reload the entire shell! 

You can do so by running `colorshell reload`.

## Opening the Control Center
You can click in the top-right button in the top bar.

## Opening the Date/Media Window
You can do so by running `colorshell toggle -w center-window`.

## Searching your apps
Click the four-squares icon on the top bar to open the full-screen app search. You can close it by pressing the <kbd>Esc</kbd>(Escape) key, or by clicking outside of it.
Want to do it in a quicker way? Open the [multi-functional runner](#opening-the-runner) and do your search!


## Opening the Runner
Colorshell's Runner has a lot of built-in functions! 
You can start it by running `colorshell runner`(please use a keybind for this!!)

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
Add the `#`(hashtag) prefix to your wallpaper search(or `colorshell runner -t "\#").

P.S.: You need `hyprpaper` installed for this to work.

### Clipboard History
This one's very useful! You can search through your history by adding `>` as a prefix.

P.S.: You need `cliphist` installed in order to make this work.

### Controlling media
You can quickly control the currently-playing media by adding the `:` prefix.

### Searching the web
Quickly start a search in the web by adding `?` as a prefix to your search.

### Select-to-kill window
You can start the select-to-kill mode with `:k` command in the runner

## Quick-lock
You can quickly lock access to your user by clicking the lock button in the control center OR running `colorshell lock`.


<!-- External Links -->
[uwsm]: https://wiki.hypr.land/Useful-Utilities/Systemd-start