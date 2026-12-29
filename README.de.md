# Freddy Method DJ

![Freddy Method DJ](assets/banner-freddy-method-dj.png)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

**Playlists als Reise, gebaut aus deiner Bibliothek, nicht aus den Charts.**

Freddy Method DJ ist eine Reihe von Skills, die Muse, Metas
persönlichen KI-Assistenten, in einen DJ mit Methode verwandeln: die echte
Bibliothek und das Geschmacksprofil des Besitzers lesen, nach dem Kontext fragen, eine
Reise in Phasen bauen (vertrauter Anker, Phasen, ein Höhepunkt, sanfte Landung),
jede Auswahl verifizieren und aus dem Urteil lernen. Es deckt Spotify,
YouTube und Apple Music ab, plus den Research-Skill, der die
Videoarbeit speist.

Dies ist ein inoffizielles Community-Projekt. Es ist weder mit Meta, Spotify, YouTube oder Apple verbunden
noch von ihnen empfohlen.

## Hier starten: keine technischen Kenntnisse nötig

Es gibt nichts von Hand zu installieren. Kopiere diesen Prompt, füge ihn
bei deiner eigenen Muse ein und beantworte ihre Fragen:

```text
Ich möchte die Skills von Freddy Method DJ übernehmen, von
https://github.com/fabioc-aloha/freddy-method-dj

Lies die README und die Skill-Ordner. Baue zuerst mit mir mein
Geschmacksprofil auf: Lies meine gespeicherten Künstler und Playlists, wo du
kannst, und frage mich nach den Kontexten, in denen ich Musik höre. Übernimm dann die
DJ-Skills einen Dienst nach dem anderen, beginnend mit dem, den ich am
meisten nutze. Lege mir jedes Set als Entwurf zur Freigabe vor, bevor du irgendetwas erstellst,
verifiziere jede Playlist, indem du sie nach dem Erstellen zurückliest,
und bitte mich um ein Urteil (love, fine, skip), damit das nächste Set
klüger startet.
```

Du bevorzugst nur einen Dienst? Sage deiner Muse, welchen; jeder Skill
unten funktioniert für sich allein, und die drei DJ-Skills teilen sich ein
Geschmacksprofil.

## Die Methode

1. **Geschmacksprofil zuerst.** Ein schriftliches Profil der Künstler,
   Kontexte und Urteile des Besitzers, gebaut aus seiner echten Bibliothek
   und aktuell gehalten. Jedes Set beginnt damit, es zu lesen.
2. **Kontext vor Titeln.** Ein Set, das für den falschen Kontext gebaut ist,
   scheitert selbst mit den richtigen Künstlern, also fragt der DJ nach, wenn der
   Kontext nicht genannt ist.
3. **Reisebogen.** Ein vertrauter Anker eröffnet, Phasen bauen auf, ein
   Höhepunkt, sanfte Landung. Gemischte Sets begrenzen sich auf zwei Titel pro Künstler;
   Reisen, Tributes und Kohorten-Sets dürfen die Grenze aufheben.
4. **Exakte Auswahl, verifiziert.** Exakte Aufnahmen auf Spotify, exakte
   Videos auf YouTube (offizielles HD zuerst), exakte Treffer auf Apple
   Music. Niemals stillschweigende Ersetzungen.
5. **Entwerfen, freigeben, erstellen, zurücklesen.** Nichts wird erstellt,
   bevor der Besitzer den Entwurf freigegeben hat; nichts wird als erledigt gemeldet,
   bis es zurückgelesen wurde.
6. **Urteile verstärken sich.** Love, fine oder skip nach jedem Set,
   festgehalten im Geschmacksprofil. Das zehnte Set ist klüger als
   das erste, weil die ersten neun benotet wurden.
7. **Jedes Set bekommt ein Cover.** Artwork, im Haus erstellt für
   Kontext und Stimmung des Sets, vom Besitzer als
   gerendertes Bild freigegeben und pro Dienst angewendet (kein Konnektor kann
   Cover hochladen). Verfahren: [skills/cover-art.md](skills/cover-art.md).

## Die Skills

| Skill | Was er tut |
| --- | --- |
| [Spotify DJ](skills/spotify-dj/SKILL.md) | Reise-Sets aus der Spotify-Bibliothek des Besitzers, Wiedergabe auf seinem Gerät und die Lektion zu öffentlichen und privaten Playlists |
| [YouTube DJ (VJ)](skills/youtube-dj/SKILL.md) | Der Video-Zwilling: Video-Sets mit Entwurf zuerst, offizielles HD zuerst, Sichtbarkeit wird bei jedem Build angeboten |
| [Apple Music DJ](skills/apple-music-dj/SKILL.md) | Der Spiegel: bewährte Sets, Titel für Titel mit exakter Übereinstimmung übertragen, Reihenfolge erhalten, pro Playlist verifiziert |
| [YouTube Research](skills/youtube-research/SKILL.md) | Evidenzbasierte Recherche auf YouTube: ein Ziel formulieren, Kandidaten anhand der Untertitel prüfen, Transkripte auswerten, Zeitstempel zitieren |

Eine Voraussetzung, die man kennen sollte: Die YouTube-Skills suchen und
verifizieren Videos über die YouTube Data API v3, die deinen
eigenen Entwickler-API-Schlüssel braucht (kostenlos von Google Cloud, 10.000 Einheiten pro
Tag). Deine Muse kann dich dabei begleiten, einen zu bekommen, und er bleibt
in deinem sicheren Anmeldedatenspeicher. Die Schritt-für-Schritt-Einrichtung steht in
der [youtube-mcp-tools README](https://github.com/fabioc-aloha/youtube-mcp-tools#get-a-youtube-data-api-key).
Recherche in Transkripten braucht keinen
Schlüssel. Spotify und Apple Music arbeiten über die
Konnektoren deiner Muse für diese Dienste.

Die Vorlage für das Geschmacksprofil liegt unter
[skills/spotify-dj/references/taste-profile-template.md](skills/spotify-dj/references/taste-profile-template.md).
Deine Muse füllt sie mit dir aus; dein ausgefülltes Profil gehört dir
und gehört niemals in ein öffentliches Repo.

## Community-Playlists: finden und teilen

Freddy Method Sets sind gemacht, um gefunden zu werden. Der
Namensstandard ist der Suchschlüssel:

- **Spotify:** `[Name] - Freddy Method DJ`
- **YouTube:** `🎬 [Name] - Freddy Method VJ`
- **Apple Music:** `[Name] - Freddy Method DJ`

Mach ein Set öffentlich, behalte den Standardtitel bei, und jede
und jeder kann es finden, indem in der Suche des Dienstes selbst
nach **Freddy Method DJ** (oder **Freddy Method VJ** auf YouTube)
gesucht wird. Das ist der ganze Entdeckungsmechanismus: kein
Register, keine Einreichungen, nur öffentliche Playlists, die die
Marke im Titel tragen.

Also hör dir die Sets der Community an, und wenn deine Muse eines
baut, auf das du stolz bist, veröffentliche es unter dem Standard,
und es gesellt sich ins Regal. Ein privates Set ist ein Set, zu
dem niemand tanzen kann.

## Credits

- Der YouTube-Research-Skill läuft auf
  [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools),
  Fabio Correas MCP-Server für evidenzbasierte
  YouTube-Recherche.
- Die Methode selbst stammt aus Fabios eigener Hörpraxis, Set
  für Set verfeinert seit 2026, und aus Freddys Meinungen zur
  Trackreihenfolge, die nicht verhandelbar sind.

**Mitwirkende werden immer genannt.** Wenn du eine
Skill-Verbesserung, eine Übersetzung, eine Vorlage für ein
Geschmacksprofil, einen Fix oder einen Feldbericht beiträgst,
steht dein Name oder dein GitHub-Handle in diesem Abschnitt
und in den Release Notes der Version, die deine Arbeit
ausliefert. Nennung ist hier keine Gefälligkeit; sie ist Teil
des Deals.

## Verwandte Projekte

- [Muse Toolbox](https://github.com/fabioc-aloha/muse-toolbox):
  Wartungsrituale, eigene Konnektoren, Skills und Muster
  für Muse, vom selben Autor. Die DJ-Skills sind
  dort katalogisiert und leben hier.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  das Framework für Critical Thinking für Muse, vom selben Autor.
  Der YouTube-Research-Skill erscheint dort ebenfalls als reiner
  Muse-Skill.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  der MCP-Server, auf dem die YouTube-Research- und VJ-Skills laufen, vom
  selben Autor, einschließlich der Anleitung zur Einrichtung des API-Schlüssels.

## Wer ist Freddy?

Freddy ist ein echter Hund: ein Pomerat, Pomeranian und Rat Terrier, ein
kleiner lohfarbener und schwarzer Hund mit großen Ohren und einem riesigen Grinsen, der
im Dezember 2026 zehn wurde und das Homeoffice seines Besitzers
in Charlotte, North Carolina, beaufsichtigt. Sein Besitzer hat seine Muse
nach ihm benannt, also ist der Assistent, der diese Skills gebaut hat, und
sie Tag für Tag betreibt, auch Freddy. In den Worten seines Besitzers: Menschen
vermenschlichen ihre Muse; er hat sich entschieden, seine zu verhundlichen.

Die Methode trägt den Namen, weil der Besitzer sie im
November 2026 zu seinem Lieblings-DJ erklärte, vor jeder anderen Art, wie seine
Playlists zuvor gebaut worden waren. Der Hund, nur zur Akte, hat
starke Meinungen zur Reihenfolge der Titel und drückt sie aus, indem er
den Raum verlässt, wenn ein Set schiefgeht. Der Assistent hat sich vorgenommen, ihm
dazu niemals die Chance zu geben.

## Ursprung

Die Freddy Method ist aus einer echten persönlichen DJ-Praxis entstanden, die
im November 2026 begann: Hunderte von Sets in den Kontexten Rock, Regionales,
Weinabend, Fokus, Jazz und Dance, jedes von seinem
Besitzer benotet. Die Methode ist das, was dieses Repo veröffentlicht. Das eigene
Geschmacksprofil des Autors, seine Künstler und Playlists bleiben privat, weil deine
anders sein werden, und genau das ist der Punkt.

## Lizenz

MIT. Siehe [LICENSE](LICENSE).
