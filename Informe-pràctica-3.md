En aquesta pràctica primer de tot he creat una carpeta anomenada **pi_3** i li he pujat el codi de teoria "04 Opcions De Joc". Seguidament, he actualitzat el menú principal amb un botó que redirigeixi a l'index.html de dins el pi_3. Després he actualitzat tots els botons de sortida del pi_3 perquè siguin funcionals i retornin a la seva pantalla anterior.

Per poder canviar el numero de cartes de la partida, s'havia d'aconseguir les dades de les opcions que s'havien entrat:
`var json = localStorage.getItem("config") || '{"cards":2,"dificulty":"hard"}';`
`options_data = JSON.parse(json);`
`this.num_cards = options_data.cards;`

Per mostrar els items de les cartes un moment, primer he canviat que quan es mostrin al principi ho facin mostrant l'item. Seguidament de que es mostrin, he fet el setTimeout amb un for per tornar a canviar la texture a "back" a les cartes actuals
>   setTimeout(() => {
>   		console.log("Delayed for 1 second.");
>   		for (var i = 0; i < this.current_card.length; i++){
>   			Vue.set(this.current_card, i, {done: false, texture: back});
>   		}
>   }, 1000);

Cada vegada que he acabat un apartat, he tancat les issues.