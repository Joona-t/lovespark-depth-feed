# Depth Feed

A personal YouTube feed made from the videos Hacker News keeps recommending, built to stop your attention getting hijacked. It's the same idea as Karpathy's HackerTube, rebuilt from public data.

- **Fixed daily picks.** You get 6 videos a day, and they don't change when you reload. Getting a different 6 takes a deliberate click.
- **Mid-video thumbnails.** Each thumbnail is YouTube's auto-generated middle frame (`hq2.jpg`), not the creator's A/B-tested one.
- **No YouTube sidebar.** Videos play in-page through `youtube-nocookie.com` with `rel=0`, so there's no autoplay chain or recommendation rail.
- **"Why" before "what".** Each card shows how many HN people linked the video, over how many years, and a real HN comment about it.
- **Signal only.** Topics: AI, LLMs, Math, Physics, Chemistry, Biology, Computer Science, Robotics, History. News and mainstream-media channels (CNN, BBC News, Bloomberg, late-night shows and so on) and drama/hype titles ("destroying", "shocking", "bubble", politics, stocks) are dropped at build time. Lectures, courses, explainers and teaching channels (3Blue1Brown, Karpathy, PBS Space Time, NileRed, Journey to the Microcosmos and others) are the only ones kept (anything else, like comedy or news clips, is dropped), and only videos HN first linked in 2022 or later (`MIN_YEAR`). All of these lists are in `scripts/build.mjs`: edit them, then rebuild.
- **Following.** The latest uploads (no Shorts) from channels you pick, here Moonshots with Peter Diamandis, Julia Turc, Theo (t3.gg), CS50, and Stanford Online and MIT OpenCourseWare (on-topic uploads only), come from YouTube's public RSS feed and sit under their own chip. Edit `FOLLOW` in `scripts/build.mjs`.
- **University courses.** Full official lecture playlists (Harvard CS50x and CS50 AI; MIT 6.S191, 18.06, 18.065, 6.041, 6.006, 6.034, 8.04, 18.S191; Stanford CS336, CS229, CME295, CS221, CS230, CS231N, CS224R, CS25; chemistry, biology and neuroscience: MIT 5.111, 5.07SC, the Digital Lab Techniques Manual, 7.016, 9.13, Yale CHEM 125a and 125b, UC Irvine Chem 51A, Stanford Human Behavioral Biology), listed at build time with [yt-dlp](https://github.com/yt-dlp/yt-dlp). Without yt-dlp the build skips them. Edit `COURSES` in `scripts/build.mjs`.
- **History.** A History chip with Fall of Civilizations, Historia Civilis, toldinstone and Extra History, plus history videos HN recommends.
- **Chemistry and pharmacology channels.** The latest uploads from Periodic Videos and Tiny Matters (the American Chemical Society's podcast) sit under the Chemistry chip, and the Drug Science podcast under Biology. Like History, they stay out of Following. The Royal Society of Chemistry's "Chemistry in its Element" podcast is listed in full as a playlist.
- **Languages.** Japanese, Mandarin and Korean chips with the latest uploads from learning channels (Japanese Ammo with Misa, Nihongo con Teppei, Mandarin Corner, Grace Mandarin Chinese, Mandarin Blueprint, Talk To Me In Korean, Korean Unnie, Go! Billy Korean), from the same RSS feed. They're in `FOLLOW` too, marked `lang: true`.
- **Themes.** Holo Mochi by default, plus Seoul Y2K, Gingham Sticker, Neon Usagi, Light, Dark and Match my device. `node scripts/verify-themes.mjs` checks every theme's text contrast (WCAG AA).
- **Learns locally.** Watching or saving a video nudges its topics up, and "Not for me" nudges them down. Everything lives in your browser's localStorage: no accounts, no data leaves your machine.

## Run

```
node scripts/serve.mjs
```
Then open http://localhost:8737. You need the local server because YouTube embeds won't play from `file://`.

## Rebuild the data

```
node scripts/fetch-hn.mjs   # crawl HN Algolia API -> data/*.jsonl (delete these files to re-crawl)
node scripts/build.mjs      # rank, check videos still exist via YouTube oEmbed, bake site/index.html
```
Neither step needs an API key. The ranking is in `scripts/build.mjs`: distinct HN commenters who linked the video, plus 2 × the number of extra years it kept coming up, plus 2 × ln(1 + story points).

## Credits

The idea, and the approach of mining HN for the videos it keeps recommending, come from [Andrej Karpathy](https://x.com/karpathy) and his [HackerTube](https://hackertube.org) weekend hack. This is an independent rebuild from public HN data, not his code or dataset. Thanks also to [Hacker News](https://news.ycombinator.com) commenters, whose links and words make up the feed, and to the [HN Algolia API](https://hn.algolia.com/api).

MIT licensed.
