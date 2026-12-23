# Kit de edición de video con IA

Pega un prompt en Claude Code y úsalo como editor de video en tu computadora. Le pasas un reel que te guste y copia su estilo. Le pasas una grabación y te la devuelve cortada, subtitulada y con gráficos.

El kit es gratis y todo corre en tu computadora. Solo necesitas [Claude Code](https://claude.com/claude-code). Funciona en Windows, macOS y Linux.

## 1. Instálalo

Abre Claude Code en cualquier carpeta y pega esto. Tarda unos minutos y ocupa unos 3 GB. Si se corta, pégalo otra vez y sigue donde quedó.

```text
Quiero que seas mi editor de video con este kit: https://github.com/FrancoEscob/toolkit-video-ia

Déjalo instalado y probado en esta computadora. No sé programar, así que hazlo tú y cuéntame en palabras sencillas qué vas haciendo.

1. Clónalo en la carpeta toolkit-video-ia, dentro de mi carpeta personal. Si no tengo Git, instálalo o baja el ZIP del repo. Si la carpeta ya existe, úsala y no borres nada.
2. Entra en esa carpeta, lee AGENTS.md y .claude/skills/herramientas/SKILL.md, y sigue "Primera instalación" hasta el final.
3. Te doy permiso para instalar todo lo que pide esa guía: Node.js, FFmpeg, el motor de video, el navegador de render, la transcripción y yt-dlp para bajar videos desde un enlace. Si algo pide mi contraseña, dame el comando y lo ejecuto yo.
4. No me digas que está listo hasta que pasen las pruebas. Si algo falla, prueba otra solución.
5. Al terminar, abre la galería de estilos en mi navegador, dime cómo volver otro día y pregúntame qué quiero hacer primero.
```

Queda una carpeta con todo ordenado:

```text
toolkit-video-ia/
├── proyectos/     tus videos, una carpeta por trabajo
├── referencias/   los reels y videos que te gustan
├── estilos/       106 estilos listos y los tuyos
├── recursos/      tu música, logos y tipografías
├── temporales/    pruebas
└── herramientas/  lo que usa Claude por dentro
```

## 2. Copia un estilo y edita

Abre Claude Code **dentro de la carpeta `toolkit-video-ia`**. Pega esto con tu enlace y tu video. Sirven enlaces de Instagram, TikTok y YouTube, y también archivos.

```text
Copia el estilo de este video: [PEGA EL ENLACE]
Guárdalo como "[NOMBRE DEL ESTILO]" para usarlo cuando quiera.

Después edita mi grabación con ese estilo: [ARRASTRA EL VIDEO O PEGA SU RUTA]
Es para [REELS / TIKTOK / YOUTUBE]. Quita silencios y muletillas, pon subtítulos y añade gráficos donde ayuden a entender.
Enséñame el resultado y espera mis cambios.
```

Si solo quieres copiar el estilo, borra la segunda parte. Con tres o más enlaces del mismo tipo de video, la copia sale mejor.

## Qué más puedes pedir

- «Saca los cinco mejores clips de este podcast. Enséñame primero cuáles elegirías.»
- «Hazme una animación de 20 segundos que explique el interés compuesto, con el estilo de pizarra de tiza.»
- «En el segundo 12, haz que la cifra entre justo cuando la digo.»
- «Mezcla el ritmo de este reel con los colores de mi marca.»
- «Pásame los subtítulos y las capas para retocarlo en Premiere.»

## Estilos incluidos

![Muestras de 99 estilos](estilos/vista-general.jpg)

Hay 99 estilos inspirados en Lemo-Opuscar, con imagen y clip de muestra, y 7 básicos para videos hablados, clases y ventas. Para elegir, abre `estilos/galeria.html` después de instalar o mira el [índice](estilos/INDICE.md). Cada estilo es una ficha `FRAME.md` con colores, tipografía, subtítulos, ritmo, movimiento y sonido.

## Qué trae por dentro

| Guía | Para qué |
| --- | --- |
| [`edicion`](.claude/skills/edicion/SKILL.md) | Montar, subtitular, animar, retomar y corregir |
| [`crear-estilo`](.claude/skills/crear-estilo/SKILL.md) | Copiar, crear o mezclar estilos |
| [`clips`](.claude/skills/clips/SKILL.md) | Encontrar y cortar los mejores momentos de algo largo |
| [`recursos`](.claude/skills/recursos/SKILL.md) | Conseguir imágenes, música, tipografías y 3D |
| [`entrega`](.claude/skills/entrega/SKILL.md) | Preparar editables para Premiere, Resolve u otra persona |
| [`herramientas`](.claude/skills/herramientas/SKILL.md) | Instalar, actualizar y arreglar |

Claude elige la guía según lo que le pidas. Otros agentes que lean `AGENTS.md`, como Codex, también pueden usarlas.

El montaje usa [FFmpeg](https://ffmpeg.org) y [HyperFrames](https://github.com/heygen-com/hyperframes). La transcripción usa Parakeet y los enlaces se bajan con [yt-dlp](https://github.com/yt-dlp/yt-dlp). Para actualizar, dile a Claude «actualiza el kit».

## Licencia

Las guías y las herramientas son [MIT](LICENSE). Úsalas, cámbialas y compártelas.

Los 99 estilos de `estilos/lemo/` son adaptaciones inspiradas en [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar), de Lemomo (LemoLab), hechas a partir de sus metadatos y código [MIT](licencias/lemo-opuscar-MIT.txt), con textos y muestras propios. `83-memphis-diorama` parte de un estilo de EianLu y `85-crayon-world`, de uno de 2nd1st. Conserva ese crédito si los redistribuyes.

HyperFrames, FFmpeg, Parakeet y yt-dlp se descargan de su fuente y tienen sus propias licencias. Copiar el estilo de un video no da derecho a usar sus imágenes ni su música.
