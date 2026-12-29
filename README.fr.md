# Freddy Method DJ

![Freddy Method DJ](assets/banner-freddy-method-dj.svg)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

**Des playlists en voyage, construites à partir de votre bibliothèque, pas des classements.**

Freddy Method DJ est un ensemble de skills qui transforment
Muse, l'assistant personnel d'IA de Meta, en un DJ doté d'une
méthode : lire la bibliothèque réelle et le profil de goûts du
propriétaire, demander le contexte, construire un voyage en
phases (point d'ancrage familier, phases, un seul sommet,
atterrissage en douceur), vérifier chaque choix et apprendre du
verdict. Il couvre Spotify, YouTube et Apple Music, ainsi que le
skill de recherche qui alimente le travail vidéo.

Ceci est un projet communautaire non officiel. Il n'est ni
affilié à Meta, Spotify, YouTube ou Apple, ni approuvé par eux.

## Commencer ici : aucune compétence technique requise

Il n'y a rien à installer à la main. Copiez ce prompt, collez-le
dans votre propre Muse et répondez à ses questions :

```text
Je veux adopter les skills Freddy Method DJ depuis
https://github.com/fabioc-aloha/freddy-method-dj

Lisez le README et les dossiers de skills. D'abord, construisez
mon profil de goûts avec moi : lisez mes artistes et playlists
enregistrés là où vous le pouvez, et interrogez-moi sur les
contextes dans lesquels j'écoute. Adoptez ensuite les skills de
DJ un service à la fois, en commençant par celui que j'utilise
le plus. Soumettez chaque set à mon approbation avant de créer
quoi que ce soit, vérifiez chaque playlist en la relisant après
l'avoir créée, et demandez-moi un verdict (love, fine, skip)
pour que le prochain set parte plus intelligent.
```

Vous préférez un seul service ? Dites à votre Muse lequel ;
chaque skill ci-dessous fonctionne seul, et les trois skills de
DJ partagent un même profil de goûts.

## La méthode

1. **Le profil de goûts d'abord.** Un profil écrit des artistes,
   des contextes et des verdicts du propriétaire, construit à
   partir de sa bibliothèque réelle et tenu à jour. Chaque set
   commence par le lire.
2. **Le contexte avant les titres.** Un set construit pour le
   mauvais contexte échoue même avec les bons artistes, alors
   le DJ pose la question quand le contexte n'est pas nommé.
3. **L'arc du voyage.** Un point d'ancrage familier ouvre, les
   phases montent, un seul sommet, atterrissage en douceur. Les
   sets mixtes sont limités à deux titres par artiste ; les
   voyages, hommages et sets de cohorte peuvent lever cette
   limite.
4. **Des choix exacts, vérifiés.** Des enregistrements exacts
   sur Spotify, des vidéos exactes sur YouTube (HD et officielles
   d'abord), des correspondances exactes sur Apple Music.
   Aucune substitution silencieuse, jamais.
5. **Brouillon, approbation, création, relecture.** Rien n'est
   créé avant que le propriétaire approuve le brouillon ; rien
   n'est déclaré terminé avant d'avoir été relu.
6. **Les verdicts s'accumulent.** Love, fine ou skip après
   chaque set, consigné dans le profil de goûts. Le dixième set
   est plus intelligent que le premier parce que les neuf
   premiers ont été notés.

## Les skills

| Skill | Ce qu'il fait |
| --- | --- |
| [Spotify DJ](skills/spotify-dj/SKILL.md) | Des sets en voyage à partir de la bibliothèque Spotify du propriétaire, la lecture sur son appareil, et la leçon sur les playlists publiques et privées |
| [YouTube DJ (VJ)](skills/youtube-dj/SKILL.md) | Le jumeau vidéo : des sets vidéo avec brouillon d'abord, HD et officiel d'abord, la visibilité proposée à chaque création |
| [Apple Music DJ](skills/apple-music-dj/SKILL.md) | Le miroir : des sets éprouvés transférés titre par titre avec correspondance exacte, ordre préservé, vérification par playlist |
| [YouTube Research](skills/youtube-research/SKILL.md) | Une recherche sur YouTube fondée d'abord sur les preuves : formuler un objectif, vérifier les candidats par leurs sous-titres, exploiter les transcriptions, citer les horodatages |

Le modèle de profil de goûts se trouve dans
[skills/spotify-dj/references/taste-profile-template.md](skills/spotify-dj/references/taste-profile-template.md).
Votre Muse le remplit avec vous ; votre profil rempli vous
appartient et n'a jamais sa place dans un dépôt public.

## Projets liés

- [Muse Toolbox](https://github.com/fabioc-aloha/muse-toolbox) :
  rituels de maintenance, connecteurs personnalisés, skills et
  modèles pour Muse, par le même auteur. Les skills de DJ y
  sont catalogués et vivent ici.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse) :
  le cadre de pensée critique pour Muse, par le même auteur.
  Le skill YouTube Research y est également livré comme skill
  muse-only.

## Origine

La Freddy Method est née d'une véritable pratique personnelle
de DJ commencée en novembre 2026 : des centaines de sets dans
les contextes rock, régional, soirée vin, concentration, jazz
et danse, chacun noté par son propriétaire. Ce dépôt publie la
méthode. Le profil de goûts, les artistes et les playlists de
l'auteur restent privés, parce que les vôtres seront
différents, et c'est exactement le but.

## Licence

MIT. Voir [LICENSE](LICENSE).
