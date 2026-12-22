# Buon Natale — ASCII 3D

Cartolina natalizia interattiva 100% in stile ASCII 3D, full-screen e responsive, senza dipendenze esterne. Include due pagine:
- **`index.html`** — Albero di Natale 3D con stella, Babbo Natale con renne in orbita e morphing QR Code.
- **`babbo-natale.html`** — Scenetta 3D dedicata solo a **Babbo Natale sulla slitta** e **Rudolph** dal naso rosso luminoso, con la stessa scritta 3D **"Buon Natale"** e lo stesso sfondo invernale; nel loop con transizioni fluide C² si alternano 2 atti: Babbo Natale si alza in piedi e lancia regali 3D alternativamente **a destra e a sinistra** (per poi risedersi a riposo senza salutare) mentre Rudolph esegue **2 serie da 3 saltelli consecutivi articolati** rimbalzando su **anelli 3D natalizi d'aria** (oro, ghiaccio, rosso, verde e fiocchi) sotto gli zoccoli che fanno **sbandare dolcemente la slitta**; poi, seduti, Babbo e Rudolph si girano verso chi guarda per il saluto **`OH! OH! OH!`** con le 3 scritte 3D in scia che rimangono indietro nel cielo.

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
