# Catalunya · 29N per secció censal

Mapa protegit amb contrasenya dels resultats de les eleccions al Congrés del 29 de novembre de 2026 a Catalunya, per secció censal (5.140 unitats de mapa), amb comparació amb el 23 de juliol de 2023.

## Capes
- **Resultats 29N** (% sobre vots vàlids): PSC, ERC, PP, Front Ampli–Comuns, Vox, Junts i SALF. Cinc intervals (quintils de Catalunya).
- **Canvi vs 23J** (punts percentuals): els mateixos partits, excepte SALF, que no es presentava el 2023. Front Ampli–Comuns es compara amb Sumar. Grisos: perd pes; verds: en guanya.
- **Bivariants** (terços de cada variable): Front Ampli–Comuns × renda per persona, Vox × renda per persona, ERC × Front Ampli–Comuns.
- **Trasvàs FA–Comuns → ERC** (bivariants amb canvis en punts sobre el cens, només seccions comparables): caiguda de FA–Comuns × pujada d'ERC; vot de Sumar 2023 × pujada d'ERC; i, com a control, caiguda de FA–Comuns × pujada de Vox. Cadascun té un gràfic de dispersió de les seccions amb la correlació i la recta de regressió (ponderades pel cens). Mostren coincidència territorial, no transferència individual de vot.
- **Abstenció**: abstenció del 29N i canvi respecte al 23J (blau: baixa; taronja: puja).

Cada capa té un filtre: un selector de rang (mínim i màxim) per veure només les seccions dins d’un interval, i als bivariants, caselles de la llegenda clicables per veure només les seccions d’una o més combinacions. Cada secció té una fitxa amb participació, abstenció, renda i el resultat de cada partit amb el canvi respecte al 23J. El cercador troba municipis (amb fitxa municipal) i codis de secció.

## Fonts
- 29N: recompte provisional per mesa del Ministeri de l'Interior (nit electoral, sense vot exterior), agregat per secció per mapaelectoral.es.
- 23J: resultats per secció censal.
- Renda: INE, Atles de distribució de la renda de les llars (ADRH), 2023, renda neta mitjana per persona.
- Cartografia: seccionat censal de l'INE 2025. Les 24 seccions creades després (sense cartografia) s'inclouen dins de la secció de la qual provenen, i les 3 seccions suprimides s'han unit a la secció que n'ha rebut els electors; la fitxa ho indica. Les seccions amb un canvi de cens superior al 25 % no es comparen amb el 23J.
- Mapa de fons: ICGC.

## Publicació a GitHub Pages
Puja `index.html`, `README.md` i la carpeta `dades/` a l'arrel del repositori i activa Pages (Settings → Pages → branca main, carpeta /root). Les dades (`dades/catalunya29n.bin`) són xifrades (AES-256-GCM) i només s'obren amb la contrasenya.
