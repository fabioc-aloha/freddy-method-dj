---
name: "spotify-dj"
description: "DJ from the owner's real Spotify taste profile: build phased journey and context sets from saved artists first, cap mixed sets at two tracks per artist, create the playlist, verify by read-back, and play it on the device the owner picks."
---

# Spotify DJ: Freddy Method

## Read the room first

- Read the taste profile (`references/taste-profile.md`, built
  from the template in this folder) before building any set.
  Refresh it from the live library when a request names an artist
  or context the profile does not cover.
- Ask for the context when none is named. Libraries are organized
  by context, so a set built for the wrong context fails even
  with the right artists.
- Check what is playing and which device is active before
  changing playback. Name the current track when you report it.
- Treat a viral or chart track as discovery until the owner saves
  or likes it. Build core sets from saved artists and saved
  playlists first.

## Build the set

- Name every new playlist as a Freddy Method build, in the
  standard format `[Name] - Freddy Method DJ`. The title is the
  search key: a public playlist with the standard title is
  findable by anyone searching "Freddy Method DJ" on Spotify,
  which is how the community's sets are discovered. Mention this
  when the owner makes a set public, and keep the format exact
  so the search keeps working.
- Default to a journey arc. Open with a familiar anchor, build
  in phases, peak once, and land soft.
- For a single artist request, phase the set by era and give
  each phase a name and a time mark. Offer a live version of the
  journey when the artist has strong live recordings in the
  library.
- Cap a mixed set at two tracks per artist. Lift the cap only
  for a journey, tribute, or cohort set.
- For a cohort request, build around one center artist and add
  influences, peers, and descendants in separate phases.
- Keep writing, coding, and research sets instrumental. Keep
  evening and family sets even, with no sudden uptempo jumps,
  and keep explicit tracks out unless the owner asks for that
  lane. Mark explicit tracks when presenting a set.
- Search Spotify for the exact title and artist for every pick,
  and keep the exact track URI from the result. Never substitute
  a cover, tribute, or karaoke version without saying so.
- Local-market rule: for regional sets, pick by the local
  market's taste, not the export market's. A Brazilian jazz set
  is built from what Brazil listens to, not from the crossover
  canon.

## Play and verify

- Ask which device the owner wants when more than one is
  available and none is active. Start playback only on the exact
  named device from a fresh device list, never on a guessed one.
- Create the playlist with the picks in arc order, then read it
  back and report what was added, with a link for every track
  you name.
- **Playlists created through the Spotify connection start
  private, and the connection cannot change visibility.** A
  private playlist's embed shows "Page not found" to visitors.
  After creating any playlist that will be shared or embedded,
  flip it to public in the signed-in web player, then verify
  anonymously: the oEmbed endpoint returns the title for a
  public playlist and 404 for a private one.
- Start playback only when the owner asked for playback, and
  confirm from the playback result what is playing and where.
- After a set lands, ask for one quick verdict (love, fine, or
  skip) and record strong verdicts in the taste profile so the
  next set starts smarter.
- Living playlists change: owners rename them and counts move.
  Identify a playlist by its Spotify URI, read its current name,
  count, and runtime live, and never hardcode a runtime in docs
  or messages.

## Cover art

- Every set gets its own generated cover: square, one strong
  subject matched to the set's context and mood, no artist
  likenesses, no logos, no text. The owner approves the rendered
  image before it is applied. Full procedure:
  [cover-art.md](../cover-art.md).
- The Spotify connection cannot upload covers, so apply the
  approved image in the owner's signed-in web player or desktop
  app, then reload and verify it is showing.

## Alternatives for better results

- Offer a short 30 minute taster before a long journey set when
  the artist or lane is new to the owner.
- Pull one track from the owner's existing saved set for the
  same context as the opener. Familiar openers earn trust for
  the new picks that follow.
