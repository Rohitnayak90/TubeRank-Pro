# 🚀 TubeRank Pro — YouTube SEO Generator

Topic dalo, pura YouTube SEO kit pao: searching keywords, best title options, description, search tags (500 character limit ke andar, har tag alag), pinned comment, Instagram/Facebook caption, SEO rating aur viral chance rating.

App Hindi/Hinglish mein hai aur mobile par aaram se chalti hai. Ye ek Android app hai jo [Capacitor](https://capacitorjs.com) se bani hai — andar web app (`www/index.html`) chalti hai.

## ✨ Features

- 🎬 Topic + channel type (KNOW YOUR ROOT / 3D Building Wala / Bejubaan Dost / General) se SEO kit
- 🪝 Pehle 3 second ka hook
- 🔍 Searching keywords (log sach mein jo search karte hain)
- 🏆 4 best title options
- 📝 Description searching keyword se shuru, Subscribe CTA ke saath
- 🏷️ 15–20 alag-alag search tags, total 500 character limit ke andar (count screen par dikhta hai)
- 📌 Pinned comment, 📸 Instagram caption, 👍 Facebook caption (Follow CTA ke saath)
- 📊 SEO rating % aur viral chance % (andaaz hai, guarantee nahi)
- 📋 Har section ka Copy button, pura kit copy/download (.txt)
- 🕘 Purane kits phone mein save rehte hain (History)

## 🔑 Gemini API Key kahan dalein?

1. Free key yahan se banao: https://aistudio.google.com/apikey
2. App kholo, **"Gemini API Key"** wale box mein apni key paste kar do.
3. Key sirf tumhare phone mein save hoti hai, code mein hardcode nahi hai aur kahin bheji nahi jati (sirf Google Gemini ko).
4. Key nahi daloge to bhi app basic template SEO bana degi. Key dalne se AI wala behtar SEO banta hai.

## 📤 GitHub par push kaise karein?

Repo: https://github.com/Rohitnayak90/TubeRank-Pro

### Tarika 1 — Computer se (git commands)

Project folder mein terminal khol kar ye commands chalao:

```bash
git init
git add .
git commit -m "TubeRank Pro: Capacitor Android + GitHub Actions APK build"
git branch -M main
git remote add origin https://github.com/Rohitnayak90/TubeRank-Pro.git
git push -u origin main
```

> Agar repo mein pehle se README hai aur push reject ho, to pehle `git pull origin main --allow-unrelated-histories` chalao, phir push karo.

### Tarika 2 — Phone/browser se (bina computer)

1. `tuberank-pro.zip` download karke unzip karo.
2. GitHub repo kholo → **Add file → Upload files**.
3. Unzip ki hui saari files aur folders drag karke upload karo (`.github` folder bhi — yahi APK banata hai).
4. **Commit changes** dabao.

## 📱 APK kahan milega?

1. Push hote hi GitHub Actions apne aap APK build karna shuru kar dega.
2. Repo mein **Actions** tab kholo → sabse upar wali **"Build Android APK"** run par click karo.
3. Build complete (green tick ✅) hone par neeche **Artifacts** mein **TubeRank-Pro-APK** milega — download karo, andar `app-debug.apk` hai.
4. APK phone mein install karo (phone "unknown apps" ki permission maange to allow kar do).

Har naye push par naya APK apne aap ban jayega. Manually banana ho to Actions tab → Build Android APK → **Run workflow**.

## 🛠️ Project structure

```
tuberank-pro/
├── www/
│   └── index.html                  # Puri app (HTML/CSS/JS, ek hi file)
├── capacitor.config.json           # appId: com.rohitnayak.tuberankpro
├── package.json                    # Capacitor dependencies
├── .github/workflows/build-apk.yml # Push par APK build
└── README.md
```

## ⚙️ Local par chalana ho to

```bash
npm install
npx cap add android
npx cap sync
npx cap open android
```

Web version seedha browser mein bhi chalti hai — `www/index.html` khol lo.

---
Banaya gaya Rohit Nayak ke channels ke liye: KNOW YOUR ROOT 🙏 • 3D Building Wala 🏗️ • Bejubaan Dost 🐘
