🦊 BrainGeek
​BrainGeek is a kid-friendly, zero-backend Progressive Web App (PWA) designed to make math and spelling practice fun. Kids earn gold coins by mastering multiplication tables and spelling words, then spend them in the built-in Fox Arcade on quick, tap-friendly mini-games.
​
Created and maintained by sunilkramesh.

​✨ Features
​MathGeek (Times Sprint & Math Mix)
​Covers multiplication tables 2 through 12 (×2 to ×12, 121 randomized questions) in Times Sprint plus mixed + − × ÷ practice in Math Mix.
​Customizable per-question timer (3s, 5s, 8s, 10s) and selectable progress buddies (🐱, 🐯, 🦅, 🦊, 🐶).
​Tracks most-missed facts and recent quiz history locally on the device.
​SpellWiz (Magic Spelling)
​No timer—kids can tap the magic wand as many times as needed.
​Real dictionary definitions and US-English (en-US) text-to-speech pronunciation.
​Filter by word length (4, 5, 6, or Any) and difficulty (Beginner, Medium, Expert).
​Smart non-repeating word tracking both within the current session and across sessions.

​🪙 Gold Coin Economy
​MathGeek: +1 coin per right answer in Times Sprint (+25 finish bonus) and +1 / +2 / +5 coins in Math Mix.
​SpellWiz: +2 coins (Beginner), +5 coins (Medium), and +10 coins (Expert) per right word.
​
🎮 Fox Arcade (Mini-Games)
​Mystery Chest (15 coins): Pick 1 of 3 chests for a surprise coin reward.
​Catch the Fox (20 coins): 20-second reflex game—tap 🦊, dodge ☁️, and beat your high score.
​Dino Dash (25 coins): Endless tap/Space jumper where 🦖 hops over 🌵 and 🪨 obstacles.
​
📱 PWA & Offline Ready
​Installable on Android and iOS home screens with standalone app styling.
​Built-in daily nudge banner on the hub screen to encourage streaks.
​Automatic background update checks with a non-intrusive "New version ready! [Refresh]" banner so ongoing quizzes are never interrupted.
​One-tap Share snapshot image at the end of any quiz to save or text a PNG summary card.

​🔒 Privacy
​BrainGeek runs completely in the browser with no backend server, no accounts, and no ads. All quiz history, seen words, coin balances, and high scores are stored locally on the device using localStorage.
​
📂 Project Structure
​index.html — Complete single-file app (UI, styles, math/spelling engines, Fox Arcade, and update banner).
​sw.js — Service worker for offline caching and background updates.
​manifest.json — PWA metadata and icon definitions.
​icon-192.png & icon-512.png — Home screen and splash icons.
​fox-hero.png — Hub screen mascot artwork.

​👨‍💻 Author
sunilkramesh — GitHub
