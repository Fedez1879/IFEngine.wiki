# Struttura dei files

La cartella che contiene il cuore dell'Engine è `IFEngine`. Quando scrivete il vostro gioco la potete mettere dove vi pare. l'importante è che i riferimenti a tale cartella siano corretti, altrimenti il gioco non parte.

Nella cartella root del progetto github c'è una cartella `tpl` con 2 files:

- Adventure.js
- index.html

`index.html` è il file principale, è quello che carica tutto e avvia il nostro gioco.

Fate una copia dove volete di questi due files, che saranno il punto di partenza della vostra avventura.

Il mio consiglio è: 

- crearsi una cartella `MIOGIOCO` dove si vuole;
- copiarci dentro la cartella `IFEngine`;
- copiare nella cartella `MIOCIOCO` i 2 files che stanno dentro `/tpl`, magari rinominando `Adventure.js` in `MIOGIOCO.js`;
- iniziare ad editare robe.

Se avete un editor di codice potete aprirci la cartella `MIOGIOCO` e sarete enormemente facilitati, altrimenti potete sempre editare i files uno alla volta (per carità!) con un qualsiasi editor di testo.

## il file index.html

Questo files dovrebbe rimanere così com'è, a parte l'elenco degli `<script>` che possono variare di gioco in gioco.

Soffermiamoci proprio sulla sezione degli `<script>`.

La prima coosa che dovrete fare è modificare l'attributo `src` per ogni file che puntava a **`../IFengine/[...]`** in modo da far caricare correttamente l'engine. 

Quindi se abbiamo seguito i miei consigli avremo una struttura del genere:
```
MIOGIOCO
├── IFEngine
│   ├── js
│   ├── css
│   └── licenza.txt
├── index.html
└── MIOGIOCO.js
```
Il file index.html dovrà essere così modificato:
```javascript
...
<script src="IFEngine/js/it-it.i18n.js"></script>
<script src="IFEngine/js/Tone.js"></script>
<script src="IFEngine/js/Sound.js"></script>
<script src="IFEngine/js/CRT.js"></script>
<script src="IFEngine/js/Parser.js"></script>
<script src="IFEngine/js/Thesaurus.js"></script>
<script src="IFEngine/js/IFEngine.js"></script>
...
```
## Il file MIOGIOCO.js (ex Adventure.js)

Il file contiiene una classe, `Adventure` che **estende** il mio Engine. Si tratta della classe richiamata dal file `index.html` per far partire l'avventura:
```javascript
<script>
new Adventure().start();
</script>
```

La classe ha un attributo, `adventureData` che è un JSON, il quale conterrà tutti i dati della nostra avventura. Teoricamente potrebbe contenere anche funzioni helper specifiche per l'avventura stessa, e anche override di funzioni dell'IFEngine.

Il mio consiglio è di mantenere gli "ambiti" separati. Il file `MIOGIOCO.js` (o come lo vorrete chiamare), dovrebbe contenere *solamente* l'attributo `adventureData`. Override di funzioni o nuove funzioni dovrebbero stare in un altro file (verosimilmente chiamato MIOGIOCOEngine.js) che estende l'engine primcipale (IFEngine) e a sua volta viene esteso da MIOGIOCO.js

file `MIOGIOCOEngine.js`:

```javascript
class MIOGIOCOEngine extends IFEngine {
   ...
}
```

file `MIOGIOCO.js`:

```javascript
class MIOGIOCO extends MIOGIOCOEngine {
   ...
}
```

Di conseguenza nel file `index.html` dopo gli script che caricano l'IFEngine, metteremo:
```javascript
...
<script src="MIOGIOCOEngine.js"></script>
<script src="MIOGIOCO.js"></script>
...
```
> [!NOTE]
> L'ordine dei file che vengono caricati *è importante!* Il file contenente i dati (`MIOGIOCO.js`) deve essere sempre l'ultimo ad essere caricato. In generale se una classe si riferisce a componenti di altre classi, queste devono essere caricate prima di essa.

Incominciamo a spippolare!