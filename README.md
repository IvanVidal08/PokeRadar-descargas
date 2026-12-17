# PokeRadar

Radar de encuentros para jugar a Pokémon en el emulador: una ventana que se queda encima del juego, sabe en qué ruta estás y te dice qué Pokémon salen ahí, con su probabilidad y sus niveles. Además tiene fichas de cada Pokémon, marca lo que ya has capturado según tu Pokédex, enseña tu equipo y tu PC, y trae una calculadora de daño que se abre sola al entrar en combate.

## ⬇ Descargar

**[Descargar la última versión de PokeRadar.exe](../../releases/latest)** (en *Assets*). Para Windows 10 y 11. No hace falta instalar nada.

## Juegos

| Juego | Emulador | Qué hace |
|---|---|---|
| **Pokémon Edición Team Rocket** (hack de GBA de Dragonsden) | VisualBoyAdvance-M | Ubicación, encuentros (hierba, cueva, surf, golpe roca y las tres cañas), fichas, Pokédex, PC y calculadora |
| **Pokémon Ultra Luna v1.0** | Azahar | Todo lo anterior, y además objetos del mapa, entrenadores, día/noche y aliados SOS |
| **Pokémon Boundless** (hack de Negro 2, también aleatorizado) | melonDS | Ubicación, encuentros de la estación (hierba, hierba alta, surf, pesca…) marcando la tabla del terreno que pisas, fichas, equipo, PC y calculadora |

## Cómo se usa

1. **Abre tu emulador con el juego.**
   - **Team Rocket:** VisualBoyAdvance-M con `PkmnTeamRocket.gba`.
   - **Ultra Luna:** Azahar con la ROM **v1.0 sin cifrar** (`.3ds`). Activa el servidor RPC: *Emulation → Configure → Debug → Enable RPC server*.
   - **Boundless:** melonDS con la ROM `.nds` (la aleatorizada también vale: elige justo la que juegas).
2. **Abre `PokeRadar.exe`.** Sabe a qué juego juegas por el emulador que tienes abierto (si no, te deja elegir).
3. **La primera vez te pide tu ROM.** Saca de ella los encuentros, las fichas y los movimientos, y descarga los sprites (esa vez hace falta internet). Tarda menos de un minuto con Team Rocket y Boundless y un par de minutos con Ultra Luna.
4. **Juega.** El radar sigue tu partida solo. Para cambiar de juego: ⚙ → *Cambiar a…*

## Preguntas frecuentes

- **Windows dice "Windows protegió su PC".** Pasa porque el programa no está firmado digitalmente. Pulsa *Más información → Ejecutar de todas formas*.
- **Pone "Esperando a VBA-M…", "Esperando a Azahar…" o "Esperando a melonDS…".** Comprueba que el emulador está abierto **con el juego cargado** y, en Azahar, que el servidor RPC está activado.
- **¿Dónde se guardan mis cosas?** En `%APPDATA%\PokeRadar`: las rutas de tus ROM, los datos sacados de ellas, los sprites y tus ajustes. Para empezar de cero, borra esa carpeta.
- **¿Cómo actualizo?** Descarga el nuevo `PokeRadar.exe` y sustituye el anterior. Tus datos se mantienen.

## Privacidad y seguridad

- **Solo lee.** Mira la memoria del emulador para saber dónde estás y qué tienes; nunca escribe nada en el juego ni en tu partida.
- **Tu ROM no sale de tu ordenador.** Se lee en local para sacar los datos.
- Lo único que descarga de internet son imágenes públicas: sprites de Pokémon e iconos de objetos (PokeAPI) y sprites de entrenadores (Pokémon Showdown).

## Necesitas tu propia copia del juego

PokeRadar no incluye ninguna ROM, ni datos sacados de ellas, ni imágenes de Nintendo: todo lo saca de **tu** copia del juego y lo descarga en **tu** ordenador.

## Créditos y licencias

- **Pokémon Edición Team Rocket** es un hack de Dragonsden. **Pokémon Boundless** es un hack de magickappy.
- Los sprites de Pokémon y los iconos de objetos son de [PokeAPI](https://github.com/PokeAPI/sprites); los de entrenadores, de [Pokémon Showdown](https://play.pokemonshowdown.com/sprites/trainers/). Se descargan al usar el programa.
- Para Ultra Luna, el programa incluye una tabla de encuentros sacada de [PKHeX](https://github.com/kwsch/PKHeX) (de Kaphotics y colaboradores), con licencia [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html). Su código fuente está en su repositorio.
- Pokémon y sus nombres son marcas de Nintendo, Game Freak y The Pokémon Company. PokeRadar es un proyecto de aficionados, sin ánimo de lucro y sin relación con ellas.
