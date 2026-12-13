# The Last Northern Lights: playtest builds

A real-time strategy game about defending the Nordic countries, near-future era. These are
early playtest builds: expect rough edges. This repository holds only the builds; the game's
source is private.

**Download:** open [the latest release](https://github.com/SamHatami/nordic-rts-releases/releases/latest)
and pick the file for your computer under *Assets*.

## Windows

1. Download `NordicDefence-Setup-<version>.exe` and open it.
2. Windows may say **"Windows protected your PC"**, because the game is not from a store.
   Click **More info**, then **Run anyway**. Only needed the first time.
3. No administrator password is needed. The Last Northern Lights lands in the Start menu.

## Mac (M1 or newer)

1. Download `NordicDefence-<version>-mac.zip`. It unpacks itself to **NordicDefence**.
2. Drag **NordicDefence** into **Applications**.
3. Open it. The first time macOS says it cannot check the app: click **Done**, open
   **System Settings, Privacy & Security**, scroll down and click **Open Anyway** next to
   NordicDefence. Only needed the first time.

## Linux (64-bit, Ubuntu 22.04 or newer)

1. Download `NordicDefence-<version>-linux.tar.gz` and unpack it:
   `tar xzf NordicDefence-<version>-linux.tar.gz`
2. Run `NordicDefence/install.sh`. The game lands in your applications menu and can be started
   with `nordic-defence`. No administrator password. (You can also run
   `NordicDefence/nordic-defence` straight away without installing.)
3. Remove it with `~/.local/share/nordic-defence/install.sh --uninstall`.

## Updates

When a new build is out, the game says so on its start menu and asks whether to update. It
downloads in the background and switches on the next start. If a new build fails to start,
the game goes back to the previous one by itself. Every update is signed; the game refuses
files that are not.

## Something broken?

- **Repair:** Start menu, *The Last Northern Lights*, **Repair The Last Northern Lights** downloads a fresh copy
  of the newest build and replaces the game files (Linux: `nordic-defence --repair`).
- **Reinstall:** run the installer again (Mac: download the zip again and replace the app);
  it puts every file back. Your campaign is kept
  either way (it lives in `%APPDATA%\nordic-rts`).
- Tell Sam what happened and which build you have (shown in the bottom right of the start menu).
