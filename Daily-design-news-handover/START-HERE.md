# Daily design news: handover

This is my own product, moved from another Claude account. Please set it up again here, then continue building it.

## About me and how I like to work
- I'm a UI/UX designer. I don't code, so please do the technical parts and explain steps in plain words.
- Warm, plain replies. No emojis. At most one question per reply.
- If you're unsure what I want, ask before building. Otherwise go ahead and tell me your assumptions.
- Show me designs on the design canvas. After design work, tell me what you checked in a test browser.

## What the product is
A daily design magazine for the phone, ready by 9 am India time. It covers UI/UX, design tools and AI, branding, and design around the world. Every story says how to use it in everyday work, and each issue ends with 5 small activities. I want it as a real home screen widget on my Android phone, and on my design friends' phones too.

## Decisions so far
- It must feel like a design magazine that is very interesting to read: a cover, a cover story, changing layouts, a number, a quick question and a word of the day.
- Light, soft colours only. Bright colours were too much for me.
- I asked for photos. News photos could not be loaded, so every story has its own illustrated cover instead.
- Fonts: Bodoni Moda (headlines), Newsreader (reading text), Figtree (small labels).
- Android first. I haven't said yet whether any friends use iPhones.

## Files
- `magazine/index.html`: the finished page. Keep its look.
- `magazine/edition-2026-12-29.json`: Issue 1.
- `magazine/art-2026-12-29.json`: the 17 covers of Issue 1.
- `morning-task.md`: the instructions for the daily task.

## Step 1: set the magazine up here
1. Create an artifact titled "Daily design news" from `magazine/index.html`, with the `db` and `user` capabilities, both with empty settings.
2. Save `edition-2026-12-29.json` to its database at `editions/2026-12-29`, and `art-2026-12-29.json` at `art/2026-12-29`.
3. Create a daily scheduled task from `morning-task.md`, after replacing `[PAGE LINK]` and `[PAGE SLUG]` with the new page's. Time: 7:43 am, Asia/Kolkata. Phone notification on.
4. Check that the page opens with Issue 1, then give me the new link.

Activity ticks are private to each reader. Issue numbers count days from 29 December 2026, which is Issue 1.

## Step 2: build the product
1. **Widget design** on the canvas: small, medium and large, in the magazine's style. Show the new cover picture, the main headline and a few teaser lines. Include loading, no internet and "today's issue isn't here yet" states.
2. **Public website** on GitHub Pages, so friends can read without a Claude account. The morning task must also post each issue there. A widget can't read issues from inside Claude, so it needs this public copy.
3. **Android app** with the widget. Tapping it opens the full magazine. Build the installable file with GitHub Actions, and give me simple install steps.

GitHub username: Bhargavi-Vishwakarma-sn. Planned repository: `daily-design-news` (public). Check that GitHub is connected and the repository exists before you start on part 2.

## Before it goes public
- Say clearly on the page that the magazine is written by AI, and have a person skim each issue for mistakes.
- Keep stories as short summaries in our own words, always linked to the original. No publishers' photos without permission.
- The morning task had never run by itself when this was written. Check that its first run works.
