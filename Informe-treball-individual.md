## Introducció
El treball individual consisteix a implementar el joc Memory utilitzant VUE.js v2 per menús i Phaser.io v3 pel joc agafant com a base l’implementat a classe "06 Motor De Jocs".

## Descripció del disseny del joc
El treball es troba a la carpeta anomenada **pi**.
Quan entrem dintre el joc ens trobem amb un menú que ens permet:
* Jugar: S'obre un altre menú que ens permet:
	* Phaser Game Mode 1: Es juga un sol nivell amb les opcions triades a l'apartat d'**Opcions**.
	* Phaser Game Mode 2: Cada vegada que es completa un nivell passa el següent el qual s'augmenta la dificultat (més cartes, menys temps, mées penalitzacions...).
	* Start Game: Joc bàsic d'un sol nivell (Vue.js).
* Puntuació: Rànquing de punts del mode 2.
* Opcions: Menú per canviar el nombre de cartes i la dificultat.
* Carregar: Llistat amb les partides guardades, les quals pots recuperar en el moment que s'havien guardat.
* Sortir: Tornar al menú anterior de pràctiques.

## Descripció de les parts més rellevants de la implementació
### Fer un menú principal en VUE.js
A l'arxiu **indeix.html** he canviat tots els botons:
	hola
	<button class="button" v-on:click="jugar()">Jugar</button>

I connectant amb Vue.js i l'arxiu corresponent **menu_controller.js**.
A l'arxiu **menu_controller.js** he creat un nou Vue pel menú i he creat cada mètode per entrar en les diferents opcions del menú.

	start_game(){
			sessionStorage.clear();
			name = prompt("User name");
			sessionStorage.setItem("username", name);
			loadpage("./html/game.html");
		}

	jugar(){
			loadpage("./html/jugar.html");
		}

### Implementar el joc en Phaser.io 
Primer de tot es criden les opcions que s'han triat a la configuració i el nom del jugador, tot això es guarda en variables.

	this.player = sessionStorage.getItem("username","unknown");
	var json = localStorage.getItem("config") || '{"cards":2,"dificulty":"hard"}';
	var options_data = JSON.parse(json);
	numCartes = options_data.cards;
	dificultat = options_data.dificulty;

A partir de la dificultat s'estableix el temps que es veuran les cartes en cas d'error i els punts que es restaran.
			
	if (dificultat == "easy"){
		temps = 2000;
		puntsRestar = 5;
	}
	else if (dificultat == "normal"){
		temps = 1000;
		puntsRestar = 10;
	}
	else{
		temps = 500;
		puntsRestar = 20;
	}

Un cop ja se sap com ha de ser la partida es crea la baralla de cartes aleatòriament i es mostra per pantalla del revés.
A partir d'aquí se segueix la implementació que es va fer a classe, però restant els punts que s'han establert. Si es comet un error, es guarden les cartes que estan girades i es mostren durant el temps que també s'havia establert al principi.

	var error = [];
	let aux = 0;

	for(let i = 0; i < numCartes*2; i++){
		for (let c = 0; c < numCartes; c++){
			for (let f = 0; f < 2; f++){
				let imatge = this.add.image(this.cameras.main.centerX+125*c-96*numCartes/2, this.cameras.main.centerY-128*numCartes/2+150*f, arraycards[aux]);
				error.push(imatge);
				aux++;
			}
		}
	}

	setTimeout(() =>{
		for (let i = 0; i < numCartes*2; i++){
			error[i].destroy();
		}
	},temps);

En el cas del mode 2 tot això es manté igual, la diferència està quan es completa el nivell. En aquest moment, es restableix l'`score` i el `correct`, s'augmenta la dificultat la qual primer augmenta les cartes (fins a un límit de 6) i després s'augmenta el temps i els punts que es resten. Tota aquesta nova configuració s'actualitza i es reinicia l'escena.

	if (this.correct >= numCartes){
        	this.score=100;
                this.correct = 0;
                if (numCartes<6) numCartes++;
                if (dificultat=="easy"){
                	dificultat = "normal";
        	}
                else if (dificultat == "normal"){
                	dificultat = "hard";
                }
                puntsRestar +=10;
                options_data.cards = numCartes;
		options_data.dificulty = dificultat;
		options_data.puntsPerd = puntsRestar;	
		sessionStorage.setItem("config", JSON.stringify(options_data));
		this.scene.restart();
	}

### Implementar un sistema de guardar i carregar partida
Per guardar partides he creat un botó amb Phaser i quan es clica fa tot el procediment de guardar la partida.
Aquest procediment comença per guardar la situació de les cartes (les que estan mostrades i les que no).
Després es crea la variable `partida` la qual guardarà totes les dades.

	let partida = {
		scoreGuardat: this.score,
		correctGuardat: this.correct,
		playerGuardat: this.player,
		numCartesGuardat: numCartes,
		dificultatGuardat: dificultat,
		tempsGuardat: temps,
		puntsRestarGuardat: puntsRestar,
		arraycardsGuardat: arraycards,
		situacioCartesGuardat: situacioCartes,
		mode: 1
	};

Després aquesta partida es guarda a l'`arrayPartides` que tenim al localStorage.

Ara al principi de la partida es mira si la partida que s'està obrint és guardada o no, en el cas que ho sigui es guarda a la variable `partidaGuardada` i totes les variables de la partida s'actualitzen de les que tenim guardades en aquesta variable. Després es mostren les cartes controlant les que ja estaven completades i les que no en el moment que es va guardar. 

## Conclusions i problemes trobats
El funcionament del joc és l'esperat, però he tingut problemes per saber com centrar les cartes i el botó a Phaser i no ha quedat com m'hagués agradat. Per altre costat, quan es guarden les partides del mode 2, es tornen a obrir i es volen tornar a guardar surt la partida duplicada i no en el mateix lloc.