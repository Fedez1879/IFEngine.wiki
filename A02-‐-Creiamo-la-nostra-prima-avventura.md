Ok, ci siamo. Basta nomi generici o fuffe varie. Ora creeremo la nostra prima avventura, e la chiameremo **AwesomeAdventure**

Per far ciò, creiamo una cartella **dove ci pare** all'interno del nostro PC (può essere anche il desktop), e la chiamiamo proprio **AwesomeAdventure**.

Fatto ciò ci copiamo dentro

- la cartella `IFEngine`
- il file `tpl/index.html`
- il file `tpl/Adventure.js` rinominandolo `AwesomeAdventure.js`

In più criamo nella cartella 2 files: `AwesomeThesaurus.js` e `AwesomeEngine.js` così fatti:

```javascript
class AwesomeThesaurus extends Thesaurus{	
}
```

```javascript
class AwesomeEngine extends IFEngine{

	constructor(){
		super();
		this.Thesaurus = new AwesomeThesaurus(this)
	}

}
```

Quindi avremo una struttura del genere:
```
MIOGIOCO
├── IFEngine
│   ├── js
│   ├── css
│   └── licenza.txt
├── AwesomeAdventure.js
├── AwesomeEngine.js
├── AwesomeThesaurus.js
└── index.html
```

Successivamente dovrete modificare l'attributo `src` in modo da far caricare correttamente l'engine e l'avventura, ricordandovi di aggiungere **prima** i due nuovi files. Il file index.html dovrà quindi essere così modificato:

```javascript
...
<script src="IFEngine/js/it-it.i18n.js"></script>
<script src="IFEngine/js/Tone.js"></script>
<script src="IFEngine/js/Sound.js"></script>
<script src="IFEngine/js/CRT.js"></script>
<script src="IFEngine/js/Parser.js"></script>
<script src="IFEngine/js/Thesaurus.js"></script>
<script src="IFEngine/js/IFEngine.js"></script>
<script src="AwesomeThesaurus.js"></script>
<script src="AwesomeEngine.js"></script>
<script src="AwesomeAdventure.js"></script>
...
