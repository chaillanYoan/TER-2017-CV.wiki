Les données à randomiser doivent être inscrites dans un document au format .xls (document excel). La première ligne de chaque colonne décrit une catégorie de données. Les lignes suivantes donnent les différentes valeurs que prend une catégorie de données (voir tableau 1).

<u>Tableau 1 : exemple de document des données à randomiser (en .xls)</u>

![imageExcel](https://puu.sh/vKx7e/1bb206d152.png)
_____
## Detail du fonctionnement
_____
### Les deux premieres lignes

Les deux premieres lignes contiennent des informations necessaires au fonctionement du programme:

-La premiere ligne renseigne sur les champs texte qui seront remplacés dans les templates de cv lors de la génération.
en effet toutes les occurences de {{nom}} seront remplacé par un des elements de la colonne nom de la base de donnée.

-La deuxieme ligne permet de lier des colonnes ensemble, dans cet exemple on veux lier nom, prenom et adresse mail (car nos adresses mail peuvent contenir les nom et prenoms qui leurs sont associé), afin de parvenir a ce resultat les 3 sont liés par un nombre identique. veuillez noté que ce nombre peut etre n'importe quel entier positif.
![](https://puu.sh/vKxqT/c903b96b99.png)
les colonnes ayant une deuxieme ligne de meme couleur reste liée lors du mélange des cv.

### La base de donnée en elle même
![](https://puu.sh/vKxyK/033c2976e2.png)
Ici on stock toutes les personnes qui serviront au testing, le programme ce chargera de mélanger les differents elements entre eux pour creer differentes "personnes" et remplira des cv avec ces données, par exemple il devra utiliser
Alexandre, Morel et morelalexandre@gmail.com ensemble mais pourra l'associer avec le numero 00 00 00 00 00 et l'adresse 123, la couronne 13500

### Notes importantes

Ne pas laisser de ligne entierement vide au millieu de la base de donnée.