## Version 4.9.1
Two new elapsed-day stories (14 and 15 chapters), Christmas 2026 (7 chapters, Japan dates), optional story choices, author-aware feed selection and 27 delayed replies. Existing IDs and storage keys are retained.

# 🐦 Chirp English

**English** | [日本語](README-ja.md)

*A fictional social feed for relaxed English reading practice.*

## About

Chirp English is a free-to-use, personal English-learning web app. Read short posts, replies, fictional local news, and continuing stories from imaginary residents. It is a simulation, **not a real social network**: all accounts, conversations, places, businesses, weather, and events are fictional. Replies are prewritten or simulated locally, not generated in real time by an AI. There are no real users messaging you.

## Features

- Easy and Normal reading modes, with Japanese translations on demand.
- Resident profiles, prewritten reply threads, DMs, story chapters, fictional news, weather, events, and time-of-day posts.
- Your own selectable posts with simulated replies, including an additional reply around one hour after newly created eligible posts.
- Reading history, Continue reading, bookmarks, and saved reading progress.
- My Posts accordion, initially closed, showing three posts at a time.
- Little English Lab with direct vocabulary links from matching post/reply words ([Open the lab](lab.html)).
- Grammar Basics: 18 Japanese lessons with colored grammar chunks ([Open Grammar Basics](grammar.html)).
- Fictional shop directions, dinner roulette, and categorized avatar choices.
- Custom player name, emoji avatar, avatar background, seven Flower Themes, and text-size settings.
- Feed batch-size setting (3–7, default 4) and optional Japanese translations in selectable-post menus.
- Local save export/import; posts, story content, and other authored data are delivered in JSON files.

## Using and updating

Chirp English is a static website intended for GitHub Pages or another static host; a Node.js server is not required to run it. Upload **all 17 files** from the Ver.4.9.1 ZIP together, preserving filenames and relative paths. [Japanese guide](guide.html) is available in the app, with a one-time guide prompt for new users.

Before replacing files, use **Settings → Export save data** to back up your progress. If necessary, restore it with **Import save data**. Reading history, selected posts, profile choices, and other preferences are stored in the browser's localStorage using the existing key `chirp-english-v3`. Clearing site data or changing browsers/devices can lose locally stored progress. Existing exported saves and post/reply IDs are designed to remain compatible. Browser caching or GitHub Pages publishing delays may mean that changes do not appear immediately.

## Version history

### Ver.4.8.4 — Content polish (2026-11-08)

- Removed the duplicate “I’m hungry!” option from new post choices; existing saved posts remain untouched.
- Spread six local-guide posts across the timeline and gave each a context-specific resident reply.
- Added “my hair had its own plans” to English Lab as a humorous personification.
- Like and relationship features remain planned, not included in this release.

### Ver.4.8.4 — Conversation and Lab fixes (2026-11-03)

- Corrected six mismatched replies in the conversation dataset while preserving post and reply IDs.
- Adjusted English Lab anchor scrolling to account for the sticky filter header.
- Added the idiom “half the battle” from an existing reply to the Lab.
- Clarified the Japanese documentation for the dinner roulette.

### Ver.4.8 — Learning, local guides, and dinner roulette (2026-11-02)

- **Tap vocabulary** in a post or reply to jump directly to an existing Little English Lab explanation when its English term matches. Text styling remains unobtrusive; unmatched words stay plain.
- **Grammar Basics** (`grammar.html`, `grammar.json`): 18 short Japanese lessons with color-coded subject, verb, object/complement, and time/place chunks. Includes long subjects, relative clauses, and gerunds. Grammar coloring is limited to the teaching page, not feed posts.
- **Fictional local shop guides**: six new direction posts in both Normal and Easy, with consistent station/street/landmark references in `locations.json`. All places and directions are imaginary.
- **Hidden dinner roulette**: choose “What should I eat?” in the post composer to receive three saved meal suggestions from two random residents plus Rosie Pan. Includes Japanese, Asian, Western dishes and 26 rotating Rosie’s Kitchen specials; it sends no real notification.
- **Categorized avatar picker**: Animals, Fruit, Food, Nature, Music, Sports, Things; existing icon selections and background colors remain stored. Emoji designs and support may vary by device.
- **Unread reply repair**: when a reply in My Posts actually becomes visible, it is marked read and the unread badge updates. Read status persists after reopening. Off-screen replies remain unread.
- Compatibility: prior saved post/reply IDs and the existing `chirp-english-v3` browser save key are retained. Existing Normal/Easy posts are not deleted or reordered. Current archive totals are **606 Normal** and **406 Easy**.
- Static hosting only: **17 files** must be uploaded together; no Node.js runtime or online AI is required. Security checks do not guarantee absolute safety, and real-device Safari/Android testing remains necessary.

### Ver.4.7.3 · Small usability and character fixes (2026-10-31)

- My Posts: opening or closing the accordion aligns the page with its heading instead of jumping toward the bottom of the feed. The newest three posts still appear first.
- Avatar picker: six retired icons (🦦 🦝 🪼 🪁 🧩 🍂) are no longer offered as new choices. Existing saved selections remain valid and unchanged.
- Post-choice menu: all 71 mood/activity choices and the three first-post choices have a leading emoji for easier scanning. The emoji is decorative in the selection menu only; it is **not** appended to the published post text.
- Bookish Fox: profile now mentions being a beginner saxophonist, and the Easy-mode claim “I can play jazz.” has been replaced with a beginner-appropriate practice sentence. Post ID `e053` is unchanged.
- Compatibility: existing post/reply IDs, saves and reading history remain supported. No additional services or dependencies.


### Ver.4.7.2 — My Posts and profile usability (2026-10-29)

- My Posts starts **closed** on launch and sorts by **original post time, newest first**. New replies do not reorder posts.
- Your posts and replies show approximate elapsed-time labels (for example, `just now`, `2h ago`, or `1d ago`) when actual timestamps are available; exact clock times are not shown.
- Tap either a resident's name **or avatar** to view the resident's profile. Your own avatar opens profile settings.
- Corrected two Wise Owl posts about performing/reeds to match the character's role as a music listener.
- The existing save-data key and post/reply IDs are preserved.

### Ver.4.7.1 — Maintenance and reading comfort

- My Posts initially displays **three** entries, with three more per load. Unread-reply indicators are saved after the relevant visible replies have been viewed for approximately 1.4 seconds.
- Feed batch limits now include returning reply threads, stories, and local-life items; already visible posts are not removed when the batch setting changes.
- Added Japanese meanings to all selectable post options and a separate Settings toggle for showing or hiding those meanings (default: shown).
- Newly created eligible selectable posts receive one additional simulated reply around one hour later, including on a later visit; there are no push notifications. Older saved posts do not gain these extra replies.
- Replaced six new avatar choices with 🐿️ 🧁 🍮 🎀 💎 🎵 while preserving previously chosen icons.
- Fixed a new-story badge incorrectly labeled “LOCAL LIFE”; incorporated corrected Normal, Easy, and story reply data.
- Added basic JSON data validation, including schema/ID/length checks. This does not guarantee protection against every attack.
- Kept the existing save-data key and IDs; backing up before upgrading remains recommended.

### Ver.4.7 — Living world and English Lab

- Expanded authored archive posts to **600 Normal** and **400 Easy**.
- Added Gemma Stone (Frosthill) and Sunny Bloom (Sunvale), the Missing Bell mystery, and Gemma's mineral-collecting story.
- Expanded selectable activity/feeling posts and avatar options.
- Introduced the separate searchable [Little English Lab](lab.html) (using `lab.html` and `lab.json`).
- Improved repeat prevention for local-life posts and added fictional city time-zone metadata; Bellwindport follows Japan time.
- Introduced the Japanese README, first-visit guide prompt, translation sizing improvements, and timestamped save-export filenames.

### Ver.4.6 series — Reading progress, Stories, and town events

- Introduced My Posts, Reading history, Continue reading, staged replies, and more consistent unread/new-reply indicators.
- Added Bellwindport Harbor Festival, story progress tools, and standalone Little English Lab lessons within the feed.
- Refined Feed batches, navigation, translation sizing, and reply visibility; changed Bellport to Bellwindport and Cloverfield to Cloverstonemill.
- Improved DM timing, character voices, and restored archival post data where necessary.

### Ver.4.5 and earlier — World building and customization

- Added Flower Themes, avatar customization, the floating Post button, the Japanese guide, and Eastmere's neighborhoods.
- Expanded the fictional world with Rosie's Kitchen, the Eastmere journey, music scenes, news, events, and resident accounts.
- Earlier updates improved layouts, bookmarks, reading, story navigation, and locally saved choices.

## Privacy and safety

Chirp English does not require an account or operate its own server-side user-profile database. Your progress and selected posts are stored locally in your browser. The app is not a live messaging service and does not send real-world push notifications. GitHub Pages or another hosting provider may handle ordinary website access logs. Back up your save before upgrading; local data can disappear if browser or website data is erased. Fictional news, weather, transport information, and locations must **not** be used as real-world information. Basic data validation does not mean the app has undergone a comprehensive security audit.

## Creator and usage

**Created by:** Komugi Midorino (緑野こむぎ)  
**Development assistance:** ChatGPT (OpenAI)

© 2026 Komugi Midorino

Chirp English is free to use for personal English learning, and sharing its website URL is welcome. **No open-source license is granted.** Unauthorized republication or redistribution of source code or authored content, and publication of modified copies, are generally not permitted, except where allowed by applicable law or GitHub's terms. Third-party rights belong to their respective owners. This notice does not claim exclusive copyright in every AI-generated element.

Any resemblance to real people, places, or organizations does not imply affiliation. Chirp English is not affiliated with, endorsed by, or an official product of OpenAI or any real social media platform.

### Ver.4.8.4: Likes and friendships

Like residents’ posts and replies. Friendship scores are private; existing conversation activity and likes can unlock new DMs. Residents gradually like your own choice posts; tap the count to see their names. Likes on food-roulette suggestions count double and prompt a thank-you reply. The English Lab now explains “wearing out.”

Some specific post likes can unlock a related DM.


## Version 4.8.4
- Added daily conversations for underrepresented characters in Normal and Easy feeds.
- Aligned Translate and Like buttons in replies to your own posts.

### 4.9.1
Revised 97 contextual replies in Normal and Easy. New story arcs take priority in the feed; viewed story cards advance on Load more. Old unread story replies remain accessible in Stories rather than resurfacing as new.
