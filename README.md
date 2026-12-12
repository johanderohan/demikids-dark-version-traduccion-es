# DemiKids: Dark Version — Traducción al español

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/game-boy-advance/demikids-dark-version)**.

Traducción al **español de España** de *DemiKids: Dark Version* (Game Boy Advance, 2003; en Japón,
*Shin Megami Tensei: Devil Children — Yami no Sho*), el RPG de Atlus de reclutar y fusionar demonios
que nunca salió en español.

La traducción se reparte como **parche**: no incluye el juego. Necesitas tu propia copia para
aplicarlo. Se hace **desde el inglés** de la versión estadounidense de Atlus USA; no es una
traducción directa del japonés.

## Estado

Última versión: **[v1.0 — primera versión](../../releases/tag/v1.0)**. Estado: **en revisión**.

| Parte | Estado |
|---|---|
| Diálogos, escenas de la historia, negociación con demonios y mensajes de combate | Traducidos |
| Menús, objetos, magias, técnicas, fichas del Demonario, tiendas y opciones | Traducidos |
| Rótulos gráficos de los menús (menú de campo, Vinecom, nombre, opciones, pestañas, listas) e indicadores de combate (PV, NULO) | Redibujados en castellano |
| Caracteres españoles | **á é í ó ú ü ñ Á É Í Ó Ú Ü Ñ ¡ ¿ « »** en la fuente, también en el teclado del nombre |
| Revisión durante una partida | Parcial (principio del juego) |

### Qué se conserva a propósito

- El logotipo del título, «VIN…COM» y «VINECENTER».
- Los **nombres de los demonios** de la versión estadounidense (Gale, Aminoz, Lava Rat, Windling…)
  y los nombres de los equipos rivales.
- Las **magias** siguen un sistema en castellano (Piro, Piro+, Bipiro…; Cura, Curatodo, Revivir) en
  lugar de los nombres inventados de la versión inglesa.

### Limitaciones conocidas

- Algunos rótulos gráficos siguen en inglés: «PRESENTED BY ATLUS», los del casino y los
  indicadores «UP»/«DOWN» de subida y bajada de estadísticas en combate.
- «MISS» se muestra como **«NULO»**: el juego solo tiene sitio para cuatro letras.
- Las mayúsculas con tilde (Á, É, Í…) quedan un píxel más bajas que el resto: en una celda de
  8×8 no hay otro modo de separar la tilde de la letra.
- Varios menús muy estrechos usan abreviaturas («Obj.», «Elem.:», «Bsta», «Usa PV»).

### Qué se ha comprobado

Todo en **emulador** (mGBA mediante libretro), en cuatro rondas de QA sobre versiones candidatas.
Se ha jugado desde una **partida nueva** el título, la introducción, la pantalla del nombre (con ñ y
tildes), la escuela, la biblioteca y el despertar de los demonios, hasta el **primer combate
completo** (órdenes, magia, técnicas, defensa, victoria, macca y EXP), la escena posterior, el
reclutamiento con apodo, el menú de campo entero (Vinecom, Demonario, Magia, Objetos, Opciones),
guardar y cargar la partida, y la **negociación** con demonios en encuentros aleatorios. En la
candidata final se han jugado además varios combates más: subida de nivel, golpe crítico, fallo
(«NULO»), cambio de demonio y derrota con vuelta a la enfermería. La tienda de Hueyville (comprar y vender)
y algunas escenas del viaje al pasado solo se vieron en la primera candidata, partiendo de estados
de partida.

Una auditoría automática comprueba en la ROM montada, leyéndola como la lee el juego, que cada
cadena y cada gráfico caben donde se pintan, que todos los punteros apuntan a donde deben y que no
se ha pisado ningún dato vecino.

**No se ha probado**: una partida completa, el final y los créditos, el casino, la conexión entre
consolas ni la consola real o flashcart. La traducción, la revisión editorial y la QA están hechas
con asistencia de IA, **sin revisión humana independiente**. No sirve para *DemiKids: Light
Version* ni para las ediciones japonesas.

## Cómo aplicar el parche

1. Descarga el parche `.xdelta` de la sección **[Releases](../../releases)**.
2. Consigue tu copia del juego en versión **estadounidense** (código `AC5E`). El parche solo
   funciona con esa versión exacta.
3. **Comprueba que tu copia es la correcta** antes de nada:

   | | |
   |---|---|
   | Archivo | `DemiKids - Dark Version (USA).gba` |
   | Tamaño | 8.388.608 bytes (8 MiB) |
   | MD5 | `4a28daa8f0c619ad90ca97b3b941353d` |
   | SHA-1 | `f3dbc8c6d58c33b88c28306f54ff742da1c8d6c9` |

   ```bash
   md5sum "DemiKids - Dark Version (USA).gba"     # Linux
   md5 "DemiKids - Dark Version (USA).gba"        # macOS
   CertUtil -hashfile "DemiKids - Dark Version (USA).gba" MD5   # Windows
   ```

   Si no coincide, el parche fallará o dará un resultado corrupto.
4. Aplica el parche con una de estas herramientas:
   - **Windows**: [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases)
   - **En línea**: [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   - **Linux / macOS**: `xdelta3 -d -s "DemiKids - Dark Version (USA).gba" demikids-dark-version-gba-es-v1.0.xdelta "DemiKids - Dark Version (Castellano).gba"`
5. Comprueba que la ROM resultante mide **16.777.216 bytes** (la traducción amplía la ROM a
   16 MiB) y que su MD5 es **`a021f22e81c0b178ea82d5fd2eddb42a`** (v1.0).
6. Empieza una **partida nueva**. No se ha comprobado a fondo que las partidas guardadas con la
   versión inglesa se lleven bien con la traducción (los nombres que el juego guarda en la partida,
   como los de los discos, seguirían en inglés), y los estados instantáneos del emulador hechos con
   otra versión pueden mostrar texto mezclado o colgarse.

Aplica cada versión sobre la **ROM estadounidense original**, no sobre una ROM ya traducida.

## Cambios por versión

### v1.0 — primera versión

Traducción completa de diálogos, menús, objetos, magias, Demonario y mensajes de combate, fuente con
caracteres españoles y rótulos gráficos de los menús redibujados en castellano. Primera
publicación: en revisión.

## Créditos

- Traducción y herramientas: johanderohan, con asistencia de modelos de IA para la ingeniería
  inversa, la traducción, la revisión editorial y las pruebas.
- Los rótulos gráficos se han redibujado con las propias letras del juego.
- Pruebas: mGBA mediante libretro. Parches: xdelta3.

## Aviso

Este proyecto es una traducción hecha por afición, sin ánimo de lucro y sin relación alguna con
Atlus, Rocket Company ni Nintendo. *DemiKids*, *Shin Megami Tensei* y todos los nombres, personajes y
marcas asociados pertenecen a sus titulares. Aquí no se distribuye el juego ni ninguna parte de él:
solo un parche que modifica una copia que ya tengas.

Si eres el titular de los derechos y quieres que retire esto, abre una incidencia y lo hago.
