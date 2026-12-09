# Ginger Auto

**Automatic Ctrl+D & Enter helper for Ginger 2D and Ginger 3D**
**Ginger 2D ও Ginger 3D-এর জন্য অটোমেটিক Ctrl+D ও Enter সহায়ক সফটওয়্যার**

Developed By **MD. MOSTASIM BILLAH OSAMA**

[English](#english) | [বাংলা](#বাংলা) | [Full PDF manual (EN & BN)](docs/Ginger_Auto_User_Manual_EN_BN.pdf)

<p align="center"><img src="images/ui_ready.png" width="420" alt="Ginger Auto main window"></p>

---

## English

### What it does
Ginger Auto is a small Windows program that presses **Ctrl+D** for you in Ginger 2D / Ginger 3D, presses **Enter** whenever the **"Please acquire again"** Warning appears, and **stops by itself** as soon as any other screen appears (for example, when the map download starts).

### Features
- One-click **Run** and **Stop** buttons, no need to reopen the program
- Works with both Ginger 2D and Ginger 3D
- Stops automatically when any screen other than the Warning appears
- Stops immediately if you press any key while it is running
- No installation, just one `.exe` file

### Requirements
- Windows 10 or 11 (64-bit)
- Ginger 2D or Ginger 3D installed and signed in

### Download
Get `Ginger_Auto_GUI.exe` from the [Releases](../../releases) page.

> **First time only:** Windows may show "Windows protected your PC" because the program is new and unsigned. Click **More info**, then **Run anyway**.

<p align="center"><img src="images/ss1.png" width="300"> &nbsp; <img src="images/ss2.png" width="300"></p>

### The main window
<p align="center"><img src="images/ui_ready_badges.png" width="420"></p>

| # | Item | Description |
|---|------|-------------|
| 1 | Ginger window name box | Any part of the Ginger window title (default: `ginger`). Not case-sensitive. |
| 2 | Status line | Shows Ready, Starting, Running, or the reason it stopped. |
| 3 | Run | Starts the work. The window minimizes and work begins after 1 second. |
| 4 | Stop | Stops the work (active only while running). |
| 5 | Credit | Developed By MD. MOSTASIM BILLAH OSAMA |

### How to use
1. Open Ginger 2D or 3D and stay on the screen where you would press Ctrl+D yourself.
2. Open `Ginger_Auto_GUI.exe` and check that the name box says `ginger`.
3. Click **Run**. The window minimizes and work starts after 1 second.
4. Ctrl+D is pressed; when the Warning appears, Enter is pressed. This repeats about 3 times per second. Do not touch the keyboard.
5. When a screen other than the Warning appears, it stops, beeps and shows the reason.
6. Click **Run** again whenever you need it.

<p align="center"><img src="images/warning.png" width="260" alt="Warning dialog"> &nbsp; <img src="images/ui_running.png" width="360" alt="Running state"></p>

### How it works
After Ctrl+D the program waits up to 2 seconds for the **Warning** window (recognized by its title). If it appears, it presses Enter. If not, it treats it as another screen (such as the download screen) and stops.

### Three ways it stops
| You click Stop | You press any key | Another screen appears |
|---|---|---|
| <img src="images/ui_stop_manual.png" width="220"> | <img src="images/ui_stop_key.png" width="220"> | <img src="images/ui_stop_screen.png" width="220"> |

### Troubleshooting
| Problem | What to do |
|---|---|
| Stops right after Run with "A screen other than Warning appeared" | Make sure Ginger is open and the name box matches part of its title. Check whether the download screen already opened. |
| Ctrl+D does not reach Ginger | Type `ginger` (or part of the Ginger title) in the name box and click Run again. |
| Stops with "You pressed a key" | Keep your hands off the keyboard while it runs. |
| Nothing visible after Run | The window minimizes on purpose. Check the taskbar. Press any key to stop. |
| Windows or antivirus blocks the file | Click More info, then Run anyway. |

### Notes
- Do not type or press keys while it is running. Any key press stops it.
- Keep important windows closed during use. Ctrl+D goes to the active window if Ginger cannot be found.
- Close the program with the X button; this also stops any running work.

---

## বাংলা

### এটি কী করে
Ginger Auto একটি ছোট Windows সফটওয়্যার। এটি Ginger 2D / Ginger 3D-তে নিজে নিজে **Ctrl+D** চাপে, **"Please acquire again"** Warning এলে **Enter** চাপে, আর Warning ছাড়া অন্য কোনো স্ক্রিন এলে (যেমন ম্যাপ ডাউনলোড শুরু হলে) **নিজে থেকেই বন্ধ** হয়ে যায়।

### বৈশিষ্ট্য
- এক ক্লিকে **Run** ও **Stop**, প্রতিবার সফটওয়্যার নতুন করে খুলতে হয় না
- Ginger 2D ও Ginger 3D, দুটোতেই কাজ করে
- Warning ছাড়া অন্য স্ক্রিন এলে নিজে থেকে বন্ধ হয়
- কাজ চলার সময় যেকোনো কী চাপলেই সঙ্গে সঙ্গে বন্ধ হয়
- ইনস্টল করতে হয় না, শুধু একটি `.exe` ফাইল

### যা লাগবে
- Windows 10 বা 11 (64-bit)
- Ginger 2D বা Ginger 3D ইনস্টল করা এবং লগইন করা

### ডাউনলোড
[Releases](../../releases) পেজ থেকে `Ginger_Auto_GUI.exe` ডাউনলোড করুন।

> **প্রথমবার:** সফটওয়্যারটি নতুন ও সাইন করা নয় বলে Windows "Windows protected your PC" দেখাতে পারে। তখন **More info** চাপুন, তারপর **Run anyway** চাপুন।

### মূল উইন্ডো
| # | অংশ | কাজ |
|---|------|------|
| 1 | Ginger window name বক্স | Ginger উইন্ডোর টাইটেলের যেকোনো অংশ (ডিফল্ট: `ginger`)। বড়/ছোট হাতের অক্ষর কোনো সমস্যা নয়। |
| 2 | স্ট্যাটাস লাইন | Ready, Starting, Running, অথবা বন্ধ হওয়ার কারণ দেখায়। |
| 3 | Run | কাজ শুরু করে। উইন্ডো minimize হয় এবং ১ সেকেন্ড পর কাজ শুরু হয়। |
| 4 | Stop | কাজ বন্ধ করে (শুধু চলার সময় চালু থাকে)। |
| 5 | ডেভেলপারের নাম | Developed By MD. MOSTASIM BILLAH OSAMA |

### ব্যবহারের নিয়ম
1. Ginger 2D বা 3D খুলুন এবং যেখানে নিজে Ctrl+D চাপতেন সেই স্ক্রিনে থাকুন।
2. `Ginger_Auto_GUI.exe` খুলুন এবং নাম বক্সে `ginger` লেখা আছে কিনা দেখুন।
3. **Run** চাপুন। উইন্ডো minimize হবে এবং ১ সেকেন্ড পর কাজ শুরু হবে।
4. Ctrl+D চাপা হবে, Warning এলে Enter চাপা হবে। এটি প্রতি সেকেন্ডে প্রায় ৩ বার চলে। কিবোর্ডে হাত দেবেন না।
5. Warning ছাড়া অন্য স্ক্রিন এলে বন্ধ হবে, বিপ শব্দ হবে এবং কারণ দেখাবে।
6. দরকার হলে আবার **Run** চাপুন।

### কীভাবে কাজ করে
Ctrl+D চাপার পর সফটওয়্যার সর্বোচ্চ ২ সেকেন্ড **Warning** উইন্ডোর (টাইটেল দেখে চেনে) জন্য অপেক্ষা করে। এলে Enter চাপে। না এলে সেটিকে অন্য স্ক্রিন (যেমন ডাউনলোড স্ক্রিন) ধরে নিয়ে বন্ধ হয়ে যায়।

### সমস্যা ও সমাধান
| সমস্যা | কী করবেন |
|---|---|
| Run চাপার সঙ্গে সঙ্গে "A screen other than Warning appeared" লিখে বন্ধ হয় | Ginger খোলা আছে কিনা এবং নাম বক্সের লেখা Ginger-এর টাইটেলের অংশ কিনা দেখুন। ডাউনলোড স্ক্রিন আগেই খুলেছে কিনা দেখুন। |
| Ctrl+D Ginger-এ যাচ্ছে না | নাম বক্সে `ginger` (বা Ginger টাইটেলের অংশ) লিখে আবার Run চাপুন। |
| "You pressed a key" লিখে বন্ধ হয় | কাজ চলার সময় কিবোর্ডে হাত দেবেন না। |
| Run চাপার পর কিছু দেখা যায় না | উইন্ডো ইচ্ছাকৃতভাবে minimize হয়। টাস্কবার দেখুন। বন্ধ করতে যেকোনো কী চাপুন। |
| Windows বা অ্যান্টিভাইরাস ফাইল আটকায় | More info → Run anyway চাপুন। |

---

Developed By **MD. MOSTASIM BILLAH OSAMA**
