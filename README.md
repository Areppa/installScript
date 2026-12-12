⚠️ **WARNING**: Always review this script's contents thoroughly before execution. Use it at your own risk; the author is not liable for any damages or issues resulting from its use.

# Simple script to install software

This script will:
- Clone dotfiles repository
- Install `pacman` packages
- Install `AUR` packages using `paru`
- Install Flatpak packages

## Configuration

All files in the `software` directory are treated as software lists, with the following exceptions:

- `flatpak`: installed as Flatpak packages
- `aur`: installed as AUR packages
- All other files: installed via Pacman

## Usage

```bash
git clone https://github.com/Areppa/installScript

cd installScript

# Give permissions to execute install script and run it
chmod +x install.sh
./install.sh
```
