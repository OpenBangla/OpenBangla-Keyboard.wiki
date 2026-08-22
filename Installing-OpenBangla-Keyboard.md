# Installing OpenBangla Keyboard

Here we will show how to install OpenBangla Keyboard. Don't be afraid, installing OpenBangla Keyboard is very easy!

## Before you start

> If you had installed OpenBangla Keyboard 1.5.1 or an earlier version, [please uninstall it first](https://github.com/OpenBangla/OpenBangla-Keyboard/wiki/Uninstalling-OpenBangla-Keyboard).
>
> Make sure you have a working internet connection, since the installer needs to download files during setup.

## Quick install

Open your terminal and run this command in your **bash** shell. It has to be bash — otherwise it won't work:

```bash
bash -c "$(wget -q https://raw.githubusercontent.com/OpenBangla/OpenBangla-Keyboard/master/tools/install.sh -O -)"
```

> **Note:** This install script is planned for removal in a future release and doesn't support every distro. If it doesn't work on yours, use the package-based install below instead — please don't open an issue asking for the script to support a specific distro.

If you run into any other problems, please create an [Issue](https://github.com/OpenBangla/OpenBangla-Keyboard/issues).

## Installing from a package

You can download a prebuilt package directly from the [releases page](https://github.com/OpenBangla/OpenBangla-Keyboard/releases) and install it manually.

### Ubuntu/Debian and their derivatives

```bash
sudo apt install ./OpenBangla-Keyboard_2.0.0-ubuntu25.04.deb
```

*(Use the `debian13` package instead of `ubuntu25.04` if you're on Debian.)*

### Fedora and its derivatives

```bash
sudo dnf install ./OpenBangla-Keyboard_2.0.0-fedora42.rpm
```

### Arch Linux and its derivatives

```bash
sudo pacman -U OpenBangla-Keyboard_2.0.0-archlinux.pkg.tar.zst
```

Arch users also have the AUR available — see below.

## Arch Linux — AUR

```bash
paru -S openbangla-keyboard-bin
```

The AUR also has `openbangla-keyboard` (builds from the latest release source) and `openbangla-keyboard-git` (builds from the latest commit) if you'd rather not use the prebuilt binary. 

Swap in `yay` or your preferred AUR helper as needed.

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

### Ubuntu & Debian derivatives

```bash
sudo apt-get install build-essential rustc cargo cmake libibus-1.0-dev qtbase5-dev qtbase5-dev-tools libzstd-dev
```

### Fedora

```bash
sudo dnf install @buildsys-build rust cargo cmake qt5-qtdeclarative-devel ibus-devel libzstd-devel
```

### Arch Linux & its derivatives

```bash
sudo pacman -S base-devel rust cmake qt5-base libibus zstd
```

### openSUSE

```bash
sudo zypper install libQt5Core-devel libQt5Widgets-devel libQt5Network-devel libzstd-devel libzstd1 cmake make ninja rust ibus-devel ibus clang gcc patterns-devel-base-devel_basis
```

### Solus

```bash
sudo eopkg install -c system.devel rust qt5-base-devel ibus-devel zstd-devel git
```

### Building

Once you have the required libraries and binaries installed, clone the repository and change into the cloned folder:

```bash
git clone --recursive https://github.com/OpenBangla/OpenBangla-Keyboard.git
cd OpenBangla-Keyboard
```

Then run the build commands:

```bash
mkdir build && cd build
cmake ..
make
sudo make install
```