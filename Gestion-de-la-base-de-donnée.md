Les données à randomiser doivent être inscrites dans un document au format .xls (document excel). La première ligne de chaque colonne décrit une catégorie de données. Les lignes suivantes donnent les différentes valeurs que prend une catégorie de données (voir tableau 1).

<u>Tableau 1 : exemple de document des données à randomiser (en .xls)</u>

![imageExcel](https://puu.sh/vKx7e/1bb206d152.png)
_____
## Détails du fonctionnement
_____
### Les deux premières lignes

Les deux premières lignes contiennent des informations nécessaires au fonctionnement du programme:

-La première ligne renseigne sur les champs texte qui seront remplacés dans les templates de CV lors de la génération.
en effet toutes les occurrences de {{nom}} seront remplacé par un des éléments de la colonne nom de la base de donnée.

-La deuxième ligne permet de lier des colonnes ensemble, dans cet exemple on veux lier nom, prénom et adresse mail (car nos adresses mail peuvent contenir les nom et prénoms qui leurs sont associé), afin de parvenir a ce résultat les 3 sont liés par un nombre identique. veuillez noté que ce nombre peut être n'importe quel entier positif.
![](https://puu.sh/vKxqT/c903b96b99.png)
les colonnes ayant une deuxième ligne de même couleur reste liée lors du mélange des CV.

### La base de donnée en elle même
![](https://puu.sh/vKxyK/033c2976e2.png)
Ici on stock toutes les personnes qui serviront au testing, le programme ce chargera de mélanger les différents éléments entre eux pour créer différentes "personnes" et remplira des CV avec ces données, par exemple il devra utiliser
Alexandre, Morel et morelalexandre@gmail.com ensemble mais pourra l'associer avec le numéro 00 00 00 00 00 et l'adresse 123, la couronne 13500

### Notes importantes

- Ne pas laisser de ligne entièrement vide au milieu de la base de donnée.

- Les colonnes 1 et 2 doivent toujours contenir respectivement les prénoms et les noms des personnes, car se sont les colonnes utilisées par le logiciel pour créer les noms de sorrtie des CV créés.