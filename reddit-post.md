# Reddit post: Girls RPG Cinderellife English (v0.9 beta)

Copy-paste ready. Reddit markdown only (no HTML). Screenshots are in `images/` (clean PNGs, emulator window bars cropped off).

---

## TITLE (pick one, max 300 chars)

1. **[Release] Girls RPG Cinderellife: English fan translation, v0.9 beta (3DS / Citra / Azahar)**  ← recommended
2. Girls RPG Cinderellife, the Japan-only 3DS nightlife RPG, now has a full English patch (~66,000 lines translated)
3. I translated a Japan-only 3DS game solo: Girls RPG Cinderellife is playable in English (v0.9 beta)

## WHERE TO POST

| Subreddit | Notes |
|---|---|
| r/3DS | Use the "Release" / "Translation" flair if it exists. Read the sidebar first. |
| r/translationproject | Made for exactly this. |
| Citra / Azahar emulator subs | Check the exact sub names and rules first. Mention that it runs as a mod and no game files are modified. |
| r/JRPG | Frame it as "a Japan-only game you can now play". Lead with the game, not the patch. |

Post to one place first, wait for it to settle, then cross-post. Don't link to any ROM or game dump anywhere. Most of these subs remove the post if you do.

## SCREENSHOTS

Upload the PNGs from `images/` in this order. The title screen goes first because it becomes the cover image in the feed.

| # | File | Gallery caption (Reddit allows ~180 characters) |
|---|---|---|
| 1 | `title-screen.png` | Girls RPG Cinderellife, a Japan-only 3DS game, now playable in English |
| 2 | `choose-a-topic.png` | Chatting with guests: thoughts, topic tabs, names and descriptions, all translated |
| 3 | `boutique.png` | Boutique shelf signs, item names and shop buttons redrawn in the original style |
| 4 | `furniture-shop.png` | Furniture shop menus, redrawn to match the game's notebook art |
| 5 | `food-slot.png` | Food Slot mini-game: title, dish names and prompts |

**Two ways to post. Pick one:**

- **A. Image post (recommended for r/3DS and r/JRPG).** Choose *Images & Video*, upload the 5 files in order, add the captions above and use your chosen title. Gallery posts can't hold body text, so **paste the BODY below as your first comment** and sticky it if you can. Image posts usually get far more views than text-only ones.
- **B. Text post.** Choose *Text*, switch to the **Fancy Pants** (rich text) editor and insert the images between the sections. Use the Markdown editor only if you skip inline images and put the link to the project page's gallery instead: https://no-check9467.github.io/Girls-RPG-Cinderellife-English/#screenshots

Screenshots are from the current build only, so nothing outdated is shown.

---

## BODY (paste everything below this line)

# 💄 Girls RPG Cinderellife now has an English patch

**Girls RPG Cinderellife** is a **Japan-only Nintendo 3DS game** from LEVEL-5. You become a **Neosienne** in the glittering nightlife of **Neo Ginza**: dress up, chat with your guests, collect conversation topics, and rise to the top.

It never left Japan. So I translated it. 🌸

**v0.9 beta is out now.**

👉 **[Download the patch (GitHub Releases)](https://github.com/No-Check9467/Girls-RPG-Cinderellife-English/releases/latest)**
🌐 **[Project page with install guide and more screenshots](https://no-check9467.github.io/Girls-RPG-Cinderellife-English/)**

*(Screenshots above/attached: title screen, guest chat and topics, boutique, furniture shop and the Food Slot mini-game.)*

---

## ✨ What's translated

- **All story, request and hosting dialogue**: about **66,000 lines**
- Menus, messages, items, shops, guests and topics
- **The card word puzzles**, rebuilt with English words so they still work as puzzles
- Interface text built into the game program itself (save/load, profile, gym, beauty salon, banners)
- Buttons, signs, titles and popups that are **drawn as images**, redrawn in the original style
- Staff roles in the credits

## 🈶 What stays in Japanese (on purpose)

- The title-screen logo, and the game's name and icon on the HOME Menu
- Staff names in the credits
- The autograph on the idol's photo

Money stays in **yen**. Voice clips are unchanged.

---

## 📱 Where it runs

| Platform | Works? |
|---|---|
| Citra / Azahar (PC) | ✅ |
| Citra / Azahar (Android) | ✅ |
| Real 3DS with Luma3DS | ✅ |

The download is about **18 MB**.

## 🔧 Quick install

**You need your own copy of the game** (Japanese, title ID `0004000000065900`). The patch does **not** contain the game and I can't help with getting it.

**Citra / Azahar (PC):** right-click the game → *Open Mods Location*, then copy `Citra/0004000000065900` from the zip in there. You should end up with:

```
load/mods/0004000000065900/romfs
load/mods/0004000000065900/exefs/code.ips
```

**Citra / Azahar (Android):** copy `Citra/0004000000065900` into `<emulator user folder>/load/mods/` (create `load` and `mods` if they don't exist), then **fully close and restart** the emulator.

**Real 3DS (Luma3DS):** copy the `luma` folder from the zip's `3DS-SD-card-root` folder to the **root** of your SD card. It must end up here:

```
SD:/luma/titles/0004000000065900/
```

**Not** `SD:/3ds/luma/...`. Then hold **SELECT** while powering on and turn on **Enable game patching**.

Still seeing Japanese? The folder is in the wrong place, or its name isn't exactly `0004000000065900`. Also make sure you're using a **clean, unpatched Japanese copy** and haven't combined this with another patch.

To uninstall, just delete the `0004000000065900` folder.

---

## 🐛 It's a beta, so please report problems

66,000 lines is a lot of text for one person, so I'm sure some things slipped through: a missed Japanese line, a cut-off sentence, a typo, an awkward phrase.

If you find one, please open an **[issue on GitHub](https://github.com/No-Check9467/Girls-RPG-Cinderellife-English/issues)** with **a screenshot and where it happened**. That's the fastest way for me to find and fix it. Comments here work too.

## 🙏 About the project

This is a **solo fan project**, made with Citra, Python and Git. Everything is translated directly from the original Japanese game files.

*Girls RPG Cinderellife is © LEVEL-5. This is an unofficial fan project, not affiliated with or endorsed by LEVEL-5. The patch contains no game data.*

Enjoy Neo Ginza! If you play it, I'd love to hear how far you got. 💖

---

## FIRST COMMENT (post it yourself right after submitting, then pin/sticky if you can)

**Quick FAQ**

**Do I need the game?** Yes. Bring your own Japanese copy. The patch only contains the translation.

**Is it finished?** It's a **v0.9 beta**. Everything listed above is translated, but there will be leftover typos and missed lines. Reports are very welcome.

**Will it work on my save?** *(Only answer this if you've tested it. Otherwise delete this question.)*

**Why is the logo still Japanese?** Deliberate choice: the title-screen logo, the HOME Menu name/icon, credits staff names and the idol's autograph are kept as in the original.

**Is the voice acting translated?** No. Voice clips are unchanged, so you still hear the original Japanese voices.

**Something's still in Japanese!** Check the folder name and location first (see the install section). If the install is right, open a GitHub issue with a screenshot.
