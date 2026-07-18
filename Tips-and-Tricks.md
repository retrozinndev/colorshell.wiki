## Taking a Lock Screen Screenshot
Taking a screenshot of the lock screen is a bit tricky. You have to do the following: <br>
- Open your terminal and run:
```nushell
sh -c "colorshell lock && sleep .8s && colorshell screenshot full"
```
- Your lock screen screenshot will appear your `XDG_PICTURES_DIR/Screenshots` (usually `~/Pictures/Screenshots`).

## There's a CLI!
Colorshell has an built-in command-line interface for you to use in your config!<br>
You can check it's docs with `colorshell --help` :3


## Uninstalling
We're at our goodbyes already...?!

<!-- Haruhi team, assemble!! -->
<img width="78" height="58" alt="chibi Haruhi Suzumiya crying" src="https://github.com/user-attachments/assets/7dbdf3dd-2f5a-47c0-bf9c-46333007e865" />

### AUR
```zsh
yay -Rns colorshell
```
(or `colorshell-git` if you use the latest commit version)

### Nix/NixOS
```zsh
nix profile remove colorshell
```

### From manual installation
You can remove colorshell from your user just by running:
```zsh
rm -rf ~/.local/bin/colorshell ~/.local/share/colorshell
```