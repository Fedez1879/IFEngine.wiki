# Struttura dei files

Ogni file è modificabile! Il mio consiglio però è di lasciar stare i files contenuti dentro `IFEngine` ed eventualmente personalizzare sia il *look&feel* (aggiungendo/modificando le regole dal css di base) o il suo comportamento estendendo le sue classi Javascript.

La cartella che contiene il cuore dell'Engine è `IFEngine`. Quando scrivete il vostro gioco la potete mettere dove vi pare. l'importante è che i riferimenti a tale cartella siano corretti, altrimenti il gioco non parte.

Nella cartella root del progetto github c'è una cartella `tpl` con 2 files:

- Adventure.js
- index.html

`index.html` è il file principale, è quello che carica tutto e avvia il nostro gioco.
`Adventure.js` è il template da cui partiremo per creare la nostra avventura!

Nella cartella IFEngine ci sono 2 cartelle e 1 file di licenza.

## la cartella `IFEngine/css`

In questa cartella è presente il file style.css. E' possibile riscrivere tutte le regole in esso contenute. Se invece vi piace il look lascerei stare.

## la cartella `IFEngine/js`

In questa cartella è presente il core dell'engine. tralasciando la libreria Tone.js e l'helpre `Sound.js`, gli altri sono liberamente estendibili. Potrete modificare a piacimento:

- Il comportamento dell'Engine (`ifEngine.js`)
- Il parser (`Parser.ja')
- Il dizionario di verbi e comandi, oltre che defaultMessages (`Thesaurus.js`)
- Gli eventi che hanno a che fare con lo schermo (`CRT.js`)
- Le stringhe di testo eventualmente traducibili (`it-it.i18n.js`)

Iniziamo a [spippolare](A02-‐-Creiamo-la-nostra-avventura)!


