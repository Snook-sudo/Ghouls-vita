# Ghouls'n Ghosts (CPS-1) per PS Vita

Port non ufficiale, gratuito e non commerciale: core FB Alpha 2012 CPS-1 (libretro)
con un frontend nativo per PS Vita. Made with ♥

**La ROM non è inclusa e non viene fornita.** Progetto non affiliato a Capcom;
nomi, logo e marchi appartengono ai rispettivi proprietari.

## Installazione
1. Scarica `ghouls.vpk` dalla pagina Releases e installalo con VitaShell.
2. Copia la tua ROM (romset `ghouls`, World) in `ux0:data/ghouls/ghouls.zip`.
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
