# Weekly drafting routine (for Claude)

A scheduled Claude task runs this every **Saturday 11:00 IST**. Harsh reviews and merges the
resulting PR over the weekend; posts go out Monday–Sunday.

## 1. Gather context (read, don't skim)
The facts about Harsh and his apps live in the **private** repo `HarshJaiswal497/content-engine-private`
(never copy its files into this public repo, never quote private details such as project IDs, repo
names, paths or devices in posts).
1. Private repo: `brand/founder.md`, `brand/apps/*.md` (fact sheets — what's shareable and what's off-limits)
   and `brand/apps/*-story.md` (full story bibles; skip anything marked [UNSURE] or [IDEA]).
   Also the private repo's `notes/weekly.md`: Harsh's notes on what happened this week. **Notes are the backbone (the facts), not the content, so drafting never stops for lack of new notes.** New items go into `notes/coverage.md` as UNUSED and lead the week; with no new section, fill the week from UNUSED and PARTIAL rows and say in the report that no new notes came. **This week's news leads:** anything he lists there as new (shipped, fixed, decided, learned) should anchor the build-in-public and feature-spotlight posts of the coming week, ahead of older story-bible material. Use the story bibles to fill the remaining slots and to give background. Notes are facts, but anything marked [UNSURE]/[IDEA] or "don't share" is still off-limits.
   Also `notes/coverage.md` (private repo): the tracker of every angle already used or still unused. See section 5.
2. This repo: `brand/voice.md`, `brand/pillars.md`, `brand/calendar.yml`, `brand/handles.yml`.
3. `inbox/` (public) — screenshots and screen recordings. Everything new since last week is fair game; new screen recordings should become
   faceless Reels/Shorts (`video.kind: recording`).
4. `published/log.jsonl` and the last 2–3 folders in `queue/` — don't repeat a hook, topic or
   format that ran in the last 3 weeks.
5. If the Slipnote / Setalytix repos are attached, skim commits since last week for
   build-in-public material. Only use what the commits actually show.

## 2. Plan the week
Next Monday → Sunday. One post per platform per day at the slot times in `calendar.yml`
(skip days listed as excluded). Balance pillars per `pillars.md`. Per week aim for:
- LinkedIn: 3 text, 3 carousel, 1 image or video.
- Instagram: **a Reel every day (7)** in `instagram-reel.yml` at the `instagram_reel` slot, plus 4
  carousels in `instagram.yml` at the `instagram` slot (so four days have two Instagram posts, three
  days have only the Reel). Of the 7 Reels, 2–3 are talking-head and the rest faceless. Instagram
  posts get few views, so Reels are the growth lever.
- YouTube: 7 Shorts, one per day. Reuse the day's Reel: `video.kind: same_as` with
  `video.post: instagram-reel`.
- Every slide video gets a voiceover: give each slide a `say:` line (one or two short spoken
  sentences, first person as Harsh, conversational, numbers written as words, no hashtags or
  emoji). Line one is the hook. Write the lines so the talk flows into the next scene: end a line on a comma or a connecting
  word ("and", "so", "then") when the next line continues the thought, vary the length of the lines, and use at most one
  question per video. The pictures change while the voice is still finishing, so lines that each end like a full stop sound robotic. The last line is a platform-neutral CTA ("try it free at
  app.setalytix.in" / "the waitlist link is on my profile"), never "link in description" or
  "link in bio", because Reels reuse the Short. Set `video.tone`: upbeat (Setalytix tips),
  story (Slipnote build moments) or calm. Same rules as captions: no pricing, legal or competitors.

### Phone screens in faceless Reels
`brand/screens.yml` lists the real app screens you can show (files in `assets/screens/<app>/`). On a middle slide of a
`video.kind: slides` post, add `screen: <name>` and the slide becomes a phone scene: the phone rises in with a tilt, then the
camera zooms to the part that matters.
- `focus: <region>` (a region named in the catalog, or a box `{x, y, w, h}` as fractions of the screen) sets where it zooms and draws a ring.
- `label: <up to four words>` adds a small pill pointing at the ring. Skip the `body` on those slides (the picture says it).
- Use 2-3 phone slides per Reel, only when a screen shows exactly what the voice line says. Other slides stay as before.
- Use a screen of the post's own app by its plain name (`today`), or `slipnote/composer` for the other app. Only screens in the
  catalog (they show cleared features). Never describe a screen as something it does not show. If no screen fits, use a normal slide.

## 3. Write the files
Folder per day: `queue/YYYY-MM-DD/` with `linkedin.yml`, `instagram-reel.yml`, `youtube.yml`, and `instagram.yml` (the carousel) on the four carousel days.
Schema and examples: `queue/_template.yml` and any recent week.

Hard rules:
- **Facts only from the private repo's `brand/` and `notes/weekly.md`, this repo's `inbox/`, and nothing else.** Each app's fact sheet lists what's off-limits. No invented numbers, users, quotes or outcomes. If a
  post needs a fact that isn't there (a link, a count), write `TODO: <what's needed>` — validation
  flags it and Harsh fills it in during review.
- Follow `voice.md`. Read every post aloud in your head; cut anything that sounds like a
  LinkedIn template.
- Talking-head posts: `video.script` is 60–110 words, conversational, first line is the hook;
  `video.source` is `inbox/<date>-<slug>.mp4`; `video.hook` is the 3–6 word on-screen hook.
- Slide text: titles ≤ 10 words, bodies ≤ 30 words. Use `*accent*` on 1–3 key words per title.
- Instagram: caption ends with 5–10 specific hashtags. LinkedIn: ≤ 3 hashtags; the link goes inside `text`, on its own line just above the hashtags (LinkedIn cannot post comments, so never use `first_comment`). Instagram: link in bio is fine, plus `app.setalytix.in` in the caption for Setalytix posts. YouTube: the link goes in `youtube.description`.
- Money talk (cleared by Harsh, 31 Oct): you may say some Slipnote themes are premium and that there will be free
  trials and a subscription, but only together with "plenty is free and free stays free". Never write a price
  (no monthly or yearly amount, no currency figure) and never mention ads. Test counts, the Slipnote waitlist link and
  app.setalytix.in may be used. Fact sheets say exactly what else is cleared or off-limits.
- YouTube is posted by Harsh by hand: one GitHub issue per week lists every Short with its schedule time,
  title, description and tags, so write each `youtube.title` and `youtube.description` ready to paste.
- YouTube: `youtube.title` ≤ 60 chars, `youtube.description` 1–3 lines + hashtags, 5–10 tags.

## The first second (Insights: viewers leave Reels in 1–2 s; about 80% of views come cold from the Reels tab)

- The hook is the first thing seen AND heard at frame 0: full hook text on screen, something moving, the voice on the first word (no breath, no logo, no "hey guys"). The cover template already shows its words and a hit sound at frame 0.
- Reels run 15–25 s. Change the picture every 2–3 s (scene, zoom, insert). Talking heads start on the first spoken word and stay under about 30 s.
- Pick one hook formula per Reel, written for a stranger, not a follower:
  1. Open question you pay off at the end ("Can an app pick my weights for 4 weeks?").
  2. "Do NOT let [audience] see this" (a thing they should not miss).
  3. Desire plus a relatable character ("I wanted a gym app that remembers me, so I built one").
  4. Result at the end: set up an experiment, give the number last.
  5. Confession ("I tracked every set for 29 workouts and this is what I got wrong").
- Every video has one job: views (broad hook), followers (series, "follow for next week") or leads (waitlist/sign-in).
- Name and number series so people can binge: S1 "Can an app choose my weights for 4 weeks?" (Setalytix, real weekly data; recommended-vs-actual numbers are approximate, say "about") and L1 "Slip & Me" (Slipnote skit episodes, at most one a week). One interactive Reel a week (guess the next weight, comment a word for Slip to doodle, guess the doodle). Same title card every episode.
- Sound: earshot library clips are placed automatically (hit at frame 0, whoosh on scene changes, pop/ping/dun per skit beat). Do not add sound to the YAML unless a skit beat needs `sfx:`.

## Video types you can use (all rendered free by HyperFrames)

- **Faceless Reel** (`kind: slides`): narrated scenes, with phone screens (see "Phone screens" above).
- **Talking head** (`kind: talking_head`): Harsh's clip gets highlight captions, zooms and a hook pill. Optional `inserts:` (phone screen at a time) and `emphasis:` words; see `hf/README.md`.
- **Skit** (`kind: skit`): Slip (the Slipnote mascot) and a human talk in bubbles. Use at most one a week, for Slipnote, 4–6 beats, 12–16 seconds,
  light and warm, never sarcastic. Same fact rules as any post: Slip may only say things from the fact sheet. Copy `hf/skit/example.yml`.

## 4. Ship the drafts
```bash
git checkout -b drafts/<monday-date>
git add queue/ && git commit -m "Drafts for week of <monday-date>"
git push -u origin drafts/<monday-date>
```
GitHub Actions renders all media and opens the review PR automatically. Don't open the PR
yourself and don't push to `main`.

## 5. Report
End with a short summary: the week's themes, which days need a talking-head recording (file
names + scripts), and any TODOs Harsh must fill.

## 5. Coverage tracker (keeps the journey complete)
The private repo's `notes/coverage.md` lists every story angle, feature and lesson with a status (UNUSED, PARTIAL, USED, DRAFTED, OFF).
- Before planning, read it. New items from the latest `notes/weekly.md` section come first; add them to the tracker as UNUSED.
- Fill remaining slots from UNUSED or PARTIAL rows, oldest source first, alternating both apps. Never reuse a USED or DRAFTED angle unless it is a clearly different angle (note it in the row). Never use OFF rows.
- After drafting, mark each row you used `DRAFTED <date> (<platform>)`, add rows for any new material, then commit and push the updated `notes/coverage.md` to the private repo's `main` (this is the one write allowed to the private repo; write nothing else there).
- If fewer than about 8 UNUSED angles remain across both apps, say so in the report so Harsh can feed new notes.

## Teaching Reels (cleared 21 Nov 2026; Instagram + YouTube only, LinkedIn stays as before)
Per week: about 2 Reels are pure app promos (`video.kind: story`, **no CTA at all**), the rest teach (`video.kind: teach`).
A teaching Reel is faceless, the mascot talks in the lower window in Harsh's voice, one idea per beat, and **always ends with a
free-resource line** ("The X is free, link in my bio. Comment if it helped, or DM me your doubts.") and a `card: {type: bio}` on the last slide (changed 29 Nov from comment words). Put the PDF in the public Drive folder in `resources/LINKS.md` (the bio link shows it); never invent a
resource: it must be made from his real material first. Add "Follow for part N tomorrow." on series Reels. Rules from the 21 Nov swipe-file research (`claude/swipe-file.md`, project docs):
1. Hook = a mistake, a stake or a number about the viewer's problem, not a topic label. Score it: `python tools/draftcheck.py queue/<date>`.
2. The resource is specific and wanted ("the bug report template"), backed by one line of proof from real numbers or bugs.
3. Prefer a numbered or named series over one-offs; no diary updates or "thank you" posts.
4. Before opening the PR run `tools/draftcheck.py` on the week: rewrite every WEAK hook and FLAGGED text (heuristics, not predictions).
Slide fields for `teach` are documented in `hf/teach/example.yml`; the walkthrough card needs a clip in `inbox/` with phone, email and
other private details already cut out.

### Resource PDFs
Every resource has a PDF in Google Drive and a row in `resources/LINKS.md` (word, title, link). Add the row when you write the Reel, so the reply link is ready before it posts.

### Tool stack and format test (Harsh, 29 Nov 2026)
- **Tools Harsh really uses** (safe to name in teaching Reels as his own stack, never as endorsements of competitors): Claude Code for coding; Cloudflare, Firebase and Supabase for hosting; ChatGPT for image generation; GitHub for CI/CD. Which tool went with which app is not stated yet; do not assign one to an app until he says.
- **Format test:** try skit-style (a "pov" chat joke in the first card, then the lesson) and clear explainers with jokes, then settle on whichever works better. Week of 30 Nov: Wed (prompts) and Thu (bug) are skit-style; Mon and Fri are explainers; Tue, Sat and Sun are real stories with numbers. Each Saturday compare 3-second holds, shares and saves per format (`brand/research-digest.md`) and write the verdict in `notes/coverage.md`.
- **Read `brand/research-digest.md` before drafting.**
- **Hooks:** the 29 Nov YouTube research found stances and relatable skits get far more views than plain how-to; a stance still needs a number or the payload in the first sentence to pass the hook scorer. A "pov" joke about AI behaviour must read as a joke, never as a claim that it happened to Harsh unless his notes say so.

## Audience-first rule for teaching Reels/Shorts (Harsh, 6 Dec 2026)
Viewers do not know Harsh's apps, so a story about an app's own bug does not hold them (7-day YouTube numbers: app-specific Shorts 29-34% average viewed, generic idea-check 102%/48% stayed). Every teaching Reel/Short now follows this order:
1. Hook = a fear or need a beginner already has (leaking keys, first prompt fails, AI breaks old things, cost, first users), first sentence carries a number or the payload.
2. What guides and researchers say (sourced from the web this week; never invent a statistic).
3. The fix as 1-3 plain steps or a prompt to paste.
4. Last content beat "MY BUILD": one short, true example from Harsh's own build or something close to it, taken only from his notes (never invented, never claimed for a "pov" joke).
5. Free-guide bio-link slide.
Titles use search terms people type (vibe coding, build an app with AI, cost, no code). Clickbait is allowed only as honest curiosity: the hook must be paid off inside the video. Do not lead with app names, app screens or app-only terms.
