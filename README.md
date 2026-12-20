# 🐂 1 Bull 1 Cow 🐄

A modern take on the classic 19th-century code-breaking word game. Unlike casual word games that reveal the exact position of every match, **1 Bull 1 Cow** challenges you to crack the hidden word through pure logic and deduction.

👉 **[Play 1 Bull 1 Cow Live](https://1bull1cow.netlify.app)**

---

## 🎮 How to Play

**Goal:** Guess the secret word.

After each guess, you get two clues:
* **🐂 Bulls** = correct letter in the correct position
* **🐄 Cows** = correct letter in the wrong position

### Tutorial: Letter Elimination
Secret word: **`BOLT`**

1. **`CARE`** → `0 Bulls, 0 Cows` — C, A, R, and E are impossible and turn **red** on the keyboard.
2. **`POUT`** → `2 Bulls, 0 Cows` — O and T are bulls (correct letter, correct position).
3. **`BLOT`** → `2 Bulls, 2 Cows` — B and T are bulls; L and O are cows (correct letters, wrong positions).
4. **`BOLT`** → `4 Bulls` — You found it!

> **Tip:** Only a complete miss (`0 Bulls, 0 Cows`) rules letters out and shades them red. Trying words with multiple vowels early (such as `IDEA`, `LOUD`, or `AUDIO`) helps eliminate letters quickly.

### Tutorial: Duplicate Letters
Repeated letters are allowed, and a letter only counts as many times as it appears in the secret word.

Secret word: **`MOON`**
* **`MONO`** → `2 Bulls, 2 Cows` — First O is a bull, second O is a cow; N and the final O are cows (only two O's exist in the secret).
* **`MOST`** → `2 Bulls, 0 Cows` — Only one O is present in the guess, so only one is counted.
* **`MOON`** → `4 Bulls` — Both O's match and are in the correct positions.

---

## ✨ Game Modes & Features

* **vs Computer:** Guess a common English word chosen by the computer.
* **2-Player Mode:** One player sets a secret word while the other guesses, complete with custom nicknames and a live scoreboard.
* **Flexible Word Lengths:** Play with **4-letter**, **5-letter**, or **6-letter** words.
* **Optional Difficulty Toggle:** Play with repeated letters allowed or toggle **"No duplicate letters"** on.
* **Interactive Tutorial:** Step-by-step guided walkthrough built directly into the game.
* **Stats, Titles & Definitions:** Track win rate, streaks, and average guesses, unlock player titles, and look up word definitions via the Free Dictionary API.
* **Dark Mode & Zero Friction:** Clean dark/light theme support with no accounts or downloads required.

---

## 📖 Word List Sources

Word lists are based on official Scrabble dictionaries (UK/Commonwealth spellings):
* **4-letter words:** Collins Official Scrabble Words
* **5-letter words:** Collins Official Scrabble Words
* **6-letter words:** UK Scrabble Word Finder (CSW24)

*(Obscure Scrabble words are accepted as valid guesses, while the computer opponent only selects common, frequently occurring words as secret targets.)*

---

## 💬 Feedback & Updates

Found a bug or missing a word? Use the built-in **Support / Feedback** form directly inside [1 Bull 1 Cow](https://1bull1cow.netlify.app) to report an issue or suggest improvements.

---

## © Copyright Notice

© 2026 1 Bull 1 Cow. All rights reserved.  
This repository is made publicly viewable for reference and project discovery only. No permission is granted to copy, modify, redistribute, or deploy this code without explicit permission from the author.
