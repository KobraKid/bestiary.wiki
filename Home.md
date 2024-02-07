# Bestiary Wiki

This wiki will guide you through setting up your own custom Bestiary server. There are four main steps:

1. Create a server
2. Import a game package
3. Create views
4. Compile/publish views

## Creating a Package

See [Create a Package](./Create%20a%20Package.md) for documentation on creating packages.

## Adding a Package

Once you have a package, you'll want to use it. In order for it to be available for use in the Bestiary, you'll have to copy the package folder to the `Bestiary` folder, which can be found at `%LocalAppData%/Bestiary` on Windows, `~/Library/Application Support/Bestiary` on macOS, and `~/.local/share/Bestiary` or `$XDG_DATA_HOME/Bestiary` on Linux. 

Within the folder, create a subfolder - the name does not matter. _On Windows, create your package subfolder inside the `Data` folder._ Place the contents of the package within this subfolder so `package.json` is at the root of the subfolder. The folder structure should look like this:

```
./Bestiary             (./Data on Windows)
    > ./Pkg1
        > package.json
        > ./assets
        > [...]
    > ./Pkg2
        > package.json
        > [...]
```

## Attribution

<a href="https://www.flaticon.com/packs/font-awesome" title="arrow icons">Arrow icons created by Dave Gandy - Flaticon</a>