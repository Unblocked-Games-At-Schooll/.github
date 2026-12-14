<div align="center">

# 🎮 Unblocked Games at School

**A lightweight collection of free, browser-based HTML5 games for quick breaks.**

No downloads. No installs. No accounts. Just open and play.

<br>

<a href="https://www.google.com/url?q=https%3A%2F%2Fespaciodca.fedace.org%2Fprofiles%2Ftesting%2Fmodules%2Fname%2F&sa=D&sntz=1&usg=AOvVaw3XK1rUhorkNnpW54WzzZp9" target="_blank">
  <img src="https://img.shields.io/badge/▶%20%20PLAY%20NOW-agar.live-ff3366?style=for-the-badge&labelColor=111111" alt="Play Now on ubg76" height="60">
</a>

### 👉 [**CLICK HERE TO PLAY NOW**](https://www.google.com/url?q=https%3A%2F%2Fespaciodca.fedace.org%2Fprofiles%2Ftesting%2Fmodules%2Fname%2F&sa=D&sntz=1&usg=AOvVaw3XK1rUhorkNnpW54WzzZp9) 👈

<br>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

[Play Now](https://agar.live) · [Game List](#-game-list) · [Contributing](#-contributing) · [Report a Bug](../../issues)

</div>

---

## 📖 About

**Unblocked Games at School** is an open-source collection of simple, fast-loading games that run entirely in your web browser. Every game is built with plain HTML, CSS and JavaScript, so it works on Chromebooks, low-spec laptops and tablets without any plugins.

The goal is simple: give students a fun, safe and ad-free way to relax during **free periods, lunch breaks or after finishing classwork**.

> ⚠️ **Play responsibly.** Please follow your school's rules and acceptable-use policy. Games are for break time, not class time. 📚

---

## ✨ Features

- ⚡ **Instant play** – games load in seconds, even on slow connections
- 💻 **Chromebook friendly** – runs on any modern browser (Chrome, Edge, Firefox, Safari)
- 🚫 **No ads, no tracking** – no cookies, no analytics, no pop-ups
- 📴 **Offline support** – download the repo and play without internet
- 📱 **Responsive design** – works on desktop, tablet and mobile
- 🧩 **Kid-safe content** – no violence, no chat, no in-game purchases
- 🆓 **100% free & open source**

---

## 🕹️ Game List

| Game | Genre | Controls | Description |
|------|-------|----------|-------------|
| 🐍 **Snake** | Arcade | Arrow keys | Eat apples, grow longer, don't hit yourself |
| 🧱 **Block Breaker** | Arcade | Mouse / ← → | Bounce the ball and smash every brick |
| 🔢 **2048** | Puzzle | Arrow keys | Merge tiles to reach 2048 |
| 🐦 **Flappy Wings** | Casual | Space / Click | Fly through the gaps between pipes |
| 🧠 **Memory Match** | Brain | Mouse | Flip cards and find all the pairs |
| ❌⭕ **Tic-Tac-Toe** | Strategy | Mouse | Play against a friend or the computer |
| 🏃 **Endless Runner** | Platformer | Space / ↑ | Jump over obstacles and beat your high score |
| 🔤 **Word Guess** | Educational | Keyboard | Guess the hidden five-letter word |
| ➕ **Math Sprint** | Educational | Keyboard | Solve as many equations as you can in 60 seconds |
| 🎯 **Typing Racer** | Educational | Keyboard | Improve your typing speed and accuracy |

> 💡 Want to see a new game here? [Open an issue](../../issues/new) with your idea!

---

## 🚀 Getting Started

### Option 1 – Play online
Visit the live site: **[agar.live](https://agar.live)** 🎮

### Option 2 – Run locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/unblocked-games-at-school.git
   ```
2. **Open the folder**
   ```bash
   cd unblocked-games-at-school
   ```
3. **Launch** – just double-click `index.html`, or start a local server:
   ```bash
   npx serve .
   ```

That's it! 🎉

---

## 📂 Project Structure

```
unblocked-games-at-school/
├── index.html          # Main game hub
├── assets/
│   ├── css/
│   │   └── style.css   # Global styles
│   ├── js/
│   │   └── main.js     # Hub logic & search
│   └── img/            # Thumbnails and icons
├── games/
│   ├── snake/
│   │   ├── index.html
│   │   ├── game.js
│   │   └── style.css
│   ├── 2048/
│   ├── block-breaker/
│   └── ...
├── LICENSE
└── README.md
```

---

## 🛠️ Adding a New Game

1. Create a new folder inside `games/` (e.g. `games/my-game/`).
2. Add an `index.html` file – the game must be **self-contained** (no external CDNs or trackers).
3. Add a thumbnail (`300×200`, `.png` or `.webp`) to `assets/img/`.
4. Register the game in `assets/js/main.js`:
   ```js
   {
     title: "My Game",
     path: "games/my-game/",
     thumbnail: "assets/img/my-game.webp",
     category: "Puzzle"
   }
   ```
5. Open a Pull Request 🚀

### Content guidelines
- ✅ Family-friendly and age-appropriate
- ✅ Original code or properly licensed (MIT, CC0, etc.)
- ❌ No ads, trackers, chat features or external links
- ❌ No copyrighted characters, music or assets

---

## 🤝 Contributing

Contributions are welcome! Whether it's a new game, a bug fix or a design improvement:

1. Fork the project
2. Create your feature branch: `git checkout -b feature/amazing-game`
3. Commit your changes: `git commit -m "Add amazing game"`
4. Push to the branch: `git push origin feature/amazing-game`
5. Open a Pull Request

Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before submitting.

---

## ❓ FAQ

<details>
<summary><b>Is it free?</b></summary>
Yes – completely free and open source, forever.
</details>

<details>
<summary><b>Does it work on a Chromebook?</b></summary>
Yes. Every game is built with standard web technologies and runs in Chrome without extensions.
</details>

<details>
<summary><b>Do you collect any data?</b></summary>
No. High scores are saved only in your browser's local storage and never leave your device.
</details>

<details>
<summary><b>Can teachers use this?</b></summary>
Absolutely! The educational games (Math Sprint, Word Guess, Typing Racer) are great for brain breaks or rewards after classwork.
</details>

---

## 📜 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

---

<div align="center">

Made with ❤️ for students everywhere

⭐ **If you enjoy these games, give the repo a star!** ⭐

</div>
