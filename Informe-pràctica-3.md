En aquesta pràctica primer de tot he creat una carpeta anomenada **pi_3** i li he pujat el codi de teoria "04 Opcions De Joc". Seguidament, he actualitzat el menú principal amb un botó que redirigeixi a l'index.html de dins el pi_3. Després he actualitzat tots els botons de sortida del pi_3 perquè siguin funcionals i retornin a la seva pantalla anterior.

Per poder canviar el numero de cartes de la partida, s'havia d'aconseguir les dades de les opcions que s'havien entrat:
`var json = localStorage.getItem("config") || '{"cards":2,"dificulty":"hard"}';`
`options_data = JSON.parse(json);`
`this.num_cards = options_data.cards;`

Per mostrar els items de les cartes un moment


Cada vegada que he acabat un apartat, he tancat les issues.