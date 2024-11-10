## Taking a Hyprlock Screenshot
Taking a screenshot of your hyprlock view is a bit tricky. The only way I found on how to do so is:
- Open a terminal(Nu, Bash, zsh and others)
- In your shell, run:
> ⚠️ Note: Change `$env.HYPRLOCK_MONITOR` to the actual monitor name. It can be found using `hyprctl monitors`
```nushell
hyprctl dispatch "exec" "hyprlock"; sh -c 'sleep 1.5s'; hyprshot -m output -m $env.HYPRLOCK_MONITOR
```
- Your Hyprlock Screenshot will appear in `~/Pictures`(pictures dir) or in your `~`(home).