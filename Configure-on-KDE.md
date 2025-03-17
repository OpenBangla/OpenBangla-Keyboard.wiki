# KDE তে যেভাবে Configure করবেন।
### শুরুর আগে:

**আপনি যদি একটি ভিডিওর মাধ্যমে প্রতিটি স্টেপ সঠিকভাবে অনুসরণ করতে চান, তাহলে Arch KDE এর ইন্সটলেশন এর একটি সম্পূর্ণ ভিডিও আমাদের ইতিমধ্যেই করা আছে যা আপনি [এখান](https://youtu.be/C8vnR1AY6sA) থেকে দেখে নিতে পারেন।**

কনফিগার করার আগে অবশ্যই আপনাকে [OpenBangla-Keyboard](https://github.com/OpenBangla/OpenBangla-Keyboard) Install করে নিতে হবে। 


### যা করা লাগবে:

1. প্রথমে `ibus preferences` Start মেনু থেকে search করে click করুন।

<a href="https://imgbb.com/"><img src="https://i.ibb.co/JcvDtHZ/Screenshot-20190301-121841.png" alt="Screenshot-20190301-121841" border="5" /></a>

2. প্রোগ্রামটি চালু হলে এরকম একটি warning দিতে পারে। আপাতত এটাকে `OK` চাপ দিয়ে ignore করুন। 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/xzTDRdJ/ibus-Warning.png" alt="ibus-Warning" border="0" /></a>

3. এরপর এরকম একটি Window আসবে সেখানে `Input Method` tab এ গিয়ে `Add` বাটন এ ক্লিক করুন। 

<a href="https://ibb.co.com/JwySKSzH"><img src="https://i.ibb.co.com/Q3Cxfx6M/Screenshot-20250317-142033.png" alt="Screenshot-20250317-142033" border="0"></a>

4. এই Window তে dot অংশে ক্লিক করার পর সব ভাষার লিস্ট আসবে, সেখান থেকে Bengali নির্বাচন করুন।

<a href="https://imgbb.com/"><img src="https://i.ibb.co/fMgVpR6/Screenshot-20190301-120323.png" alt="Screenshot-20190301-120323" border="0" /></a>    <a href="https://imgbb.com/"><img src="https://i.ibb.co/3dcNZC2/Screenshot-20190301-120339.png" alt="Screenshot-20190301-120339" border="0" /></a>

5. এবার `OpenBangla Keyboard` নির্বাচন করুন এবং `Add` বাটন চাপুন।

<a href="https://imgbb.com/"><img src="https://i.ibb.co/SdNBrLX/Screenshot-20190301-120347.png" alt="Screenshot-20190301-120347" border="0" /></a>

6. কাজ প্রায় শেষ। এবার আপনার `Shell` এর কনফিগার ফাইল এ এই তিন লাইন যোগ করে নিতে হবে। অধিকাংশ মানুষ Bash / ZSH ব্যাবহার করে তাদের জন্য যথাক্রমে `~/.bashrc` অথবা `~/.zshrc` ফাইল এ এই লাইন গুলো যোগ করে নিতে হবে। আমাদের পক্ষে সব `shell` এর config দেওয়া সম্ভব নয়। যারা অন্য গুলো ব্যাবহার করেন তারা নিজ দায়িত্বে এই কমান্ড এর সমতুল্য কমান্ড বসিয়ে নিবেন। 
```bash
# Ibus KDE
export GTK_IM_MODULE=ibus
export QT_IM_MODULE=ibus
export XMODIFIERS=@im=ibus
```
তবে আপনি যদি মাঞ্জারো ব্যবহারকারী হন, তাহলে `manjaro-asian-input-support-ibus` প্যাকেজটি ইন্সটল করলেই `Shell` কনফিগার হয়ে যাবে:
```
git clone https://aur.archlinux.org/manjaro-asian-input-support.git
cd manjaro-asian-input-support
makepkg
pacman -U ibus-input-support-*.pkg.tar.zst
```

7. এবার একবার `logout` করে `login` করুন। এখন থেকে `OpenBangla Keyboard` ব্যবহার করে [টাইপ](Getting-started-using-OpenBangla-Keyboard) করতে পারবেন।

**নোটঃ** যদি Libre Office ব্যবহার করতে সমস্যা হয়ে থাকে এই লাইনটি `~/.bashrc` অথবা `~/.zshrc` ফাইল এ যোগ করে নিবেন। 
```bash
export OOO_FORCE_DESKTOP="gnome" libreoffice
```

8. আপনি যদি `IBus Preferences` কে আপনার সিস্টেমে default input method হিসেবে ব্যবহার করতে চান। তাহলে, নিচে দেওয়ার লাইনগোলো `~/.config/autostart/ibus-daemon.desktop` এ যোগ করতে হবে। এতে করে আপনার সিস্টেম reboot দেওয়ার পরো `IBus Preferences` ব্যবহার করবে। 

```
[Desktop Entry]
Type=Application
Exec=ibus-daemon -rxRd
Hidden=false
NoDisplay=false
Name=IBus Daemon
Comment=Start IBus at login
```