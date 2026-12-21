# DemiKids: Dark Version — Traducción al español de España

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/game-boy-advance/demikids-dark-version)**.

[Descargar el parche v1.5](https://github.com/johanderohan/demikids-dark-version-traduccion-es/releases/tag/v1.5) · En revisión

Traducción al español de España de DemiKids: Dark Version (Shin Megami Tensei: Devil Children — Yami no Sho en Japón), el RPG de Atlus de reclutar, negociar y fusionar demonios. Incluye los diálogos, las negociaciones, los mensajes de combate, los menús, los objetos y magias y las fichas del Demonario, una fuente con tildes, ñ, ¡, ¿ y comillas latinas (también en el teclado del nombre) y los rótulos gráficos de los menús redibujados con las letras del propio juego. Se traduce desde el inglés de la versión estadounidense, con biblia de términos y revisión editorial asistida por IA. La versión 1.4 muestra las palabras «Técnica», «Posada», «Comprar» y «Vender» sin abreviar.

## Cómo aplicar el parche

Aplica el parche a tu propia copia de **DemiKids - Dark Version (USA).gba** de 8 MiB. Usa siempre el original estadounidense, incluso al actualizar una traducción previa. Conserva una copia de tu partida. Evita los estados de emulador de otras versiones.

Puedes utilizar [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases) o ejecutar el siguiente comando con xdelta3.

```bash
xdelta3 -d -s "DemiKids - Dark Version (USA).gba" demikids-dark-version-gba-es-v1.5.xdelta "dark-es.gba"
```

| Fichero | Huella |
|---|---|
| Original de 8 MiB, MD5 | `4a28daa8f0c619ad90ca97b3b941353d` |
| Resultado de 16 MiB, MD5 | `eafa75e0760c398894e88210f9a4b4fb` |
| Parche, SHA-256 | `ac67a81787bd7cf8d0cae9693fbb62e815040a7c1f050c120d5f30d5c683f602` |

## Comprobaciones y limitaciones

En mGBA se comprobó «Técnica» en combate, se abrieron las opciones de compra y venta de Hueyville y se probaron ambas respuestas en la posada. Los cuatro rótulos usan letras más estrechas.

En mGBA se comprobaron los cuatro diálogos del inicio, la escena de Pixy en las escaleras, la orden de combate y las dos respuestas en la posada de Hueyville. La puntuación del ataque por sorpresa se verificó en los textos de combate. El resto de los saltos corregidos se verificó mediante una auditoría de la ROM.

Al cerrar el mapa abierto con SELECT en el aula inicial, Amy vuelve a su posición y Akira puede moverse aunque le hayas hablado desde abajo. Este atasco también ocurría en el original estadounidense.

En mGBA se comprobó el diálogo corregido y se comparó el comportamiento del mapa en el original estadounidense, la v1.1 y la v1.2.

Prueba en mGBA desde partida nueva hasta derrotar a Gargoyle con Gale. Se comprobó la orden Cubrir, la incorporación de tres aliados, el guardado y la carga tras reiniciar.

La auditoría de la ROM comprueba punteros, límites conocidos, glifos y 37 recursos gráficos.

El parche se ha reaplicado sobre el original y el resultado es idéntico byte a byte a la ROM probada.

Traducción, revisión editorial y QA hechas con asistencia de IA, sin revisión humana independiente.

Solo se ha jugado el principio del juego; el resto de la historia, el final y los créditos no se han visto en pantalla.

El casino y los indicadores SUBE y BAJA se verificaron en los gráficos extraídos. Queda comprobarlos en partida. Se conservan las marcas originales y MISS se muestra como NULO.

Las mayúsculas con tilde quedan un píxel más bajas que el resto de letras, y algunos menús estrechos usan abreviaturas.

No se ha probado la conexión entre consolas, ni en consola real o flashcart.

## Cambios por versión

### v1.5

Al cerrar el mapa abierto con SELECT en el aula inicial, Amy vuelve a su posición y Akira puede moverse aunque le hayas hablado desde abajo. Este atasco también ocurría en el original estadounidense.

### v1.4

«Técnica», «Posada», «Comprar» y «Vender» ya se leen completas en sus menús.

### v1.3

- Ya se leen completas las frases de Gargoyle, Amy, Gale y Jin que se cortaban al principio del juego.
- Se han ajustado 50 saltos de texto en 49 mensajes, incluidos los cuatro diálogos del inicio.
- La exclamación de Pixy antes de la azotea empieza al principio de la frase.
- Las abreviaturas «Téc.» en combate y «Pos.» en la posada dejan margen dentro de sus recuadros.
- Lena abre correctamente la exclamación al llamar al protagonista en la biblioteca.
- Se ha ajustado la puntuación de los mensajes de ataque por sorpresa.
- La posadera agradece la visita aunque decidas no alojarte.

### v1.2

Corregida la puntuación de «Pues, ¿por qué no?» en el diálogo de Lena y Amy.

### v1.1

- El casino y los indicadores de combate SUBE y BAJA ya están en castellano.
- La orden Cubrir cabe entera en el menú de combate.
- Se han acortado los nombres de poderes para que el juego deje de leer al final de cada campo.

### v1.0

- Primera versión de DemiKids: Dark Version en castellano, con diálogos, combate, negociación, menús y Demonario traducidos.
- Fuente con tildes, ñ, ¡, ¿ y comillas latinas, también en el teclado para poner nombres.
- Rótulos gráficos de los menús e indicadores de combate redibujados en castellano.

## Créditos y aviso legal

Traducción y herramientas de johanderohan con asistencia de IA. Proyecto de aficionados sin relación con Atlus, Rocket Company o Nintendo. Las marcas y el juego pertenecen a sus titulares. Solo se distribuye el parche.
