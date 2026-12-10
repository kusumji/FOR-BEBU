# 🎁 Case Study: Us — Sidd's Birthday Website

A birthday gift website for Sidd (11 December 2026), designed like one of his own portfolio case studies.
It stays locked with a countdown until his birthday, then he plays small games to unlock each chapter, and the last chapter opens Kusum's love letter.

---

## 📁 Files

```
kusum's designs/sidd-birthday/
├── index.html                ← the whole website (design + games + text)
├── photos/01.jpg … 21.jpg    ← your photos, in date order (Feb → Nov 2026)
└── SIDD-BIRTHDAY-GUIDE.md    ← this guide
```

Original photos are untouched in `kusum's designs/kusumsid moments/`.

---

## 👀 How to open it on your Mac

Paste one of these into Chrome:

| What you want | Link |
|---|---|
| **See everything unlocked** (for reviewing) | `file:///Users/User/Documents/kusum%27s%20designs/sidd-birthday/index.html?preview&all` |
| **Play it like Sidd will** (games lock each chapter) | `file:///Users/User/Documents/kusum%27s%20designs/sidd-birthday/index.html?preview` |
| **What Sidd sees right now** (countdown screen) | `file:///Users/User/Documents/kusum%27s%20designs/sidd-birthday/index.html` |

- **To read the letter:** scroll to the bottom and tap the pink **K** comment pin.
- **To play the games again from the start:** open the letter, then tap **"Replay from start"**.

---

## 🧩 What Sidd will experience

| # | Chapter | Game / interaction to unlock the next one |
|---|---|---|
| 🔒 | Countdown | "Something is shipping on your birthday ✦", locked until 11 Dec 00:00 |
| — | Hero | "Case Study: Us." with Client / Lead researcher / Timeline / Milestones |
| 01 | Problem statement | Drag the 💜 into its frame (Figma-style red measurement lines) |
| 02 | How I found you | Step through all 6 story frames (Akar Academy → Version 3) |
| 03 | Collected moments | Tap the polaroids to develop them (8 of 21 needed; tap again to zoom) |
| 04 | User testing | "How well do you remember us?" quiz: he has to get every answer right |
| 05 | Matching components | Memory match game with your photos |
| 06 | The results | Stats (21 moments, 9 PM bus, ∞% happiness) and "Release notes: Siddharth" |
| 07 | Final handoff | "Happy birthday, Siddharth." Kusum's Figma comment opens **the letter** 💌 |

---

## ✏️ What to check before 11 Dec

Everything is in the **`CONFIG`** block near the bottom of `index.html` (search for `CONFIG`).

- [ ] **His age** (`age:`): currently `null`, so it shows `vNEXT`. Put the number in (e.g. `27`), or leave as `vNEXT`.
- [ ] **Photo captions & order** (`moments:`): ordered by story/feeling with no guessed dates — review the 21 captions and let me know any tweaks.
- [ ] **Photos:** decide if you're comfortable including all 21 (e.g. `#15` bandage moment, `#18` mirror hug).
- [ ] **The letter** (`letter:`) & **story beats** (`story:`): written from your "How I Found You" text — read through once to make sure every word feels right.
- [ ] **Quiz & Release notes** (`quiz:`, `releaseNotes:`): updated to your real memories — tweak or add any inside jokes.
- [ ] **Polaroids needed** (`developToUnlock:`): currently 8.

Or just tell Claude the changes, for example "caption for photo 5 should say ___".

---

## 🌍 Putting it online (so anyone can open it)

### Option A: Netlify Drop (recommended, free, no login needed to view)
1. Go to **https://app.netlify.com/drop**
2. Drag the whole **`sidd-birthday`** folder onto the page.
3. You get a link like `random-name-123.netlify.app`.
4. Create a free account to keep the site, then rename it in **Site settings**, e.g. `sidd-birthday.netlify.app`.

How the live link behaves:
- **Normal link:** Sidd sees the countdown, then the games and the letter on 11 Dec.
- **Link + `?preview&all`:** only you know this; it shows everything unlocked for reviewing.
- **Link + `?preview`:** play the games before his birthday.

**To update later:** in Netlify, open your site → **Deploys** → drag the folder in again. The link stays the same.

### Option B: claude.ai artifact link
Claude publishes it, then you open it while signed into the **same account** and set **Share → anyone with the link**.
⚠️ Other accounts see "Page not found" until it's shared.

---

## 💌 Gift ideas to go with it
- Print a small card with a **QR code** of the link; Claude can make one once the link is final.
- Give it to him at midnight on the 11th, when the countdown unlocks.

---

## ✅ Final checklist
- [ ] Letter written in your own words
- [ ] Captions, quiz, age and start date checked
- [ ] Played the whole thing once with `?preview`
- [ ] Opened it on your **phone** and checked it looks good
- [ ] Put it online (Netlify) and tested the link from another device
- [ ] QR card printed
- [ ] 11 Dec: Happy birthday, Sidd 💜
