# KDE Desktop এ যেভাবে Configure করবেন। [Work in progress]
### শুরুর আগে:
কনফিগার করার আগে অবশ্যই আপনাকে [OpenBangla-Keyboard](https://github.com/OpenBangla/OpenBangla-Keyboard) Install করে নিতে হবে। Install করার পর একবার logout করে নিতে হবে, তা না করলে `ibus-setup` এ OpenBangla-Keyboard এর option দেখা যাবে না

```bash
$ echo 'export GTK_IM_MODULE=ibus' >> ~/.xprofile
$ echo 'export XMODIFIERS=@im=ibus' >> ~/.xprofile
$ echo 'export QT_IM_MODULE=ibus' >> ~/.xprofile
$ echo 'ibus-daemon -drx' >> ~/.xprofile
```