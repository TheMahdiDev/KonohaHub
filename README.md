# Konoha Hub | کونوها هاب

**The entire Naruto fan universe — packed into a single HTML file. Zero install, zero build, zero dependencies.**

**کل جهانِ فن‌های ناروتو — در یک فایل HTML. بدون نصب، بدون بیلد، بدون وابستگی.**

![Stars](https://img.shields.io/github/stars/TheMahdiDev/naruto?style=social)
![License](https://img.shields.io/github/license/TheMahdiDev/naruto?color=green)
![Repo size](https://img.shields.io/github/repo-size/TheMahdiDev/naruto)
![Made with](https://img.shields.io/badge/made%20with-HTML%20%2B%20CSS%20%2B%20JS-orange)

- **Author:** Mahdi Velayati — [t.me/TheMahdiDev](https://t.me/TheMahdiDev)
- **Repo:** [github.com/TheMahdiDev/naruto](https://github.com/TheMahdiDev/naruto)

---

## What is it? | این چیست؟

A complete, offline-capable fan experience for the Naruto universe, built with a shadcn-inspired design system, full RTL Persian typography and a dark Konoha aesthetic. Everything — data, styles, logic, sounds — lives in one file you can open with a double-click.

یک تجربه‌ی کامل و آفلاین از جهان ناروتو، با سیستم طراحی الهام‌گرفته از shadcn، تایپوگرافی فارسی راست‌به‌چپ و حس‌وحال تاریک کونوها. همه‌چیز — داده، استایل، منطق و صداها — در یک فایل است که با یک دابل‌کلیک باز می‌شود.

## What's inside | چه چیزهایی دارد

| # | Feature (EN) | توضیح (فارسی) |
|---|---|---|
| 1 | **Shinobi encyclopedia & full roster** | دانشنامه‌ی شینوبی‌ها و رستر کامل شخصیت‌ها |
| 2 | **Dojutsu lab — 14 eyes with jutsu experiences** | آزمایشگاه دوجوتسو — ۱۴ چشم با تجربه‌ی اجرای جوتسوها |
| 3 | **3D viewer — 6 rotatable voxel figures** | نمایشگر سه‌بعدی — ۶ فیکر وکسلیِ قابل چرخش |
| 4 | **Episode guide — 1,099 episodes** | اپیزود گاید — ۱٬۰۹۹ قسمت با جزئیات |
| 5 | **Ninja Academy — Kana, Kanji, Grammar, Phrases** | آکادمی نینجا — کانا، کانجی، گرامر، عبارت‌ها |
| 6 | **Japanese vocabulary with romaji + Persian pronunciation** | واژگان ژاپنی با رُماجی + تلفظ فارسی + شماره‌ی قسمت |
| 7 | **Jutsu lab + Jutsu database** | آزمایشگاه جوتسو + پایگاه‌داده‌ی جوتسوها |
| 8 | **Team builder (3-man cell)** | کلاس‌ساز — ترکیب تیم سه‌نفره |
| 9 | **Mini games & summon gacha** | بازی‌های کوچک و گاچای احضار |
| 10 | **Ninja world map & arc timeline** | نقشه‌ی جهان نینجا و خط‌زمانی آرک‌ها |
| 11 | **Progress & stats saved locally** | پیشرفت و آمار شما در localStorage ذخیره می‌شود |

## Secret codes | رمزهای مخفی

The site hides easter eggs. Try them — some change the whole theme.

سایت ایستر‌اگ دارد. امتحانشان کن — بعضی‌ها کل تم را عوض می‌کنند.

| Code / رمز | Where / کجا | Effect / اثر |
|---|---|---|
| `↑ ↑ ↓ ↓ ← → ← → B A` | keyboard / کیبورد | **Sharingan theme** / تم شارینگان |
| `dattebayo` | type with latin keyboard | Leaf blessing burst / انفجار برگِ برکت |
| `ramen` | type with latin keyboard | Ichiraku ramen delivery / ارسال رامن اِیچی‌راکی |
| `jiraiya` | type with latin keyboard | "Field research mode" / حالت تحقیق میدانی |
| Logo × 7 clicks / ۷ کلیک روی لوگو | header / هدر | Secret toast / پیام مخفی |
| `ninja status --village konoha` | terminal section / بخش ترمینال | Hidden report / گزارش مخفی |

## Quick start | اجرای سریع

```bash
git clone https://github.com/TheMahdiDev/naruto.git
cd naruto
python3 -m http.server 8080
# open http://localhost:8080
```

Or simply double-click the HTML file — no npm, no build step, no dependencies.

یا فقط فایل HTML را دابل‌کلیک کن — بدون npm، بدون بیلد، بدون وابستگی.

## Deploy on GitHub Pages | انتشار با گیت‌هاب پیجز

The app is a single file, so hosting is trivial:

1. Rename the main file to `index.html`.
2. Repo **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
3. Your site goes live at `https://themahdidev.github.io/naruto/`.

چون کل سایت یک فایل است، انتشارش فقط تغییر نام به `index.html` و فعال‌کردن Pages است.

## Tech notes | نکات فنی

- **Single-file architecture** (~400 KB): HTML + CSS + vanilla JS — portable, forkable, hackable
- **shadcn-inspired design tokens** and component patterns (cards, dialogs, toasts, tabs)
- **Full RTL layout** with Persian-first typography
- **Web Audio API** synthesized sounds (no audio files needed)
- **Canvas animations** (leaf bursts, effects)
- **localStorage** for progress, stats and secrets found

## Contributing | مشارکت

Issues and pull requests are welcome. Ideas for contributions: more characters, more vocabulary entries, more easter eggs, more mini-games.

ایسیو و پول‌ریکوئست خوش‌آمدید. ایده‌ها: شخصیت‌های بیشتر، واژگان بیشتر، ایستر‌اگ بیشتر، مینی‌گیم بیشتر.

## Author | سازنده

**Made by Mahdi Velayati | توسط مهدی ولایتی ساخته شده**

- Telegram: [t.me/TheMahdiDev](https://t.me/TheMahdiDev)
- GitHub: [TheMahdiDev](https://github.com/TheMahdiDev)

If you like this project, give it a star — it helps other fans find it.

اگر پروژه را دوست داری، یک ستاره بزن — به فن‌های دیگر هم کمک می‌کند پیدایش کنند.

## License | لایسنس

[MIT](LICENSE) — free to use, fork and remix with attribution.
