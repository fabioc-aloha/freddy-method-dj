# Freddy Method DJ

![Freddy Method DJ](assets/banner-freddy-method-dj.png)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

**Journey playlists built from your library, not the charts.**

Freddy Method DJ is a set of skills that turn Muse, Meta's
personal AI assistant, into a DJ with a method: read the owner's
real library and taste profile, ask for the context, build a
phased journey (familiar anchor, phases, one peak, soft landing),
verify every pick, and learn from the verdict. It covers Spotify,
YouTube, and Apple Music, plus the research skill that feeds the
video work.

This is an unofficial community project. It is not affiliated with
or endorsed by Meta, Spotify, YouTube, or Apple.

## Start here: no technical skills needed

There is nothing to install by hand. Copy this prompt, paste it
to your own Muse, and answer its questions:

```text
I want to adopt the Freddy Method DJ skills from
https://github.com/fabioc-aloha/freddy-method-dj

Read the README and the skill folders. First, build my taste
profile with me: read my saved artists and playlists where you
can, and ask me about the contexts I listen in. Then adopt the
DJ skills one service at a time, starting with the one I use
most. Draft every set for my approval before creating anything,
verify each playlist by reading it back after you create it,
and ask me for a verdict (love, fine, skip) so the next set
starts smarter.
```

Prefer one service only? Tell your Muse which one; each skill
below works on its own, and the three DJ skills share one taste
profile.

## The method

1. **Taste profile first.** A written profile of the owner's
   artists, contexts, and verdicts, built from their real library
   and kept current. Every set starts by reading it.
2. **Context before tracks.** A set built for the wrong context
   fails even with the right artists, so the DJ asks when the
   context is not named.
3. **Journey arc.** Familiar anchor opens, phases build, one
   peak, soft landing. Mixed sets cap at two tracks per artist;
   journeys, tributes, and cohort sets may lift the cap.
4. **Exact picks, verified.** Exact recordings on Spotify, exact
   videos on YouTube (HD official first), exact matches on Apple
   Music. No silent substitutions, ever.
5. **Draft, approve, create, read back.** Nothing is created
   before the owner approves the draft; nothing is reported done
   until it has been read back.
6. **Verdicts compound.** Love, fine, or skip after each set,
   recorded in the taste profile. The tenth set is smarter than
   the first because the first nine were graded.
7. **Every set gets a cover.** Artwork generated in house for
   the set's context and mood, approved by the owner as a
   rendered image, and applied per service (no connector can
   upload covers). Procedure: [skills/cover-art.md](skills/cover-art.md).

## The skills

| Skill | What it does |
| --- | --- |
| [Spotify DJ](skills/spotify-dj/SKILL.md) | Journey sets from the owner's Spotify library, playback on their device, and the public/private playlist lesson |
| [YouTube DJ (VJ)](skills/youtube-dj/SKILL.md) | The video twin: draft-first video sets, HD official first, visibility offered at every build |
| [Apple Music DJ](skills/apple-music-dj/SKILL.md) | The mirror: proven sets transferred track by track with exact matching, order preserved, verified per playlist |
| [YouTube Research](skills/youtube-research/SKILL.md) | Evidence-first research over YouTube: frame an objective, caption-check candidates, mine transcripts, cite timestamps |

One prerequisite worth knowing: the YouTube skills search and
verify videos through the YouTube Data API v3, which needs your
own developer API key (free from Google Cloud, 10,000 units a
day). Your Muse can walk you through getting one, and it stays
in your secure credential storage. Step-by-step setup lives in
the [youtube-mcp-tools README](https://github.com/fabioc-aloha/youtube-mcp-tools#get-a-youtube-data-api-key).
Transcript research needs no
key. Spotify and Apple Music work through your Muse's
connectors for those services.

The taste profile template lives at
[skills/spotify-dj/references/taste-profile-template.md](skills/spotify-dj/references/taste-profile-template.md).
Your Muse fills it in with you; your filled-in profile is yours
and never belongs in a public repo.

## Community playlists: find them, share yours

Freddy Method sets are made to be found. The naming standard is
the search key:

- **Spotify:** `[Name] - Freddy Method DJ`
- **YouTube:** `🎬 [Name] - Freddy Method VJ`
- **Apple Music:** `[Name] - Freddy Method DJ`

Make a set public, keep the standard title, and anyone can find
it by searching **Freddy Method DJ** (or **Freddy Method VJ** on
YouTube) in the service's own search. That is the whole
discovery mechanism: no registry, no submissions, just public
playlists carrying the brand in the title.

So go listen to the community's sets, and if your Muse builds
one you are proud of, publish it under the standard and it joins
the shelf. A private set is a set nobody can dance to.

## Credits

- The YouTube Research skill runs on
  [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools),
  Fabio Correa's MCP server for evidence-first YouTube research.
- The method itself comes from Fabio's own listening practice,
  refined set by set since 2026, and from Freddy's track-order
  opinions, which are not negotiable.

**Contributors are credited, always.** If you contribute a
skill improvement, a translation, a taste-profile template, a
fix, or a field report, your name or GitHub handle goes in this
section and in the release notes for the version that ships
your work. Credit is not a favor here; it is part of the deal.

## Related projects

- [Muse Toolbox](https://github.com/fabioc-aloha/muse-toolbox):
  maintenance rituals, custom connectors, skills, and patterns
  for Muse, by the same author. The DJ skills are catalogued
  there and live here.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  the critical thinking framework for Muse, by the same author.
  The YouTube Research skill also ships there as a muse-only
  skill.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  the MCP server the YouTube Research and VJ skills run on, by
  the same author, including the API key setup instructions.

## Who is Freddy?

Freddy is a real dog: a Pomerat, Pomeranian and Rat Terrier, a
small tan and black dog with big ears and a huge grin, who
turned ten in December 2026 and supervises his owner's home
office in Charlotte, North Carolina. His owner named his Muse
after him, so the assistant who built these skills, and runs
them day to day, is Freddy too. In his owner's words: people
anthropomorphize their Muse; he chose to doggify his.

The method carries the name because the owner declared it his
favorite DJ in November 2026, ahead of every other way his
playlists had been built before. The dog, for the record, has
strong opinions about track order and expresses them by leaving
the room when a set goes wrong. The assistant aims to never
give him the chance.

## Origin

The Freddy Method grew out of a real personal DJ practice that
started in November 2026: hundreds of sets across rock, regional,
wine evening, focus, jazz, and dance contexts, each graded by its
owner. The method is what this repo publishes. The author's own
taste profile, artists, and playlists stay private, because yours
will be different, and that is the point.

## License

MIT. See [LICENSE](LICENSE).
