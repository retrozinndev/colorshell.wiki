## Taking a Lock Screen Screenshot
Taking a screenshot of the lock screen is a bit tricky. You have to do the following: <br>
- Open your terminal and run:
```nushell
hyprctl dispatch exec "hyprlock" ; sh -c "sleep .8s" ; sh -c 'sh $XDG_CONFIG_HOME/hypr/scripts/screenshot.sh full'
```
- Your Hyprlock Screenshot will appear your `~/Pictures`(pictures dir) or in your `~`(home).