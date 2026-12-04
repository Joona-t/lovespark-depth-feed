# Depth Feed: chemistry, biology and neuroscience courses and channels (research, 2026-12-04)

Evidence for 0.8.0. Joona started a self-directed chemistry path (general chemistry, organic chemistry, some biology and neuroscience, pharmacology); these are the courses and channels from it that are on YouTube, checked against live YouTube today.

**Verdict:** 9 of 12 course candidates and 3 of 12 channel candidates are in, plus one podcast playlist. Every id below was read from YouTube today, none from memory.

## Method

- **Playlists:** YouTube's playlists tab lists only about 110 of MIT OpenCourseWare's playlists, and the global search returns re-uploads first (for example "Free Academy" for MIT 9.13, "calcium2plus" for Yale CHEM 125b). So each playlist was found with the official channel's own search tab (`yt-dlp --flat-playlist "https://www.youtube.com/@mitocw/search?query=9.13"`) and then confirmed with `yt-dlp --flat-playlist --playlist-items 1 --print "%(playlist_title)s | %(playlist_uploader)s | %(playlist_channel_id)s | %(playlist_count)s"`. Kept only when the uploader is the official channel.
- **Channels:** ids from the handle page's `<link rel="canonical">` or yt-dlp's channel search, then `https://www.youtube.com/feeds/videos.xml?channel_id=<id>`: HTTP status, feed `<title>`, newest upload, and how many of the 15 entries are long-form (judged by each entry's `<link rel="alternate">`, `watch?v=` vs `/shorts/`).
- **Rule:** a channel is added only if it is official, the feed title matches, most recent entries are long-form and on-subject, and it uploaded in the last 12 months. `lang: true` tags every upload with the given tags, so a channel that posts on many subjects is left out. A channel is also left out when sponsored or vendor uploads appear among its latest 15 (added on review, after Chemistry World).
- **TRUSTED keys:** checked against oEmbed `author_name` on one video per channel.

## Courses (`COURSES`)

| Course | Playlist id | Uploader seen | Videos | Result |
|---|---|---|---|---|
| MIT 5.111 Principles of Chemical Science, Fall 2014 | PLUl4u3cNGP63LOmB3_O0xbgZVZibxj4rb | MIT OpenCourseWare (UCEBb1b_L6zDS3xTUrIALZOw) | 35 | added (newest of the three official runs; Fall 2008 PL2902385153144A26 has 36, Fall 2005 PL97C9F1933E17AB45 also exists) |
| MIT 5.07SC Biological Chemistry I, Fall 2013 | PLUl4u3cNGP61zrSMpm1lCZoLXrQ2YmgON | MIT OpenCourseWare | 34 | added |
| MIT Digital Lab Techniques Manual | PLB208D0FA80AD438F | MIT OpenCourseWare | 17 | added (the 5.301 IAP 2004 playlist PL57499F5778AAB619 has only 5 lectures) |
| MIT 7.016 Introductory Biology, Fall 2018 | PLUl4u3cNGP63LmSVIVzy584-ZbjbJ-Y63 | MIT OpenCourseWare | 35 | added |
| MIT 9.13 The Human Brain, Spring 2019 | PLUl4u3cNGP60IKRN_pFptIBxeiMc0MCJP | MIT OpenCourseWare | 17 | added |
| MIT 5.12 Organic Chemistry I | none | n/a | n/a | rejected: the MIT OCW channel search for "5.12" and "Organic Chemistry" finds no 5.12 playlist |
| Yale CHEM 125a Freshman Organic Chemistry I (McBride) | PL3F629F73640F831D | YaleCourses (UC4EY_qnSeAP1xGsh61eOoJA) | 37 | added |
| Yale CHEM 125b Freshman Organic Chemistry II (McBride) | PLB572BA3ED0F700F1 | YaleCourses | 38 | added |
| UC Irvine Chem 51A Organic Chemistry (Nowick, Fall 2009) | PL6539BAED55972D64 | UCI Media (UCCn5xpjC-wTxv3_90vNXfDw) | 29 | added |
| UC Irvine Chem 51B | none | n/a | n/a | rejected: not on UCI Media; the UCI Open channel (UCngehmCV-65FikHYUV1_qXA, feed title "UCI Open") has no videos or playlists tab now |
| UC Irvine Chem 51C | none official | n/a | n/a | rejected: the lectures are on the lecturer's own channel ("David L Van Vranken"), not an official UCI channel |
| Stanford Human Behavioral Biology (Sapolsky) | PL848F2368C90DDC3D | Stanford (UC-EnprmCZ3OXyAoG7vjVNCA) | 25 | added |

## Channels (`FOLLOW`, `lang: true`)

| Name (feed title) | Channel id | Newest | Long/15 | Result |
|---|---|---|---|---|
| Periodic Videos | UCtESv1e7ntJaLJYKIO1FoYw | 2026-11-15 | 15/15 | added, Chemistry |
| Chemistry World (@chemistryworld, the Royal Society of Chemistry's magazine) | UCJKnK9XCx8Q2x5sDqV1S0Yw | 2026-11-25 | 15/15 | rejected as a followed channel on review: 6 of the 15 latest uploads are sponsored vendor webinars (benchtop NMR, a protein-degrader platform), which breaks signal-only. Its podcast playlist is in `COURSES` instead (42 of 46 episodes listed by yt-dlp, uploader Chemistry World). The "Chemistry in its Element" podcast is uploaded here (playlist PLOBSt4XMk5LVhy-Q56RpanlsMjLWN4bQ7, 46 episodes). A second channel with the same title (UC5C7W7_-fwh7NYoMFS07OZw) is an unrelated Arabic channel. |
| Tiny Matters (@TinyMatterspodcast; "created by the American Chemical Society") | UCpkfY3RYjumdN2ZJE3B-6LQ | 2026-12-02 | 10/15 | added, Chemistry and Biology. Also carries ACS's "Chain Reaction" drug-history series. |
| Drug Science (@DrugScience) | UCvvaTnrvOGihdlCy-yxpBiQ | 2026-11-25 | 15/15 | added, Biology (pharmacology and drug-policy podcast) |
| Royal Society of Chemistry | UCRaqrYgbZAdqCl-_tpG150Q | 2026-11-25 | 13/15 | rejected: mostly membership, author-promotion and policy videos, not chemistry teaching |
| Chemical & Engineering News (C&EN) | UCB_zuUSmh_PVkqwkaDT-thA | 2026-12-03 | 5/15 | rejected: mostly Shorts. "Stereo Chemistry" is not seen in the recent feed. |
| Reactions (ACS) | UCdJ9oJ2GUF8Vmb-G63ldGWg | 2026-10-27 | 1/15 | rejected: almost all Shorts |
| American Chemical Society | UCBNvvmhKeuZZhWCA7Yddkig | 2026-12-03 | 6/15 | rejected: mostly Shorts; the long ones are ACS150 anniversary talks |
| Science History Institute ("Distillations") | UCD8wjZhzeodnYJPprvs6u7w | 2026-11-30 | 9/15 | rejected: several subjects (history of mules, the electrical grid, long COVID, award lectures), which `lang: true` would all tag Chemistry |
| Leah4sci | UCvNn3nXnH9YEtHEymb7MX6A | 2026-11-29 | 2/15 | rejected: the rest are Shorts |
| Leah4sci MCAT | UC-bpCCPINPDHqBZXymG96Rw | 2026-10-26 | 2/15 | rejected: the rest are Shorts |

## TRUSTED keys (oEmbed `author_name`)

YaleCourses, UCI Media, Stanford (added with no tags, like MIT OpenCourseWare, because they post on many subjects), Chemistry World (Chemistry), Tiny Matters (Chemistry, Biology), Drug Science (Biology). Periodic Videos and MIT OpenCourseWare were already there. With today's data they add no HN-ranked videos.

## Build

1,079 → 1,428 videos after the Chemistry World swap (channel out, podcast playlist in); every new course and channel printed a non-zero count. Chemistry chip 13 → 270, Biology 14 → 150.
