# Installing OpenBangla Keyboard
Here we will show how to install OpenBangla Keyboard. Don't be afraid, installing OpenBangla Keyboard is very easy!
## Ubuntu
OpenBangla Keyboard supports Ubuntu 16.04 and Ubuntu 18.04 LTS version. Install OpenBangla Keyboard on your system by running the following commands:
```bash
$ curl -s https://packagecloud.io/install/repositories/mominul/OpenBangla/script.deb.sh | sudo bash
$ sudo apt install openbangla-keyboard
```
After the installation completes, you have to log out from your session. If your Ubuntu version is 17.04 or earlier visit [Configure on Unity DE](https://github.com/OpenBangla/OpenBangla-Keyboard/wiki/Configure-on-Unity-DE) otherwise visit [Configure on Gnome DE](https://github.com/OpenBangla/OpenBangla-Keyboard/wiki/Configure-on-Gnome-DE).
## Fedora
OpenBangla Keyboard supports Fedora 27 version. Install OpenBangla Keyboard on your system by running the following commands:
```bash
$ curl -s https://packagecloud.io/install/repositories/mominul/OpenBangla/script.rpm.sh | sudo bash
$ sudo dnf install openbangla-keyboard
```
After the installation completes, you have to log out from your session. You will need to [configure Gnome DE](https://github.com/OpenBangla/OpenBangla-Keyboard/wiki/Configure-on-Gnome-DE) for OpenBangla Keyboard to work.

## Installing from packages
OpenBangla Keyboard comes with `Deb` and `RPM` packages. Download the installer package from [releases](https://github.com/OpenBangla/OpenBangla-Keyboard/releases) section.
### Using the installer file
Run the package with your's distribution's package manager(Ubuntu Software on Ubuntu). After the installation completes, you have to log out from your session. Use iBus UI or run `ibus-setup` to add **OpenBangla Keyboard**. To get help on configuring OpenBangla Keyboard, visit [Configure on Gnome DE](https://github.com/OpenBangla/OpenBangla-Keyboard/wiki/Configure-on-Gnome-DE) or [Configure on Unity DE](https://github.com/OpenBangla/OpenBangla-Keyboard/wiki/Configure-on-Unity-DE).