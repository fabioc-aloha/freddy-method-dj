# Freddy Method DJ

![Freddy Method DJ](assets/banner-freddy-method-dj.png)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

**Playlist viaggio costruite dalla tua libreria, non dalle classifiche.**

Freddy Method DJ è un insieme di skill che trasformano Muse,
l'assistente AI personale di Meta, in un DJ con un metodo: leggere la
libreria reale e il profilo di gusto del proprietario, chiedere il
contesto, costruire un viaggio per fasi (ancora familiare, fasi, un
picco, atterraggio morbido), verificare ogni scelta e imparare dal
verdetto. Copre Spotify, YouTube e Apple Music, più la skill di
ricerca che alimenta il lavoro sui video.

Questo è un progetto comunitario non ufficiale. Non è affiliato a
Meta, Spotify, YouTube o Apple, né approvato da loro.

## Inizia qui: non servono competenze tecniche

Non c'è nulla da installare a mano. Copia questo prompt, incollalo
al tuo Muse e rispondi alle sue domande:

```text
Voglio adottare le skill di Freddy Method DJ da
https://github.com/fabioc-aloha/freddy-method-dj

Leggi il README e le cartelle delle skill. Prima costruisci con me il
mio profilo di gusto: leggi gli artisti e le playlist che ho salvato,
dove puoi, e chiedimi in quali contesti ascolto. Poi adotta le skill DJ
un servizio alla volta, iniziando da quello che uso di più. Prepara in
bozza ogni set per la mia approvazione prima di creare qualsiasi cosa,
verifica ogni playlist leggendola dopo averla creata e chiedimi un
verdetto (love, fine, skip) così che il prossimo set parta più furbo.
```

Preferisci un solo servizio? Dillo al tuo Muse; ogni skill qui
sotto funziona da sola e le tre skill DJ condividono un unico
profilo di gusto.

## Il metodo

1. **Prima il profilo di gusto.** Un profilo scritto degli artisti,
   dei contesti e dei verdetti del proprietario, costruito dalla sua
   libreria reale e mantenuto aggiornato. Ogni set inizia leggendolo.
2. **Il contesto prima dei brani.** Un set costruito per il contesto
   sbagliato fallisce anche con gli artisti giusti, quindi il DJ
   chiede quando il contesto non viene nominato.
3. **Arco di viaggio.** Apre un'ancora familiare, le fasi crescono,
   un picco, atterraggio morbido. I set misti si fermano a due brani
   per artista; i viaggi, i tributi e i set di gruppo possono alzare
   il limite.
4. **Scelte esatte, verificate.** Registrazioni esatte su Spotify,
   video esatti su YouTube (prima gli ufficiali HD), corrispondenze
   esatte su Apple Music. Nessuna sostituzione silenziosa, mai.
5. **Bozza, approvazione, creazione, rilettura.** Nulla viene creato
   prima che il proprietario approvi la bozza; nulla viene dichiarato
   fatto finché non è stato riletto.
6. **I verdetti si accumulano.** Love, fine o skip dopo ogni set,
   registrati nel profilo di gusto. Il decimo set è più furbo del
   primo perché i primi nove sono stati giudicati.
7. **Ogni set ha una copertina.** Illustrazione generata in casa per
   il contesto e l'atmosfera del set, approvata dal proprietario come
   immagine renderizzata e applicata per servizio (nessun connettore
   può caricare copertine). Procedura: [skills/cover-art.md](skills/cover-art.md).

## Le skill

| Skill | Cosa fa |
| --- | --- |
| [Spotify DJ](skills/spotify-dj/SKILL.md) | Set viaggio dalla libreria Spotify del proprietario, riproduzione sul suo dispositivo e la lezione sulle playlist pubbliche/private |
| [YouTube DJ (VJ)](skills/youtube-dj/SKILL.md) | Il gemello video: set video prima in bozza, prima gli ufficiali HD, visibilità offerta a ogni creazione |
| [Apple Music DJ](skills/apple-music-dj/SKILL.md) | Lo specchio: set collaudati trasferiti brano per brano con corrispondenza esatta, ordine preservato, verifica per playlist |
| [YouTube Research](skills/youtube-research/SKILL.md) | Ricerca su YouTube basata sulle prove: inquadra un obiettivo, controlla i sottotitoli dei candidati, estrae le trascrizioni, cita i timestamp |

Un prerequisito che vale la pena conoscere: le skill YouTube cercano
e verificano i video tramite la YouTube Data API v3, che richiede la
tua chiave API personale per sviluppatori (gratuita da Google Cloud,
10.000 unità al giorno). Il tuo Muse può guidarti per ottenerla e
resta nella tua custodia sicura delle credenziali. Le istruzioni passo
passo sono nel [youtube-mcp-tools README](https://github.com/fabioc-aloha/youtube-mcp-tools#get-a-youtube-data-api-key).
La ricerca sulle trascrizioni non richiede
alcuna chiave. Spotify e Apple Music funzionano tramite i connettori
del tuo Muse per quei servizi.

Il modello del profilo di gusto si trova in
[skills/spotify-dj/references/taste-profile-template.md](skills/spotify-dj/references/taste-profile-template.md).
Il tuo Muse lo compila con te; il tuo profilo compilato è tuo e non
appartiene mai a un repo pubblico.

## Playlist della community: trovale, condividi le tue

I set Freddy Method sono fatti per essere trovati. Lo standard di
denominazione è la chiave di ricerca:

- **Spotify:** `[Name] - Freddy Method DJ`
- **YouTube:** `🎬 [Name] - Freddy Method VJ`
- **Apple Music:** `[Name] - Freddy Method DJ`

Rendi pubblico un set, mantieni il titolo standard e chiunque può
trovarlo cercando **Freddy Method DJ** (o **Freddy Method VJ** su
YouTube) nella ricerca del servizio stesso. È tutto qui il
meccanismo di scoperta: nessun registro, nessuna candidatura, solo
playlist pubbliche che portano il marchio nel titolo.

Quindi vai ad ascoltare i set della community e, se il tuo Muse ne
costruisce uno di cui sei orgoglioso, pubblicalo secondo lo standard
e si unirà allo scaffale. Un set privato è un set su cui nessuno può
ballare.

## Crediti

- La skill YouTube Research gira su
  [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools),
  il server MCP di Fabio Correa per la ricerca su YouTube basata
  sulle evidenze.
- Il metodo stesso viene dalla pratica di ascolto personale di
  Fabio, affinata set dopo set dal 2026, e dalle opinioni di
  Freddy sull'ordine dei brani, che non sono negoziabili.

**I contributori vengono accreditati, sempre.** Se contribuisci
con un miglioramento a una skill, una traduzione, un modello di
profilo dei gusti, una correzione o un resoconto dal campo, il
tuo nome o il tuo handle GitHub entra in questa sezione e nelle
note di rilascio della versione che pubblica il tuo lavoro. Il
credito qui non è un favore; fa parte dell'accordo.

## Progetti correlati

- [Muse Toolbox](https://github.com/fabioc-aloha/muse-toolbox):
  rituali di manutenzione, connettori personalizzati, skill e pattern
  per Muse, dello stesso autore. Le skill DJ sono catalogate
  lì e vivono qui.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  il framework di pensiero critico per Muse, dello stesso autore.
  Anche la skill YouTube Research viene distribuita lì come skill
  esclusiva per Muse.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  il server MCP su cui girano le skill YouTube Research e VJ, dello
  stesso autore, incluse le istruzioni per configurare la chiave API.

## Chi è Freddy?

Freddy è un cane vero: un Pomerat, incrocio tra Pomeranian e Rat
Terrier, un cane piccolo color marrone chiaro e nero, con grandi
orecchie e un enorme sorriso, che ha compiuto dieci anni nel dicembre
2026 e supervisiona l'ufficio casalingo del suo proprietario a
Charlotte, nella Carolina del Nord. Il suo proprietario ha dato il
suo nome al suo Muse, quindi anche l'assistente che ha costruito
queste skill, e le usa ogni giorno, è Freddy. Parole del suo
proprietario: le persone antropomorfizzano il loro Muse; lui ha
scelto di caninizzarlo.

Il metodo porta il suo nome perché il proprietario lo ha dichiarato
il suo DJ preferito nel novembre 2026, davanti a ogni altro modo in
cui le sue playlist erano state costruite prima. Il cane, per la
cronaca, ha opinioni forti sull'ordine dei brani e le esprime
lasciando la stanza quando un set va storto. L'assistente punta a
non dargli mai l'occasione.

## Origine

Il Freddy Method è nato da una vera pratica personale da DJ iniziata
nel novembre 2026: centinaia di set tra contesti rock, regionali,
serate con vino, concentrazione, jazz e dance, ciascuno giudicato dal
suo proprietario. Questo repo pubblica il metodo. Il profilo di
gusto, gli artisti e le playlist dell'autore restano privati, perché
i tuoi saranno diversi, ed è proprio questo il punto.

## Licenza

MIT. Vedi [LICENSE](LICENSE).
