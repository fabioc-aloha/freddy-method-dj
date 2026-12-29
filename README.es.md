# Freddy Method DJ

![Freddy Method DJ](assets/banner-freddy-method-dj.png)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

**Listas de reproducción con recorrido, creadas desde tu biblioteca, no desde las listas de éxitos.**

Freddy Method DJ es un conjunto de habilidades que convierten a Muse,
el asistente personal de IA de Meta, en un DJ con método: leer la
biblioteca real y el perfil de gustos del propietario, preguntar por el
contexto, construir un recorrido por fases (un ancla familiar, fases,
un único pico, un aterrizaje suave), verificar cada elección y aprender
del veredicto. Cubre Spotify, YouTube y Apple Music, además de la
habilidad de investigación que alimenta el trabajo en video.

Este es un proyecto comunitario no oficial. No está afiliado a Meta,
Spotify, YouTube ni Apple, ni cuenta con su respaldo.

## Empieza aquí: no necesitas conocimientos técnicos

No hay nada que instalar a mano. Copia este prompt, pégalo en tu
propio Muse y responde a sus preguntas:

```text
Quiero adoptar las habilidades de Freddy Method DJ desde
https://github.com/fabioc-aloha/freddy-method-dj

Lee el README y las carpetas de habilidades. Primero, construye
conmigo mi perfil de gustos: lee mis artistas y listas guardados donde
puedas, y pregúntame por los contextos en los que escucho música.
Después adopta las habilidades de DJ de un servicio a la vez,
empezando por el que más uso. Prepara cada sesión en borrador para mi
aprobación antes de crear nada, verifica cada lista leyéndola de nuevo
después de crearla y pídeme un veredicto (me encanta, bien, saltar)
para que la próxima sesión empiece con más acierto.
```

¿Prefieres un solo servicio? Dile a tu Muse cuál; cada habilidad
siguiente funciona por su cuenta, y las tres habilidades de DJ
comparten un mismo perfil de gustos.

## El método

1. **Primero, el perfil de gustos.** Un perfil escrito de los artistas,
   contextos y veredictos del propietario, creado a partir de su
   biblioteca real y mantenido al día. Cada sesión empieza leyéndolo.
2. **El contexto antes que las canciones.** Una sesión creada para el
   contexto equivocado fracasa incluso con los artistas correctos, así
   que el DJ pregunta cuando no se nombra el contexto.
3. **Arco de recorrido.** Abre un ancla familiar, las fases avanzan,
   un único pico, aterrizaje suave. Las sesiones mixtas se limitan a
   dos canciones por artista; los recorridos, homenajes y sesiones de
   grupo pueden levantar el límite.
4. **Elecciones exactas, verificadas.** Grabaciones exactas en Spotify,
   videos exactos en YouTube (primero los oficiales en HD),
   coincidencias exactas en Apple Music. Sin sustituciones silenciosas,
   nunca.
5. **Borrador, aprobación, creación, relectura.** Nada se crea antes
   de que el propietario apruebe el borrador; nada se da por hecho
   hasta haberlo leído de nuevo.
6. **Los veredictos se acumulan.** Me encanta, bien o saltar después de
   cada sesión, registrado en el perfil de gustos. La décima sesión es
   más inteligente que la primera porque las nueve primeras recibieron
   nota.
7. **Cada sesión tiene su portada.** Arte generado en casa para el
   contexto y el ambiente de la sesión, aprobado por el propietario
   como imagen renderizada y aplicado según el servicio (ningún
   conector puede subir portadas). Procedimiento: [skills/cover-art.md](skills/cover-art.md).

## Las habilidades

| Habilidad | Qué hace |
| --- | --- |
| [Spotify DJ](skills/spotify-dj/SKILL.md) | Sesiones con recorrido desde la biblioteca de Spotify del propietario, reproducción en su dispositivo y la lección de las listas públicas y privadas |
| [YouTube DJ (VJ)](skills/youtube-dj/SKILL.md) | El gemelo en video: sesiones en video con borrador primero, primero los oficiales en HD, visibilidad ofrecida en cada creación |
| [Apple Music DJ](skills/apple-music-dj/SKILL.md) | El espejo: sesiones probadas transferidas canción a canción con coincidencias exactas, orden conservado y verificación lista por lista |
| [YouTube Research](skills/youtube-research/SKILL.md) | Investigación de YouTube con la evidencia primero: definir un objetivo, comprobar los subtítulos de los candidatos, extraer transcripciones y citar marcas de tiempo |

Un requisito previo que vale la pena conocer: las habilidades de
YouTube buscan y verifican videos a través de la YouTube Data API v3,
que necesita tu propia clave de API de desarrollador (gratis en Google
Cloud, 10.000 unidades al día). Tu Muse puede guiarte para obtenerla,
y permanece en tu almacenamiento seguro de credenciales. La
configuración paso a paso está en el
[youtube-mcp-tools README](https://github.com/fabioc-aloha/youtube-mcp-tools#get-a-youtube-data-api-key).
La investigación de transcripciones no necesita
clave. Spotify y Apple Music funcionan a través de los
conectores de tu Muse para esos servicios.

La plantilla del perfil de gustos está en
[skills/spotify-dj/references/taste-profile-template.md](skills/spotify-dj/references/taste-profile-template.md).
Tu Muse la rellena contigo; tu perfil ya rellenado es tuyo y nunca
debe estar en un repositorio público.

## Listas de la comunidad: encuéntralas, comparte las tuyas

Las sesiones de Freddy Method están hechas para que se las encuentre.
El estándar de nombres es la clave de búsqueda:

- **Spotify:** `[Name] - Freddy Method DJ`
- **YouTube:** `🎬 [Name] - Freddy Method VJ`
- **Apple Music:** `[Name] - Freddy Method DJ`

Haz pública una sesión, mantén el título estándar, y cualquiera podrá
encontrarla buscando **Freddy Method DJ** (o **Freddy Method VJ** en
YouTube) en la búsqueda del propio servicio. Ese es todo el mecanismo
de descubrimiento: sin registro, sin envíos, solo listas públicas que
llevan la marca en el título.

Así que ve a escuchar las sesiones de la comunidad, y si tu Muse crea
una de la que estés orgulloso, publícala con el estándar y se sumará a
la estantería. Una sesión privada es una sesión con la que nadie puede
bailar.

## Créditos

- La habilidad YouTube Research funciona sobre
  [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools),
  el servidor MCP de Fabio Correa para la investigación de YouTube
  basada en evidencia.
- El método en sí viene de la práctica de escucha del propio
  Fabio, refinada sesión a sesión desde 2026, y de las opiniones
  de Freddy sobre el orden de las pistas, que no son negociables.

**Quienes contribuyen reciben crédito, siempre.** Si aportas una
mejora a una habilidad, una traducción, una plantilla de perfil
de gustos, una corrección o un informe de campo, tu nombre o tu
usuario de GitHub va en esta sección y en las notas de la versión
que incluye tu trabajo. El crédito no es un favor aquí; es parte
del trato.

## Proyectos relacionados

- [Muse Toolbox](https://github.com/fabioc-aloha/muse-toolbox):
  rituales de mantenimiento, conectores personalizados, habilidades y
  patrones para Muse, del mismo autor. Las habilidades de DJ están
  catalogadas allí y viven aquí.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  el marco de pensamiento crítico para Muse, del mismo autor.
  La habilidad YouTube Research también se distribuye allí como
  habilidad exclusiva de Muse.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  el servidor MCP sobre el que funcionan las habilidades YouTube
  Research y VJ, del mismo autor, con las instrucciones de
  configuración de la clave de API.

## ¿Quién es Freddy?

Freddy es un perro de verdad: un Pomerat, Pomeranian y Rat Terrier, un
perro pequeño de color canela y negro, con orejas grandes y una sonrisa
enorme, que cumplió diez años en diciembre de 2026 y supervisa la
oficina en casa de su propietario en Charlotte, Carolina del Norte. Su
propietario le puso su nombre a su Muse, así que el asistente que creó
estas habilidades, y las usa a diario, también es Freddy. En palabras
de su propietario: la gente antropomorfiza a su Muse; él eligió perrizarlo.

El método lleva el nombre porque el propietario lo declaró su DJ
favorito en noviembre de 2026, por delante de cualquier otra forma en
que se habían creado sus listas antes. El perro, que conste, tiene
opiniones firmes sobre el orden de las canciones y las expresa
saliendo de la habitación cuando una sesión sale mal. El asistente se
propone no darle nunca la oportunidad.

## Origen

El Freddy Method nació de una práctica personal real de DJ que empezó
en noviembre de 2026: cientos de sesiones en contextos de rock,
regional, velada con vino, concentración, jazz y baile, cada una
calificada por su propietario. El método es lo que publica este
repositorio. El perfil de gustos, los artistas y las listas del autor
permanecen privados, porque los tuyos serán distintos, y de eso se
trata.

## Licencia

MIT. Consulta [LICENSE](LICENSE).
