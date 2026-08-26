Here we will show how to install OpenBangla Keyboard. Don't be afraid, installing OpenBangla Keyboard is very easy!

## Before you start
> [!IMPORTANT]
> If you have an older version installed, please [uninstall](https://github.com/OpenBangla/OpenBangla-Keyboard/wiki/Uninstalling-OpenBangla-Keyboard) it first.
>
> Make sure you have a working internet connection, since the installer needs to download files during setup.

> [!TIP]
> Looking to install or test the latest features from the development branch? Check out the [Develop Branch Installation Guide](https://github.com/OpenBangla/OpenBangla-Keyboard/discussions/420).

## Installing from a package

You can download a prebuilt package directly from the [releases page](https://github.com/OpenBangla/OpenBangla-Keyboard/releases) and install it manually.

```sh
# Pick one and run the command for your distribution:

# Ubuntu / Debian (apt)
sudo apt install ./OpenBangla-Keyboard_*.deb

# Fedora (dnf)
sudo dnf install ./OpenBangla-Keyboard_*.rpm

# Arch Linux (pacman)
sudo pacman -U ./OpenBangla-Keyboard_*.pkg.tar.zst
```

Arch users also have the AUR available — see below.

```bash
paru -S openbangla-keyboard-bin
```
> [!NOTE]
> The AUR also has `openbangla-keyboard` (builds from the latest release source) and `openbangla-keyboard-git` (builds from the latest commit) if you'd rather not use the prebuilt binary. Swap in `yay` or your preferred AUR helper as needed.

## Other distributions

Check the [Releases](https://github.com/OpenBangla/OpenBangla-Keyboard/releases) page for a package that fits your system. If your distro isn't covered and has something unique or independent going on, please start a [Discussion](https://github.com/OpenBangla/OpenBangla-Keyboard/discussions) or open an [Issue](https://github.com/OpenBangla/OpenBangla-Keyboard/issues) so we can look into it.

## Finally

After installing OpenBangla Keyboard, log out and back in (or restart your system), then [configure your desktop environment](https://github.com/OpenBangla/OpenBangla-Keyboard/wiki/Configuring-Environment).

If this doesn't work out for you, please create an [Issue](https://github.com/OpenBangla/OpenBangla-Keyboard/issues).

## Compiling on GNU/Linux

OpenBangla Keyboard currently has the following build dependencies:

- GNU GCC 8 (or later) or Clang 7 (or later) compiler
- Rust 1.34.0 or later
- GNU Make or Ninja
- CMake
- Qt 5.15 or later
- iBus development library
- Zstandard compression library (zstd)

```sh
# Pick one and run the command for your distribution:

# Ubuntu / Debian (apt)
sudo apt-get install build-essential rustc cargo cmake libibus-1.0-dev qtbase5-dev qtbase5-dev-tools libzstd-dev

# Fedora (dnf)
sudo dnf install @buildsys-build rust cargo cmake qt5-qtdeclarative-devel ibus-devel libzstd-devel

# Arch Linux (pacman)
sudo pacman -S base-devel rust cmake qt5-base libibus zstd

# openSUSE (zypper)
sudo zypper install libQt5Core-devel libQt5Widgets-devel libQt5Network-devel libzstd-devel libzstd1 cmake make ninja rust ibus-devel ibus clang gcc patterns-devel-base-devel_basis

# Solus (eopkg)
sudo eopkg install -c system.devel rust qt5-base-devel ibus-devel zstd-devel git
```
### Building & Installing

After installing the required dependencies, clone the repository, compile the source code, and install the package on your system:

```sh
# Clone the repository and navigate into the project folder
git clone --recursive https://github.com/OpenBangla/OpenBangla-Keyboard.git
cd OpenBangla-Keyboard

# Create a build directory, compile, and install
mkdir build && cd build
cmake ..
make
sudo make install
```

https://github.com/OpenBangla/OpenBangla-Keyboard/wiki/Installing-OpenBangla-Keyboard#finally
