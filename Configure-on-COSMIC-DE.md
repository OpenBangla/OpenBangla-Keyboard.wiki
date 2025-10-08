## COSMIC Desktop তে যেভাবে Fcitx ভার্সনটি configure করবেন।

### যা করা লাগবেঃ

1. ভবিষ্যতে আশা করি OBK Team Fcitx ভার্সনের প্যাকেজ Release করবেন। আপাতত নিজেই প্যাকেজ compile করে নিতে হবে। এক্ষেত্রে https://github.com/asifakonjee/openbangla-script/blob/main/fcitx5.sh এই স্ক্রিপ্ট অনুযায়ী apt প্যাকেজ ম্যানেজারের জন্য সেটআপ করে compile করা যেতে পারে।
2. OBK Fcitx প্যাকেজটি ইন্সটল করে COSMIC Settings > Applications > Startup Applications > Add app মেনুতে গেলে ছবির মত Fcitx 5 একটি অপশন থাকবে, Fcitx 5 এর পাশে থাকা Add বাটনে ক্লিক করুন।
   ![startup-fcitx5.png](https://github.com/user-attachments/assets/fbee6a39-2542-4d39-aa16-c0822bc389e3)
3. প্রথমবার Applications থেকে Fcitx 5 Configuration App সিলেক্ট করলে  ছবির মত একটা উইন্ডো ওপেন হবে, প্রথমবার ওপেন করলে fcitx daemon currently not running আসলে "Run Daemon" ক্লিক করুন। এরপর ডানপাশের সার্চবক্সে "OpenBangla" টাইপ করলে OpenBangla Keyboard এর দেখতে পাওয়া যাবে, OpenBangla Keyboard সিলেক্ট করে মাঝে লাল বক্স করা বামপাশমুখি Arrow তে ক্লিক করলে OpenBangla Keyboard অপশনটি বামপাশে চলে আসবে, এবার Apply বাটনে ক্লিক করে উইন্ডোটি ক্লোজ করলে OpenBangla Keyboard চালু হবে।

![fcitx-configuration](https://github.com/user-attachments/assets/e0b98733-c644-47eb-a419-9cfc3a4e5e2b)

4. এবার আপনার `Shell` এর কনফিগার ফাইল এ এই তিন লাইন যোগ করে নিতে হবে। অধিকাংশ মানুষ Bash / ZSH ব্যাবহার করে তাদের জন্য যথাক্রমে `~/.bashrc` অথবা `~/.zshrc` ফাইল এ এই লাইন গুলো যোগ করে নিতে হবে।

```bash
XMODIFIERS=@im=fcitx
GTK_IM_MODULE=fcitx
QT_IM_MODULE=fcitx
```

5. এবার একবার `logout` করে `login` করুন অথবা Restart করুন। এখন থেকে `OpenBangla Keyboard` ব্যবহার করে [টাইপ](Getting-started-using-OpenBangla-Keyboard) করতে পারবেন।

6. Layout পরিবর্তন করতে ছবির মতো Fcitx Panel Applet এ ক্লিক করে OpenBanga Keyboard সিলেক্ট করুন। এখন আপনি বাংলাতে টাইপ করতে পারবেন।

![fcitx-applet](https://github.com/user-attachments/assets/868f7145-b0d8-4952-8537-d1a701fdf7b8)

![select-obk](https://github.com/user-attachments/assets/fe0f26e8-d1c6-4c4f-95c7-f707ffa26aed)

![libreoffice](https://github.com/user-attachments/assets/4a5f152f-763e-4a00-9c72-a88bb4d6affb)

**Note: Cosmic এর নিজস্ব Application যেমনঃ Cosmic Files, Cosmic Text, Cosmic Terminal etc. এগুলো এবং Electron based কিছু অ্যাপে এখনো লেখা যাবে না। আশা করি সেগুলো COSMIC Desktop সমাধান করবে।** 