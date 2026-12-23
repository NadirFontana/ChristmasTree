# Buon Natale — ASCII 3D

Cartolina natalizia interattiva 100% in stile ASCII 3D, full-screen e responsive, senza dipendenze esterne. Include due pagine:
- **`index.html`** — Albero di Natale 3D con stella, Babbo Natale con renne in orbita e morphing QR Code.
- **`babbo-natale.html`** — Scenetta 3D dedicata solo a **Babbo Natale sulla slitta** (con filo di lucine natalizie a 4 circuiti) e **Rudolph** articolato dal naso rosso luminoso, con la stessa scritta 3D **"Buon Natale"** e lo stesso sfondo invernale di `index.html`; nel loop con transizioni fluide $C^2$ si alternano 2 spettacoli 3D cinematografici:
  1. **Vortice di Stelle & Cascata di Regali Luminosi**: volo celeste bancato in 3D con una doppia spirale dorata e ghiaccio con lucine che avvolge slitta e Rudolph in vera profondità 3D, mentre 5 pacchetti 3D scendono dolcemente sul villaggio alpino sospesi a paracadute di stelle dorate.
  2. **Il Faro di Rudolph, la Corona di Neve 3D & la Stella di Natale**: Rudolph si impenna con grazia araldica irradiando dal naso un fascio volumetrico caldo nel cielo, Babbo Natale solleva una Stella di Natale 3D sfaccettata che riflette luce d'oro sulla slitta, e una corona orbitale 3D inclinata di cristalli di neve e lucine natalizie ruota attorno a entrambi mentre l'aurora si tinge di riflessi dorati.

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
