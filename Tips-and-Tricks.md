## Taking a Lock Screen Screenshot
Taking a screenshot of the lock screen is a bit tricky. You have to do the following: <br>
- Open your terminal and run:
```nushell
sh -c "hyprctl dispatch exec hyprlock && sleep .8s && sh $XDG_CONFIG_HOME/hypr/scripts/screenshot.sh full"
```
- Your Hyprlock Screenshot will appear your `~/Pictures`(pictures dir) or in your `~`(home).

## There's a CLI!
colorshell has an built-in command-line interface for you to use in your configs! You can check it's help docs with `colorshell help` :3