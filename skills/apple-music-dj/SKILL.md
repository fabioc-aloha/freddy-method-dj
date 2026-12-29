---
name: "apple-music-dj"
description: "Mirror Freddy Method sets to Apple Music with exact title, artist, and duration matching, order preserved, verified by read-back per playlist. For owners whose listening happens on Apple devices."
---

# Apple Music DJ: Freddy Method mirror

## What it does

Mirrors proven Freddy Method sets from Spotify to Apple Music,
so the same journey playlists exist where the owner actually
listens on Apple devices. It is a transfer discipline, not a
separate creative pass: the creative work happens in the Spotify
DJ skill, and this skill moves it faithfully.

## Rules

- **Scope is explicit.** Only the DJ's own branded sets
  transfer. Third-party and platform editorial playlists are
  skipped; unbranded playlists are flagged for the owner's call
  before anything moves.
- **Exact matching, track by track.** Match every track on
  title, artist, and duration in the Apple Music catalog. A
  track that cannot be matched exactly is reported as a miss,
  never replaced with a near match silently.
- **Order is part of the set.** Preserve the source order
  exactly; a journey arc in the wrong order is a different set.
- **Read-back verification per playlist.** After creating, read
  the playlist back and confirm count and order before
  reporting success. Reports read like "14 of 14 tracks, order
  checked", playlist by playlist, never a blanket claim over a
  queue.
- **A direct request can jump the queue.** A single named set
  can be built on Apple Music on its own, without waiting for a
  full library mirror to finish.
- **Expect device friction.** Creation runs through the owner's
  devices; a phone going offline mid-build fails the attempt.
  Retry when the device is confirmed awake, and say that is what
  happened.

## Cover art

- Mirror the source set's cover too. If the Spotify set has an
  approved Freddy Method cover, reuse the same image file; if
  not, generate one under the shared procedure:
  [cover-art.md](../cover-art.md).
- Apply it in the Music app on the owner's device (open the
  playlist, Edit, tap the artwork area, pick the image), and
  verify on the playlist page after it syncs. The mirror is not
  complete until the cover matches.

## Why it is slow, honestly

Track-by-track matching with a verification pass per playlist
does not batch well. That is the cost of zero silent
substitutions, and it is worth it: a mirror with quiet swaps is
a different library wearing the same names.
