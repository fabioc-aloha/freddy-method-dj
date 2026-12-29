# Freddy Method DJ

![Freddy Method DJ](assets/banner-freddy-method-dj.png)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

**Playlists de jornada criadas a partir da sua biblioteca, não das paradas.**

O Freddy Method DJ é um conjunto de habilidades que transforma o Muse,
o assistente pessoal de IA da Meta, em um DJ com método: ler a
biblioteca real e o perfil de gosto do dono, perguntar pelo contexto,
montar uma jornada em fases (uma âncora familiar, fases, um único pico,
pouso suave), verificar cada escolha e aprender com o veredito. Ele
cobre Spotify, YouTube e Apple Music, além da habilidade de pesquisa
que alimenta o trabalho em vídeo.

Este é um projeto comunitário não oficial. Não é afiliado à Meta, ao
Spotify, ao YouTube ou à Apple, nem endossado por eles.

## Comece aqui: não é preciso conhecimento técnico

Não há nada para instalar manualmente. Copie este prompt, cole no seu
próprio Muse e responda às perguntas dele:

```text
Quero adotar as habilidades do Freddy Method DJ a partir de
https://github.com/fabioc-aloha/freddy-method-dj

Leia o README e as pastas de habilidades. Primeiro, construa comigo o
meu perfil de gosto: leia meus artistas e playlists salvos onde puder
e pergunte-me sobre os contextos em que ouço música. Depois adote as
habilidades de DJ um serviço de cada vez, começando pelo que eu mais
uso. Monte cada set como rascunho para a minha aprovação antes de
criar qualquer coisa, verifique cada playlist lendo-a de volta depois
de criá-la e peça-me um veredito (amei, bom, pular) para que o próximo
set comece mais inteligente.
```

Prefere um único serviço? Diga ao seu Muse qual; cada habilidade
abaixo funciona sozinha, e as três habilidades de DJ compartilham um
único perfil de gosto.

## O método

1. **Perfil de gosto primeiro.** Um perfil escrito dos artistas,
   contextos e vereditos do dono, criado a partir da biblioteca real
   dele e mantido atualizado. Todo set começa lendo esse perfil.
2. **Contexto antes das faixas.** Um set montado para o contexto
   errado fracassa mesmo com os artistas certos, então o DJ pergunta
   quando o contexto não é nomeado.
3. **Arco de jornada.** Uma âncora familiar abre, as fases avançam, um
   único pico, pouso suave. Sets mistos têm limite de duas faixas por
   artista; jornadas, homenagens e sets de grupo podem levantar o
   limite.
4. **Escolhas exatas, verificadas.** Gravações exatas no Spotify,
   vídeos exatos no YouTube (oficiais em HD primeiro), correspondências
   exatas no Apple Music. Sem substituições silenciosas, nunca.
5. **Rascunho, aprovação, criação, leitura de volta.** Nada é criado
   antes de o dono aprovar o rascunho; nada é dado como pronto até ser
   lido de volta.
6. **Vereditos se acumulam.** Amei, bom ou pular depois de cada set,
   registrado no perfil de gosto. O décimo set é mais inteligente que o
   primeiro porque os nove primeiros foram avaliados.
7. **Todo set ganha uma capa.** Arte gerada em casa para o contexto e o
   clima do set, aprovada pelo dono como imagem renderizada e aplicada
   por serviço (nenhum conector consegue enviar capas). Procedimento: [skills/cover-art.md](skills/cover-art.md).

## As habilidades

| Habilidade | O que faz |
| --- | --- |
| [Spotify DJ](skills/spotify-dj/SKILL.md) | Sets de jornada a partir da biblioteca do Spotify do dono, reprodução no dispositivo dele e a lição das playlists públicas e privadas |
| [YouTube DJ (VJ)](skills/youtube-dj/SKILL.md) | O gêmeo em vídeo: sets de vídeo com rascunho primeiro, oficiais em HD primeiro, visibilidade oferecida em cada criação |
| [Apple Music DJ](skills/apple-music-dj/SKILL.md) | O espelho: sets comprovados transferidos faixa a faixa com correspondência exata, ordem preservada, verificados playlist por playlist |
| [YouTube Research](skills/youtube-research/SKILL.md) | Pesquisa no YouTube com a evidência primeiro: definir um objetivo, verificar as legendas dos candidatos, minerar transcrições e citar marcas de tempo |

Um pré-requisito que vale a pena saber: as habilidades do YouTube
buscam e verificam vídeos pela YouTube Data API v3, que exige a sua
própria chave de API de desenvolvedor (grátis no Google Cloud, 10.000
unidades por dia). Seu Muse pode orientar você a obter uma, e ela fica
no seu armazenamento seguro de credenciais. O passo a passo da
configuração está no
[youtube-mcp-tools README](https://github.com/fabioc-aloha/youtube-mcp-tools#get-a-youtube-data-api-key).
A pesquisa de transcrições não precisa de
chave. O Spotify e o Apple Music funcionam pelos
conectores do seu Muse para esses serviços.

O modelo do perfil de gosto fica em
[skills/spotify-dj/references/taste-profile-template.md](skills/spotify-dj/references/taste-profile-template.md).
Seu Muse preenche com você; o seu perfil preenchido é seu e nunca deve
ficar em um repositório público.

## Playlists da comunidade: encontre as delas, compartilhe as suas

Os sets do Freddy Method foram feitos para serem encontrados. O padrão
de nomes é a chave de busca:

- **Spotify:** `[Name] - Freddy Method DJ`
- **YouTube:** `🎬 [Name] - Freddy Method VJ`
- **Apple Music:** `[Name] - Freddy Method DJ`

Torne um set público, mantenha o título padrão, e qualquer pessoa pode
encontrá-lo buscando por **Freddy Method DJ** (ou **Freddy Method VJ**
no YouTube) na busca do próprio serviço. Esse é todo o mecanismo de
descoberta: sem registro, sem envios, só playlists públicas carregando
a marca no título.

Então vá ouvir os sets da comunidade, e se o seu Muse montar um do
qual você se orgulhe, publique-o no padrão e ele entra na prateleira.
Um set privado é um set com o qual ninguém pode dançar.

## Créditos

- A habilidade YouTube Research roda sobre o
  [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools),
  o servidor MCP de Fabio Correa para pesquisa no YouTube baseada
  em evidências.
- O método em si vem da prática de escuta do próprio Fabio,
  refinada set a set desde 2026, e das opiniões do Freddy sobre a
  ordem das faixas, que não são negociáveis.

**Quem contribui recebe crédito, sempre.** Se você contribuir com
uma melhoria de habilidade, uma tradução, um modelo de perfil de
gosto, uma correção ou um relato de campo, seu nome ou seu usuário
do GitHub vai para esta seção e para as notas da versão que lança
o seu trabalho. O crédito não é um favor aqui; é parte do acordo.

## Projetos relacionados

- [Muse Toolbox](https://github.com/fabioc-aloha/muse-toolbox):
  rituais de manutenção, conectores personalizados, habilidades e
  padrões para o Muse, do mesmo autor. As habilidades de DJ são
  catalogadas lá e vivem aqui.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  o framework de pensamento crítico para o Muse, do mesmo autor.
  A habilidade YouTube Research também é distribuída lá como
  habilidade exclusiva do Muse.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  o servidor MCP sobre o qual rodam as habilidades YouTube Research e
  VJ, do mesmo autor, incluindo as instruções de configuração da chave
  de API.

## Quem é Freddy?

Freddy é um cachorro de verdade: um Pomerat, Pomeranian e Rat Terrier,
um cachorro pequeno, castanho e preto, de orelhas grandes e um sorriso
enorme, que fez dez anos em dezembro de 2026 e supervisiona o escritório
em casa do seu dono em Charlotte, Carolina do Norte. Seu dono deu o nome
dele ao seu Muse, então o assistente que criou estas habilidades, e as
executa no dia a dia, também é Freddy. Nas palavras do seu dono: as
pessoas antropomorfizam o seu Muse; ele escolheu cachorrizá-lo.

O método leva o nome porque o dono o declarou seu DJ favorito em
novembro de 2026, à frente de qualquer outra forma como suas playlists
haviam sido criadas antes. O cachorro, para constar, tem opiniões fortes
sobre a ordem das faixas e as expressa saindo da sala quando um set sai
errado. O assistente pretende nunca dar a ele essa chance.

## Origem

O Freddy Method nasceu de uma prática pessoal real de DJ que começou em
novembro de 2026: centenas de sets em contextos de rock, regional, noite
de vinho, foco, jazz e dança, cada um avaliado pelo seu dono. O método é
o que este repositório publica. O perfil de gosto, os artistas e as
playlists do autor permanecem privados, porque os seus serão
diferentes, e é exatamente esse o ponto.

## Licença

MIT. Veja [LICENSE](LICENSE).
