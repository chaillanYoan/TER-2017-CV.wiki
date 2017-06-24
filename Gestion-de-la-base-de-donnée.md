Les données à randomiser sont inscrites dans un document au format .xls (document excel). La première ligne de chaque colonne décrit une catégorie de données. Les lignes suivantes donnent les différentes valeurs que prend une catégorie de données (tableau 1).

<u>Tableau 1 : base de données à randomiser (en .xls)</u>

![imageExcel](http://imgur.com/6qVyscs.png)
_____
## Détails du fonctionnement
_____
### Les deux premières lignes

Les deux premières lignes contiennent des informations nécessaires au fonctionnement du programme:

-La première ligne renseigne les champs qui seront remplacés dans les templates de Curriculum Vitæ et de lettres de motivation lors de la génération des candidatures. Le texte de la première colonne est remplacé par un autre texte de la même colonne. Ce dernier est sélectionné aléatoirement. Par exemple, lorsque la première ligne d'une colonne se nomme << nom >>, toutes les occurrences {{nom}} les templates de Curriculum Vitæ et de lettres de motivation, le programme remplacera le texte << nom >> par un des texte à partir de la troisième ligne de la colonne << nom >>.

-La deuxième ligne permet de lier des colonnes ensemble en y associant un même numéro. Si l'on souhaite lier le nom, le prénom et le courriel alors la seconde ligne de chacune des colonne << nom >>, << prénom >> et << courriel >> doit avoir le même numéro. Le numéro doit être un entier positif.

![](http://imgur.com/nBZJhK5.png)

Dans l'exemple ci-dessus, les colonnes ayant une deuxième ligne avec la même couleur (et donc le même numéro) signifie que les lignes de chacune des colonnes seront associés lors de la création des candidatures.

### Les autres éléments de la base de données

![imageExcel](http://imgur.com/cHEGjuO.png

Ici on stock toutes les personnes qui serviront au testing, le programme ce chargera de mélanger les différents éléments entre eux pour créer différentes "personnes" et remplira des CV avec ces données, par exemple il devra utiliser
Alexandre, Morel et morelalexandre@gmail.com ensemble mais pourra l'associer avec le numéro 00 00 00 00 00 et l'adresse 123, la couronne 13500

### Notes importantes

- Ne pas laisser de ligne entièrement vide au milieu de la base de donnée.

- Les colonnes 1 et 2 doivent toujours contenir respectivement les prénoms et les noms des personnes, car se sont les colonnes utilisées par le logiciel pour créer les noms de sortie des CV créés.