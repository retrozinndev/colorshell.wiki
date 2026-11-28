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

## Using AI
Please refer to [Wiki/FAQ#Can I use AI to contribute?](https://github.com/retrozinndev/colorshell/wiki/FAQ#can-i-use-ai-to-contribute).

## Nix dependency hash
There's a script I made for you to quickly check and auto-update npm/pnpm dependency hashes:
```zsh
pnpm check:nix
```

## ColorEngine
`ColorEngine` is a system that can abstract a variety of color scheme generators into a common interface for generating colors.

You can implement one by following examples, e.g.: [`Pywal16`](https://github.com/retrozinndev/colorshell/blob/main/src/modules/color/engine/pywal16.ts)(for the pywal16 color generator).

### Implementation
`ColorEngine` is a simple interface that provides the following methods: `getColors` and `getColorsAsync`, which generates the color scheme with the desired tool for the implementation(there are also some extra fields, just take a look at the [interface declaration](https://github.com/retrozinndev/colorshell/blob/main/src/modules/color/engine/index.ts), it's pretty descriptive).

Both should return a complete `ColorEngine.Colors` object with the colors being CSS values in the string format(you can use `oklch` transforms and things like `calc` to make a color).

New implementations should be placed exactly in the `src/modules/color/engine` directory. Add your implementation class to the `Color.engines` static array, in the [`src/modules/color/index.ts`](https://github.com/retrozinndev/colorshell/blob/main/src/modules/color/index.ts) module; the engine name for the configuration file is the same as the class name, but in lowercase. So using a different engine would be like this, for example:

- New `ColorEngine` implementation added for "matugen"
  - Implementation class name: "Matugen"
  - Configuration name for engine: "matugen"(got from class name into lowercase)

- `XDG_CONFIG_HOME/colorshell/config.json`:
```jsonc
// ...
"color": {
    "engine": "matugen",
    "backend": "default"
},
// ...
```


## Compositor API
This section describes and guides you on how to implement colorshell's Compositor API for your Wayland Compositor.

> [!note]
> TODO

<!-- links -->
[wiki/dependencies]: https://github.com/retrozinndev/colorshell/wiki/Dependencies