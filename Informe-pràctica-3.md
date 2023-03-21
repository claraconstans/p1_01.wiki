En aquesta pràctica primer de tot he creat una carpeta anomenada **pi_3** i li he pujat el codi de teoria "04 Opcions De Joc". Seguidament, he actualitzat el menú principal amb un botó que redirigeixi a l'index.html de dins el pi_3. Després he actualitzat tots els botons de sortida del pi_3 perquè siguin funcionals i retornin a la seva pantalla anterior.

Per poder canviar el nombre de cartes de la partida, s'havia d'aconseguir les dades de les opcions que s'havien entrat:

	var json = localStorage.getItem("config") || '{"cards":2,"dificulty":"hard"}';
	options_data = JSON.parse(json);
	this.num_cards = options_data.cards;

Per mostrar els ítems de les cartes un moment, primer he canviat que quan es mostrin al principi ho facin mostrant l'ítem. Seguidament que es mostrin, he fet el `setTimeout` amb un for per tornar a canviar la texture a "back" a les cartes actuals:

	setTimeout(() => {
		console.log("Delayed for 1 second.");
		for (var i = 0; i < this.current_card.length; i++){
			Vue.set(this.current_card, i, {done: false, texture: back});
		}
	}, 1000);

Després de fer diferents proves completant el joc i he observat que hi ha vegades que la puntuació varia tot i fer totes les parelles correctament a la primera. Per resoldre el problema trobat he creat un booleà `mostrantCartes` que està a true quan s'estan mostrant les cartes al principi i quan acaben es posa false.
Aquest boolea l'he fet servir a watch perquè la funció es dugui a terme després que s'hagin mostrat i així no variï la puntuació perquè es mostrin al principi.

En últim lloc, faltava modificar el funcionament tenint en compte la dificultat. Primer de tot he aprofitat la crida de les opcions que he utilitzat per canviar el nombre de cartes, la qual també he afegit guardar la dificultat que han entrat::

	if (options_data.dificulty == "easy"){
		this.dificulty = 1;
	}
	else if (options_data.dificulty == "normal"){
		this.dificulty = 2;
	}
	else{
		this.dificulty = 3;
	}
Depenent de la dificultat li he assignat un número perquè sigui més fàcil fer variar el nombre de segons i de punts que canviïn.
Per canviar el temps he canviat per `1000/this.dificulty` en el `setTimeout` i per canviar els punts he posat `100 - this.bad_clicks * 15 * this.dificulty` en la funció `score_text`

Cada vegada que he acabat un apartat, he tancat les issues.