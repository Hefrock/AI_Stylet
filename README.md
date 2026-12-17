# AI_Stylet

Audio digest about topics at the intersection of Healthcare and AI.

This repo is the podcast: its episodes, feed, pages, daily text archive and
the workflows that make and publish them. The tooling that does the work (the
`broadcast` skill) lives in [agent-skills](https://github.com/Hefrock/agent-skills)
and is checked out by the workflows; this repo holds no tooling, and
agent-skills holds no podcast content.

## Layout

```
.github/workflows/
  draft-episode.yml     make an episode and attach it to a DRAFT release for review
  publish-episode.yml   make a reviewed draft public and update the feed
docs/                   served by GitHub Pages
  index.html            landing page
  cover.jpg             show art (2000x2000)
  feed.xml              podcast RSS feed (written by distribute.py, not by hand)
  feed-episodes.json    distribute.py's own index of what's in the feed
archive/<date>.{md,json}  daily text archive: each story's own headline and
                          summary, source link, DOI/PMID and claim ID (not served)
notes/<date>.md           Obsidian vault notes (not served)
```

Not in git, on purpose:

- **Episode audio** is a GitHub Release asset, one release per episode
  (tag `ep-<date>`, file `episode-<date>.mp3`, about 3 to 5 MB). Committing it
  would grow the repo by over a gigabyte a year.
- **Pipeline state** (the dedup store, which keeps an embedding vector per
  story, and the evidence store) is `state.tar.gz` on a permanent **draft**
  release named `pipeline-state`. Drafts are private to people with write
  access. It is replaced only when an episode is published, so a discarded
  draft leaves no trace. Do not publish or delete that release.

## Making an episode

1. **Actions → Draft episode → Run workflow.** Leave the date empty for
   today (UTC). It fetches the day's stories, reads them verbatim with free
   synthetic voices (Microsoft Edge read-aloud voices via `edge-tts`; no
   Google or other paid API), and attaches the MP3, script, report
   and archive to a draft release `ep-<date>`. Running it again for the same
   date replaces the draft. A date that is already published is refused.
2. **Review.** Open the draft under Releases and listen to the MP3. The
   release notes list every story with its source.
3. **Actions → Publish episode → Run workflow** with the same date. It
   publishes the release (so the MP3 gets a public URL), checks that URL
   serves the audio, regenerates `docs/feed.xml`, commits the feed, archive
   and notes, and saves the new pipeline state. To discard a draft instead,
   delete it under Releases; nothing else changed.

Both workflows take `tools_ref`, the agent-skills ref to run the tooling from
(default `main`).

## One-time setup

- **No API key is needed.** Voices are free, stories are read verbatim, and
  duplicate stories are found by comparing their words locally. The optional
  `REGULATIONS_GOV_API_KEY` secret raises one source's rate limit.
- **GitHub Pages** (Settings → Pages → Build and deployment → Deploy from a
  branch → `main`, folder `/docs`). The feed is then at
  `https://hefrock.github.io/AI_Stylet/feed.xml`.

## Things to know

- The free voices are an unofficial Microsoft endpoint (it uses the browser's
  shared client token), so it can change or stop without notice.
- Episodes read each story's own source text. Every story links to its source
  and is pinned to it by a claim ID, but nothing reviews the wording beyond
  that, which is what step 2 is for.
- `docs/index.html` still says "No episodes yet"; it is not updated by the
  workflows yet.
