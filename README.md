ENG:
# Ghouls'n Ghosts (CPS-1) for PS Vita

An unofficial, free, and non-commercial port: uses the FB Alpha 2012 CPS-1 (libretro) core
with a native PS Vita frontend. Made with ♥

**The ROM is not included and is not provided.** This project is not affiliated with Capcom;
names, logos, and trademarks belong to their respective owners.

## Installation
1. Download `ghouls.vpk` from the Releases page and install it using VitaShell.
2. Copy your MAME ROM (the `ghouls` romset, World version) to `ux0:data/ghouls/ghouls.zip`.
3. Launch the game. The first startup will require a brief setup process.

## Controls
| Button | Action |
|---|---|
| D-pad / Left stick | Movement |
| ✕ | Jump |
| □ / ○ | Attack |
| △ | Rapid fire |
| SELECT | Coin |
| START | Start game |
| L + R | Menu |

The menu language follows the console's system language (20 settings available).

## Compilation
Requires [VitaSDK](https://vitasdk.org), with the `VITASDK` environment variable set:

    mkdir build && cd build && cmake .. && make

The output is `build/ghouls.vpk`. Graphics and text are already generated; to
regenerate them, use `mkart.py` (from `art.png`; requires Pillow and pngquant)
and `mklang.py`.

## Modifications to third-party source code
- FB Alpha (libretro/fbalpha2012_cps1, commit 5542c18): YM2151 synthesis moved to
  a secondary thread (`FM_DEFERRED` in `snd/ym2151.c`, `snd/burn_ym2151.*`,
  `drv/capcom/ps.cpp`, `ps_m.cpp`).
- libvita2d (xerpi): system app mode disabled in `vita2d.c`.

## Licenses
- FB Alpha: non-commercial use only; see
  `third_party/fbalpha2012_cps1/src/license.txt`. Distribution of the
  program together with ROMs is prohibited.
- libvita2d: MIT; see `third_party/libvita2d/LICENSE`.

----------------------

ITA:
# Ghouls'n Ghosts (CPS-1) per PS Vita

Port non ufficiale, gratuito e non commerciale: core FB Alpha 2012 CPS-1 (libretro)
con un frontend nativo per PS Vita. Made with ♥

**La ROM non è inclusa e non viene fornita.** Progetto non affiliato a Capcom;
nomi, logo e marchi appartengono ai rispettivi proprietari.

## Installazione
1. Scarica `ghouls.vpk` dalla pagina Releases e installalo con VitaShell.
2. Copia la tua ROM Mame (romset `ghouls`, World) in `ux0:data/ghouls/ghouls.zip`.
3. Avvia il gioco. Il primo avvio richiede una breve preparazione.

## Comandi
| Tasto | Azione |
|---|---|
| Croce direzionale / levetta sinistra | Movimento |
| ✕ | Salto |
| □ / ○ | Attacco |
| △ | Fuoco rapido |
| SELECT | Gettone |
| START | Inizio partita |
| L + R | Menu |

Il menu segue la lingua di sistema della console (20 impostazioni).

## Compilazione
Serve [VitaSDK](https://vitasdk.org), con `VITASDK` impostato:

    mkdir build && cd build && cmake .. && make

Il risultato è `build/ghouls.vpk`. Grafica e testi sono già generati; per
rifarli: `mkart.py` (da `art.png`, richiede Pillow e pngquant) e `mklang.py`.

## Modifiche ai sorgenti di terze parti
- FB Alpha (libretro/fbalpha2012_cps1, commit 5542c18): sintesi YM2151 su un
  secondo thread (`FM_DEFERRED` in `snd/ym2151.c`, `snd/burn_ym2151.*`,
  `drv/capcom/ps.cpp`, `ps_m.cpp`).
- libvita2d (xerpi): esclusa la modalità app di sistema in `vita2d.c`.

## Licenze
- FB Alpha: solo uso non commerciale, vedi
  `third_party/fbalpha2012_cps1/src/license.txt`. Vieta di distribuire il
  programma insieme alle ROM.
- libvita2d: MIT, vedi `third_party/libvita2d/LICENSE`.
