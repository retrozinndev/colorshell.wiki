## Taking a Lock Screen Screenshot
Taking a screenshot of the lock screen is a bit tricky. You have to do the following: <br>
- Open your terminal and run:
```nushell
sh -c "hyprctl dispatch exec hyprlock && sleep .8s && sh $XDG_CONFIG_HOME/hypr/scripts/screenshot.sh full"
```
- Your Hyprlock Screenshot will appear your `~/Pictures`(pictures dir) or in your `~`(home).

## There's a CLI!
colorshell has an built-in command-line interface for you to use in your configs! You can check it's help docs with `colorshell help` :3


## Uninstalling
We're at our goodbyes already...?!

<img width="78" height="58" alt="chibi Haruhi Suzumiya crying" src="https://github.com/user-attachments/assets/7dbdf3dd-2f5a-47c0-bf9c-46333007e865" />

> [!note]
> Nix users can just remove the nix flake from their system:
> ```zsh
> nix profile remove colorshell
> ```

You can remove colorshell from your system just by running:
```zsh
rm -r ~/.local/bin/colorshell $XDG_DATA_HOME/colorshell $XDG_CACHE_DIR/colorshell $XDG_CONFIG_HOME/colorshell
```


If you also want to remove all the dependencies, you can edit the first command of [Dependencies#Quick Install](https://github.com/retrozinndev/colorshell/wiki/Dependencies#quick-install), replacing the `-Syu` part with `-Rns`.
> [!warning]
> This will remove all the packages listed in [Dependencies](https://github.com/retrozinndev/colorshell/wiki/Dependencies)!! 
> Use this with caution: please check which packages from the list you want to keep in your system.