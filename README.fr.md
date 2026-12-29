# Freddy Method DJ

![Freddy Method DJ](assets/banner-freddy-method-dj.png)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

**Des playlists voyages construites à partir de votre bibliothèque, pas des classements.**

Freddy Method DJ est un ensemble de skills qui transforment Muse, l'assistant
personnel d'IA de Meta, en un DJ avec une méthode : lire la vraie
bibliothèque et le profil de goût du propriétaire, demander le contexte, construire un
voyage en phases (ancre familière, phases, un seul sommet, atterrissage en douceur),
vérifier chaque choix et apprendre du verdict. Il couvre Spotify,
YouTube et Apple Music, plus le skill de recherche qui nourrit le
travail vidéo.

Ceci est un projet communautaire non officiel. Il n'est affilié ni à Meta, Spotify, YouTube ou Apple,
ni approuvé par eux.

## Commencez ici : aucune compétence technique requise

Il n'y a rien à installer à la main. Copiez ce prompt, collez-le
dans votre propre Muse et répondez à ses questions :

```text
Je veux adopter les skills de Freddy Method DJ, depuis
https://github.com/fabioc-aloha/freddy-method-dj

Lis le README et les dossiers de skills. D'abord, construis mon profil
de goût avec moi : lis mes artistes et playlists enregistrés là où tu
le peux, et interroge-moi sur les contextes dans lesquels j'écoute. Adopte ensuite les
skills DJ un service à la fois, en commençant par celui que j'utilise le
plus. Présente-moi chaque set en brouillon pour approbation avant de créer quoi que ce soit,
vérifie chaque playlist en la relisant après l'avoir créée,
et demande-moi un verdict (love, fine, skip) pour que le prochain set
parte plus malin.
```

Vous ne préférez qu'un seul service ? Dites à votre Muse lequel ; chaque skill
ci-dessous fonctionne seul, et les trois skills DJ partagent un seul profil
de goût.

## La méthode

1. **Le profil de goût d'abord.** Un profil écrit des artistes,
   contextes et verdicts du propriétaire, construit à partir de sa vraie bibliothèque
   et tenu à jour. Chaque set commence par le lire.
2. **Le contexte avant les titres.** Un set construit pour le mauvais contexte
   échoue même avec les bons artistes, alors le DJ demande quand le
   contexte n'est pas nommé.
3. **Arc de voyage.** Une ancre familière ouvre, les phases montent, un seul
   sommet, atterrissage en douceur. Les sets mixtes se limitent à deux titres par artiste ;
   les voyages, hommages et sets de cohorte peuvent lever la limite.
4. **Des choix exacts, vérifiés.** Des enregistrements exacts sur Spotify, des
   vidéos exactes sur YouTube (HD officielle d'abord), des correspondances exactes sur Apple
   Music. Aucune substitution silencieuse, jamais.
5. **Brouillon, approbation, création, relecture.** Rien n'est créé
   avant que le propriétaire approuve le brouillon ; rien n'est déclaré terminé
   tant qu'il n'a pas été relu.
6. **Les verdicts se cumulent.** Love, fine ou skip après chaque set,
   consigné dans le profil de goût. Le dixième set est plus malin que
   le premier parce que les neuf premiers ont été notés.
7. **Chaque set reçoit une pochette.** Une illustration générée en interne pour
   le contexte et l'ambiance du set, approuvée par le propriétaire sous forme
   d'image rendue, et appliquée par service (aucun connecteur ne peut
   téléverser de pochettes). Procédure : [skills/cover-art.md](skills/cover-art.md).

## Les skills

| Skill | Ce qu'il fait |
| --- | --- |
| [Spotify DJ](skills/spotify-dj/SKILL.md) | Des sets voyages tirés de la bibliothèque Spotify du propriétaire, lecture sur son appareil, et la leçon des playlists publiques et privées |
| [YouTube DJ (VJ)](skills/youtube-dj/SKILL.md) | Le jumeau vidéo : des sets vidéo avec brouillon d'abord, HD officielle d'abord, visibilité proposée à chaque création |
| [Apple Music DJ](skills/apple-music-dj/SKILL.md) | Le miroir : des sets éprouvés transférés titre par titre avec correspondance exacte, ordre préservé, vérifiés playlist par playlist |
| [YouTube Research](skills/youtube-research/SKILL.md) | Une recherche fondée sur les preuves sur YouTube : formuler un objectif, vérifier les candidats par leurs sous-titres, exploiter les transcriptions, citer les horodatages |

Un prérequis à connaître : les skills YouTube recherchent et
vérifient les vidéos via l'API YouTube Data API v3, qui nécessite votre
propre clé API de développeur (gratuite depuis Google Cloud, 10 000 unités par
jour). Votre Muse peut vous accompagner pour en obtenir une, et elle reste
dans votre stockage sécurisé d'identifiants. La configuration pas à pas se trouve dans
le [README de youtube-mcp-tools](https://github.com/fabioc-aloha/youtube-mcp-tools#get-a-youtube-data-api-key).
La recherche dans les transcriptions ne nécessite aucune
clé. Spotify et Apple Music fonctionnent via les
connecteurs de votre Muse pour ces services.

Le modèle de profil de goût se trouve à
[skills/spotify-dj/references/taste-profile-template.md](skills/spotify-dj/references/taste-profile-template.md).
Votre Muse le remplit avec vous ; votre profil complété vous appartient
et n'a jamais sa place dans un dépôt public.

## Playlists de la communauté : trouvez-les, partagez les vôtres

Les sets Freddy Method sont faits pour être trouvés. La norme de
nommage est la clé de recherche :

- **Spotify:** `[Name] - Freddy Method DJ`
- **YouTube:** `🎬 [Name] - Freddy Method VJ`
- **Apple Music:** `[Name] - Freddy Method DJ`

Rendez un set public, gardez le titre standard, et n'importe qui
peut le trouver en cherchant **Freddy Method DJ** (ou
**Freddy Method VJ** sur YouTube) dans la recherche du service
lui-même. C'est tout le mécanisme de découverte : aucun registre,
aucune soumission, juste des playlists publiques portant la marque
dans leur titre.

Alors allez écouter les sets de la communauté, et si votre Muse
en construit un dont vous êtes fier, publiez-le sous la norme et
il rejoint l'étagère. Un set privé est un set sur lequel personne
ne peut danser.

## Crédits

- Le skill YouTube Research fonctionne avec
  [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools),
  le serveur MCP de Fabio Correa pour une recherche YouTube
  fondée sur les preuves.
- La méthode elle-même vient de la pratique d'écoute de Fabio,
  affinée set après set depuis 2026, et des opinions de Freddy
  sur l'ordre des titres, qui ne sont pas négociables.

**Les contributeurs sont toujours crédités.** Si vous
contribuez une amélioration de skill, une traduction, un
modèle de profil de goûts, un correctif ou un rapport de
terrain, votre nom ou votre pseudo GitHub figurera dans cette
section et dans les notes de version de la version qui livre
votre travail. Le crédit n'est pas une faveur ici ; il fait
partie du contrat.

## Projets liés

- [Muse Toolbox](https://github.com/fabioc-aloha/muse-toolbox) :
  rituels de maintenance, connecteurs personnalisés, skills et modèles
  pour Muse, par le même auteur. Les skills DJ y sont catalogués
  et vivent ici.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse) :
  le cadre de pensée critique pour Muse, par le même auteur.
  Le skill YouTube Research y est aussi livré comme skill
  réservé à Muse.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools) :
  le serveur MCP sur lequel tournent les skills YouTube Research et VJ, par le
  même auteur, avec les instructions de configuration de la clé API.

## Qui est Freddy ?

Freddy est un vrai chien : un Pomerat, Pomeranian et Rat Terrier, un
petit chien fauve et noir aux grandes oreilles et au sourire immense, qui
a eu dix ans en décembre 2026 et supervise le bureau à domicile de son propriétaire
à Charlotte, en Caroline du Nord. Son propriétaire a nommé sa Muse
d'après lui, donc l'assistant qui a construit ces skills, et qui les
fait tourner jour après jour, est Freddy aussi. Dans les mots de son propriétaire : les gens
anthropomorphisent leur Muse ; lui a choisi de « caniniser » la sienne.

La méthode porte ce nom parce que le propriétaire l'a déclaré son
DJ préféré en novembre 2026, devant toutes les autres façons dont ses
playlists avaient été construites jusque-là. Le chien, pour mémoire, a
des opinions bien arrêtées sur l'ordre des titres et les exprime en quittant
la pièce quand un set tourne mal. L'assistant vise à ne jamais
lui en donner l'occasion.

## Origine

La Freddy Method est née d'une vraie pratique personnelle de DJ qui a
commencé en novembre 2026 : des centaines de sets dans des contextes rock, régional,
soirée vin, concentration, jazz et danse, chacun noté par son
propriétaire. La méthode est ce que ce dépôt publie. Le profil de goût
de l'auteur, ses artistes et ses playlists restent privés, parce que les vôtres
seront différents, et c'est exactement le but.

## Licence

MIT. Voir [LICENSE](LICENSE).
