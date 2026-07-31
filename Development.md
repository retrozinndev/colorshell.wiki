This project uses `pnpm` to manage packages and running scripts.
To build the shell, run a development build or make a release build, you can use the project's integrated scripts.<br>
The most complicated ones have a help flag, so you can learn from there.

### Dependencies
You need all of the packages listed in [Wiki/Dependencies].

### Building
In a common build, the shell's gresource(icons and sass) will be targeted to the build output directory by default.
If you want to ship it, you likely want to use the `pnpm build:release` command with the `-g` flag.
```zsh
pnpm build # add `-g "/path/gresource"` to target the gresource to the specified file path
```
If you want to ship the build(or install it on your local machine), you'll likely prefer a release build:
```zsh
pnpm build:release
```
Don't forget to install the gresource to the actual target directory! Or else it'll not find the resource file and will fail
to load custom resources.<br>
Also, the environment variables are only actually used at runtime! It's passed as a literal string in the bash
variable format, then when the shell runs, it understands that it's an environment variable and replaces it with its value.

### Testing/Running the project
```zsh
pnpm dev
```
or if you actually only want to run the current build instead of building again:
```zsh
pnpm start
```

## Nix dependency hash
There's a script I made for you to quickly check and auto-update npm/pnpm dependency hashes:
```zsh
pnpm check:nix
```

## Compositor API
This section describes and guides you on how to implement colorshell's Compositor API for your Wayland Compositor.

> [!note]
> TODO

<!-- links -->
[wiki/dependencies]: https://github.com/retrozinndev/colorshell/wiki/Dependencies