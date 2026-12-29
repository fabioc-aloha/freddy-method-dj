# Freddy Method DJ

![Freddy Method DJ](assets/banner-freddy-method-dj.png)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

**Playlists em forma de jornada, criadas a partir da sua biblioteca, não das paradas.**

Freddy Method DJ é um conjunto de habilidades que transforma o Muse, o
assistente pessoal de IA da Meta, em um DJ com um método: ler a biblioteca
real e o perfil de gosto do dono, perguntar pelo contexto, construir uma
jornada em fases (uma âncora familiar, fases, um único pico, uma aterrissagem
suave), verificar cada escolha e aprender com o veredito. Cobre Spotify,
YouTube e Apple Music, além da habilidade de pesquisa que alimenta o
trabalho com vídeos.

Este é um projeto comunitário não oficial. Não é afiliado à Meta, ao
Spotify, ao YouTube ou à Apple, nem endossado por eles.

## Comece aqui: não é preciso conhecimento técnico

Não há nada para instalar manualmente. Copie este prompt, cole no seu
próprio Muse e responda às perguntas dele:

```text
Quero adotar as habilidades do Freddy Method DJ de
https://github.com/fabioc-aloha/freddy-method-dj

Leia o README e as pastas de habilidades. Primeiro, construa meu perfil de
gosto comigo: leia meus artistas e playlists salvos onde puder, e me
pergunte sobre os contextos em que escuto música. Depois adote as
habilidades de DJ um serviço por vez, começando pelo que eu mais uso.
Prepare cada conjunto como rascunho para minha aprovação antes de criar
qualquer coisa, verifique cada playlist lendo-a de volta depois de criá-la,
e me peça um veredito (amei, ok, pula) para que o próximo conjunto comece
mais inteligente.
```

Prefere um único serviço? Diga ao seu Muse qual; cada habilidade abaixo
funciona sozinha, e as três habilidades de DJ compartilham um único perfil
de gosto.

## O método

1. **Primeiro, o perfil de gosto.** Um perfil escrito dos artistas,
   contextos e vereditos do dono, construído a partir da biblioteca real
   dele e mantido atualizado. Cada conjunto começa lendo esse perfil.
2. **O contexto antes das faixas.** Um conjunto criado para o contexto
   errado fracassa mesmo com os artistas certos, então o DJ pergunta quando
   o contexto não é nomeado.
3. **Arco de jornada.** Uma âncora familiar abre, as fases se constroem, um
   único pico, uma aterrissagem suave. Conjuntos mistos têm limite de duas
   faixas por artista; jornadas, tributos e conjuntos de coorte podem
   ultrapassar esse limite.
4. **Escolhas exatas, verificadas.** Gravações exatas no Spotify, vídeos
   exatos no YouTube (oficiais em HD primeiro), correspondências exatas no
   Apple Music. Sem substituições silenciosas, nunca.
5. **Rascunho, aprovação, criação, releitura.** Nada é criado antes de o
   dono aprovar o rascunho; nada é dado como pronto até ter sido lido de
   volta.
6. **Vereditos se acumulam.** Amei, ok ou pula depois de cada conjunto,
   registrados no perfil de gosto. O décimo conjunto é mais inteligente que
   o primeiro porque os nove anteriores foram avaliados.

## As habilidades

| Habilidade | O que faz |
| --- | --- |
| [Spotify DJ](skills/spotify-dj/SKILL.md) | Conjuntos em forma de jornada a partir da biblioteca do Spotify do dono, reprodução no dispositivo dele, e a lição sobre playlists públicas e privadas |
| [YouTube DJ (VJ)](skills/youtube-dj/SKILL.md) | O gêmeo em vídeo: conjuntos de vídeos com rascunho primeiro, oficiais em HD primeiro, visibilidade oferecida em cada criação |
| [Apple Music DJ](skills/apple-music-dj/SKILL.md) | O espelho: conjuntos já comprovados transferidos faixa a faixa com correspondência exata, ordem preservada, verificados playlist por playlist |
| [YouTube Research](skills/youtube-research/SKILL.md) | Pesquisa no YouTube com a evidência primeiro: definir um objetivo, conferir as legendas dos candidatos, garimpar transcrições, citar marcas de tempo |

O modelo do perfil de gosto fica em
[skills/spotify-dj/references/taste-profile-template.md](skills/spotify-dj/references/taste-profile-template.md).
O seu Muse preenche esse modelo com você; o seu perfil já preenchido é seu
e nunca deve ficar em um repositório público.

## Projetos relacionados

- [Muse Toolbox](https://github.com/fabioc-aloha/muse-toolbox):
  rituais de manutenção, conectores personalizados, habilidades e padrões
  para o Muse, do mesmo autor. As habilidades de DJ estão catalogadas lá
  e vivem aqui.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  o framework de pensamento crítico para o Muse, do mesmo autor.
  A habilidade YouTube Research também é distribuída lá como uma
  habilidade exclusiva do Muse.

## Origem

O Freddy Method nasceu de uma prática real de DJ pessoal que começou em
novembro de 2026: centenas de conjuntos em contextos de rock, música
regional, noites de vinho, foco, jazz e dança, cada um avaliado pelo seu
dono. O método é o que este repositório publica. O perfil de gosto, os
artistas e as playlists do próprio autor ficam privados, porque os seus
serão diferentes, e é exatamente essa a ideia.

## Licença

MIT. Veja [LICENSE](LICENSE).
