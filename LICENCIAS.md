# Recursos de terceros

| Recurso | Origen | Licencia | Uso en el juego |
| --- | --- | --- | --- |
| Mapa de Alicante | OpenStreetMap, © colaboradores de OpenStreetMap | ODbL 1.0 | Calles, edificios, zonas verdes y nombres, convertidos a `assets/city.json` |
| Personajes y sus animaciones | Microsoft Rocketbox Avatar Library (github.com/microsoft/Microsoft-Rocketbox) | MIT | Modelos y texturas de `assets/av/`; la mayoría de los clips de `assets/anims.bin` |
| Capturas de movimiento | Base de datos de captura de movimiento de la Universidad Carnegie Mellon (mocap.cs.cmu.edu) | Uso libre, con mención | Golpes, caídas, levantarse, apuntar, forcejeos y, desde la 4.14, los saltos |
| Voces de radio | Piper (github.com/rhasspy/piper), voz «davefx» | CC0 | Voz del agente |
| Voces de radio | Piper, voz «sharvard», entrenada con el corpus Sharvard (datashare.ed.ac.uk/handle/10283/574) | CC BY 3.0 | Voces de la Sala y del Jefe de Turno |
| Motor gráfico | three.js r128 | MIT | Incluido en `game.js` |
| Tipografías Teko y Barlow Condensed | Google Fonts, paquetes @fontsource/teko y @fontsource/barlow-condensed | SIL Open Font License 1.1 (textos en `assets/fonts/`) | Titulares, marcador e interfaz; van dentro del juego y no se descargan de internet |
| Texturas de suelo, piedra, corteza, cielo y entorno (`assets/v3/`) | Vienen de la versión 3.3 | **Sin comprobar** | Asfalto, acera, losas, piedra, corteza, cielo y reflejos; desde la 4.9 también parqué, mármol y baldosa de los interiores (`in_*_d.jpg`) |
| Caballo de la fuente de Luceros (`assets/v3/horse.json`) | Viene de la versión 3.3 | **Sin comprobar** | Figuras de la fuente |

Mención que pide la base de datos de CMU: los datos de movimiento se obtuvieron de mocap.cs.cmu.edu; la base de datos se creó con financiación de la NSF, EIA-0196217.

De las dos últimas filas no he podido comprobar en esta entrega de dónde salieron ni con qué licencia: en la 3.3 no quedó anotado. Para el reparto entre conocidos no cambia nada; antes de cualquier difusión pública hay que localizar su origen o sustituirlas.

El uniforme se dibuja con `tools/uniforme.py` sobre dos modelos de Rocketbox (`pol_m_b.jpg`, `pol_f_b.jpg`), y la gorra, el cuello, el cinturón y lo que cuelga de él, los bolsillos y las botas son geometría propia (`src/chars/uniforme.js`). El coche patrulla es un todocamino de diseño propio (`src/world/patrulla.js`): no reproduce ningún modelo comercial ni lleva marca. El escudo, el parche y la rotulación también son dibujos propios: no se usan el emblema oficial ni el logotipo de la Policía Nacional. Desde la 4.14, los uniformes de los dos sanitarios (`sam_m_b.jpg` y `sam_f_b.jpg`) son también texturas repintadas sobre modelos de Rocketbox, y la ambulancia y la camilla son geometría propia.

Estas licencias se comprobaron para un juego gratuito repartido entre conocidos. Si algún día se vende o se publica con el nombre o los distintivos de la Policía Nacional, hay que revisarlo aparte: es una cuestión distinta de las licencias de esta tabla.

En la 4.11 se añaden `in_granite_d.jpg` e `in_rubber_d.jpg` (suelos del aparcamiento y del club), copiadas de la 3.3 como las demás texturas de interior. Su licencia de origen sigue sin verificar: conviene confirmarla antes de publicar fuera del grupo.
