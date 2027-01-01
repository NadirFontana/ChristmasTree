# Buon Natale & Buon Anno 2027 — ASCII 3D

Cartolina festiva interattiva 100% in stile ASCII 3D, full-screen e responsive, senza dipendenze esterne. Include **tre scene** collegate da una barra unificata in alto a sinistra (`[1 ALBERO]` · `[2 BABBO]` · `[3 FUOCHI 2027]`, anche da tastiera con `1`, `2`, `3`):
- **`index.html`** — Albero di Natale 3D con stella, Babbo Natale con renne in orbita e morphing QR Code.
- **`babbo-natale.html`** — Scenetta 3D dedicata solo a **Babbo Natale sulla slitta** (con filo di lucine natalizie a 4 circuiti) e **Rudolph** articolato dal naso rosso luminoso, con la stessa scritta 3D **"Buon Natale"** e lo stesso sfondo invernale di `index.html`; nel loop con transizioni fluide $C^2$ si alternano 2 spettacoli 3D (i fuochi d'artificio sono indipendenti e non triggerano animazioni):
  1. **Volo Celeste & Cascata di Regali Luminosi**: volo celeste bancato in 3D con Rudolph al galoppo aereo articolato; 5 pacchetti 3D scendono dolcemente sul villaggio alpino sospesi a paracadute di stelle dorate.
  2. **Il Faro di Rudolph, la Stella di Natale & "Oh! Oh! Oh!"**: Rudolph si impenna con grazia araldica irradiando dal naso un fascio volumetrico caldo nel cielo, mentre Babbo Natale solleva la Stella di Natale 3D sfaccettata che riflette luce d'oro sulla slitta e ride dicendo **"Oh!" "Oh!" "Oh!"** nello stesso stile corsivo 3D con lucine a 4 circuiti di **"Buon Natale"**, in scia dietro di sé.
- **`fuochi-2027.html`** — Spettacolo pirotecnico digitale **Buon Anno 2027** in stile Hanabi ASCII 3D:
  - **Countdown iniziale `3 · 2 · 1`** in oro 3D sopra il ponte sospeso, i picchi alpini e il lago notturno.
  - **Allo scadere (Mezzanotte)**: compaiono immediatamente **"BUON ANNO"** e **"2027"** dorati 3D nello stesso font bold scolpito con lucine a 4 circuiti, accompagnati dal grande crisantemo *Kamuro* con peonie multicolori interne e pioggia d'oro.
  - **Telecomando ASCII orizzontale in basso a sinistra & ritmo fisso (`4.20s` per atto)**: i fuochi restano perfettamente fermi (nessuna rotazione/spostamento e nessun riferimento visivo temporale); il telecomando orizzontale in stile ASCII ha tasti **`[UNDO]`** e **`[RND]`** (randomizer) + 8 tasti (`[KAM]`, `[ACQ]`, `[SEN]`, `[COB]`, `[TRI]`, `[STR]`, `[SAL]`, `[SME]`) che restano spenti per default e si accendono con numero d'ordine **`1, 2, 3…`** quando messi in coda da noi (ricliccando sul `2` lo togli e il `3` diventa `2`), senza mai alterare il ritmo fisso. Montagne illuminate dinamicamente dai lampi e riflessi in tempo reale sul lago increspato.
- **Menu burger ASCII `[=]` in basso a destra** su tutte e tre le pagine per raccogliere in modo pulito le opzioni secondarie (colori, pausa, ricomincia, salva PNG, vista pulita e QR/fuochi).

## Funzionalità
- **Albero di Natale 3D in ASCII** con cono di solo albero a punta affilata e stella 3D a 5 punte poggiata direttamente in cima, rotazione orizzontale a 360° con inclinazione verticale controllata e ritorno automatico alla posizione iniziale dopo 7 secondi di inattività.
- **Babbo Natale con 5 renne + Rudolph** dal naso rosso luminoso e briglie dorate che entra da fuori schermo in orbita 3D, accendendo al suo passaggio la scritta corsiva 3D **"Buon Natale"** (fissa nel cielo) con lucine a intermittenza.
- **Sfondo invernale ASCII**: aurora boreale, luna crescente luminosa, montagne innevate e villaggio alpino con finestre illuminate e fumo dai camini.
- **Personalizzazione colori live** (`[* COLORI]` / `C`) per **Foglie**, **Festone** e **Stella**, sincronizzati automaticamente nei parametri URL (`?l=...&g=...&s=...`).
- **Morphing 3D Albero ↔ QR Code** (`[# QR]` / `Q`): trasforma l'albero in un QR Code ISO/IEC 18004 scansionabile nel colore scelto, con copia link e download PNG ad alta risoluzione.

## Comandi
- **Trascina**: ruota a 360° in orizzontale e inclina l'albero 3D entro angoli naturali
- **Click nel cielo / `F`**: fuochi d'artificio ASCII
- **`C`**: pannello colori & condivisione
- **`Q`**: vista QR Code 3D / torna all'albero
- **`Spazio`**: pausa / riprendi · **`R`**: ricomincia · **`S`**: salva PNG · **`H`**: nascondi/mostra controlli
