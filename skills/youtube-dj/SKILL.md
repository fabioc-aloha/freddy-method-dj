---
name: "youtube-dj"
description: "VJ twin of the Spotify DJ: build phased journey video sets as Freddy Method VJ playlists, HD official videos first, draft-first with Public/Unlisted/Private offered at approval, created in the owner's signed-in YouTube and verified by read-back."
---

# YouTube DJ (VJ): Freddy Method

The video twin of the Spotify DJ skill. Same taste profile, same
journey method, built from videos on YouTube because audio
services cannot find videos. Spotify builds are Freddy Method
DJ; YouTube builds are Freddy Method VJ.

## Read the room first

- Read the taste profile maintained by the Spotify DJ skill. It
  is shared; do not fork it.
- Ask for the context when none is named. A set built for the
  wrong context fails even with the right artists.
- Draft first, always. Present the draft set for approval before
  creating anything on YouTube. The owner's edits to a draft are
  calibration; log them in the draft file.

## Build the set

- Title format: `🎬 [Name] - Freddy Method VJ`. The title is
  the search key: a public playlist with the standard title is
  findable by anyone searching "Freddy Method VJ" on YouTube,
  which is how the community's sets are discovered. Keep the
  format exact so the search keeps working.
- Default to a journey arc, same as DJ work: familiar anchor
  opens, phases build, one peak, soft landing. Bookends from one
  anchor artist are a proven shape.
- Cap a mixed set at two tracks per artist. Lift the cap only
  for a journey, tribute, or cohort set.
- Prefer the performance or official video over a lyric or
  audio-only upload when both are official; video is the point
  of this format.

## Verify every video before it enters the draft

- Searching YouTube and reading video metadata (duration,
  definition, caption availability) uses the YouTube Data API
  v3, which needs the owner's own developer API key: free from
  Google Cloud, 10,000 units a day by default. Transcript tools
  need no key. Your Muse can walk you through getting one; the
  key stays in your secure credential storage, never in chat or
  in a repo.
- Verify each candidate live (title, channel, duration,
  definition) before listing it. Never list a video you have not
  verified.
- **HD official first.** Check each candidate's definition
  (hd/sd) and prefer HD official uploads. When the best official
  upload is SD, keep it official-first, flag it SD in the draft,
  and say so.
- Never swap silently to an unofficial upscale or a different
  version. Surface it as the owner's choice.
- Budget the API quota: a search costs 100 of 10,000 daily
  units, so plan searches and verify in batches instead of
  browsing.
- Draft files: title, arc note, numbered picks with artist,
  channel, HD/SD flag, duration, and the full watch URL for
  each.

## Create and verify

- Search and inspection tools cannot create playlists. Playlist
  creation happens in the owner's signed-in YouTube in the
  browser.
- **Visibility is the owner's choice at every build approval:**
  always offer all three, Public, Unlisted, Private. Do not
  assume a default.
- After creating, read the playlist page back and verify the
  exact title and the exact order before reporting success.
  Record the playlist URL and the final status in the draft
  file, and mark it built with the date.
- If the owner asks for a Spotify twin (or the reverse), build
  it under the DJ skill's rules and cross-link both playlists in
  both draft files.

## Cover art

- A YouTube playlist displays the thumbnail of one of its
  videos, so the opener is also a cover decision: prefer an
  opener whose official thumbnail is strong at small sizes.
- Generate a cover image for the set anyway (square, matched to
  the set's mood, no likenesses, logos, or text; owner approves
  the render). It serves the owner's own uploads as a custom
  thumbnail and any sharing collateral. Full procedure:
  [cover-art.md](../cover-art.md).
