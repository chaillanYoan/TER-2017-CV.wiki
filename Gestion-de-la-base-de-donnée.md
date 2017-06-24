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

![](http://imgur.com/cHEGjuO.png)

Les cellules encadrées contiennent tous les éléments qui seront dans les Curriculum Vitæ et de lettres de motivation lorsque les candidatures seront générées. Le programme se chargera de sélectionner aléatoirement les différents éléments pour générer les fausses candidatures.

### Notes importantes

- Ne pas laisser de ligne avec toutes les cellules vides au sein de la base de données.

- Les colonnes 1 et 2 doivent toujours contenir respectivement les prénoms et les noms. Le logiciel utilise ces colonnes pour créer les noms des document (en .doc).