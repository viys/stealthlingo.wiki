Prebuilt programs are published on the [Releases page](https://github.com/viys/stealthlingo/releases) for:

- Windows (x64)
- macOS (Intel and Apple silicon)
- Linux (x64 and ARM64)

No Rust toolchain is needed for these.

## Installer scripts

The installers put `stealthlingo` and its link helper `stealthlingo-link` in `~/.cargo/bin` and add that folder to your `PATH`. Open a new terminal afterwards so the new `PATH` takes effect.

Windows (PowerShell):

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://github.com/viys/stealthlingo/releases/latest/download/stealthlingo-installer.ps1 | iex"
```

macOS and Linux:

```bash
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/viys/stealthlingo/releases/latest/download/stealthlingo-installer.sh | sh
```

## Manual download

Download the archive for your system from the Releases page, unpack it, and keep `stealthlingo` and `stealthlingo-link` in the same folder. Add that folder to your `PATH`, or call the program by its full path.

## From source

Requires Rust 1.88 or newer and a C compiler (SQLite is bundled, so no system SQLite is needed).

```bash
cargo install --git https://github.com/viys/stealthlingo
# or, from a checkout
cargo install --path .
```

On Linux, building also needs the ALSA development package, for example `libasound2-dev` on Debian and Ubuntu.

## Audio on Linux

Pronunciation playback uses ALSA (`libasound2`), which desktop distributions ship by default. On a minimal server install, install `libasound2` if you want sound; everything else works without it.

## After installing

```bash
stealthlingo --help
stealthlingo config          # shows where your data is stored
```

On Windows you can also enable Ctrl+click in lookups once with `stealthlingo links install`; see [Clickable Lookups](Clickable-Lookups).

## Updating and uninstalling

Run the installer again to update. To uninstall, delete `stealthlingo` and `stealthlingo-link` from `~/.cargo/bin` (or wherever you put them). Run `stealthlingo links uninstall` first on Windows if you installed the link handler. Your words stay in the data directory until you delete it; see [Data and Backups](Data-and-Backups).
