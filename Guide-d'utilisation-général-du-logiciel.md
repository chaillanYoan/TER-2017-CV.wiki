# Première fenêtre

Une fois que le logiciel est lancé avec succès, l'interface graphique est la suivante :

![](http://imgur.com/BbsM6xK.png)

Les champs en rouge doivent être renseignés. Une fois qu'ils le sont, ils deviennent vert :

![](http://imgur.com/IvyHSdx.gif)

Il est possible d'avoir des informations sur l'objet de chaque bouton ou champ. Il vous suffit de laisser la souris dessus :
![](http://imgur.com/SWOqe0Z.gif)



### La base de données
La base de données contient toutes les informations qui sont randomisées. Elle doit être au format '.xls'. Aller [ici](https://github.com/chaillanYoan/TER-2017-CV/wiki/Gestion-de-la-base-de-donnée) pour plus de précisions sur la construction de la base de données.

![](http://imgur.com/H14AB0q.png)


### Les Templates des Curriculum Vitæ et des lettres de motivation

![](http://imgur.com/L2DcxJe.png)

Dans les deux grandes fenêtres centrales, il faut sélectionner les templates des Curriculum Vitæ et des lettres de motivation qui seront utilisés pour générer des candidats fictifs.

![](http://imgur.com/fyYOu4R.gif)

Le format des templates est en '.doc'.
Aller [ici](https://github.com/chaillanYoan/TER-2017-CV/wiki/Normes-des-templates) pour plus de précisions sur la construction des templates. 
Aller [ici](https://github.com/chaillanYoan/TER-2017-CV/wiki/Gestion-des-noms-des-templates-pour-la-hiérarchie-de-sortie) pour plus de précisions sur le nom à attribuer aux templates.

N.B : Il est possible de sélectionner plusieurs templates en même temps. Il faut sélectionner le premier document en restant appuyé sur 'maj', et sélectionner le dernier document d'une liste. Tous les documents entre le premier et le dernier documents seront sélectionnés. Il est aussi possible de supprimer un template sélectionné.

### Dossier de destination

![](http://imgur.com/ipkINaj.png)
C'est le dossier dans lequel les Curriculum Vitæ et les lettres de motivation seront générés pour chaque annonce.


### Nombre d'annonce, nombre de Curriculum Vitæ par annonce

![](http://imgur.com/XI6Ty5p.png)

Dans << Nombre d'annonces >>, il faut préciser le nombre d'annonces auquel on souhaite répondre. Dans << nombre de cv par annonce >>, on inscrit le nombre de candidatures qui doivent être créées pour chaque annonce.


### Options

On accède aux options en cliquant sur le signe '+' :

![](http://imgur.com/8cETz0X.gif)

La première option détermine la graine pour la génération aléatoire.
![](http://imgur.com/C1YlE91.png)

Si une graine est précisée, le logiciel produira les mêmes Curriculum Vitæ et les mêmes lettres de motivation aussi souvent que souhaité.

Il est possible d'assembler les Curriculum Vitæ et les lettres de motivation par type (ou qualité):
![](http://imgur.com/qWWLl0Z.png)

([Cliquez ici](https://github.com/chaillanYoan/TER-2017-CV/wiki/Gestion-des-noms-des-templaetes-pour-la-hiérarchie-de-sortie) pour plus de détails sur le type (ou la qualité). )

Liaison entre les Curriculum Vitæ et les lettres de motivation:

![](http://imgur.com/xRUV032.png)

En cochant cette case, l'utilisateur force le programme à générer des candidatures dont les Curriculum Vitæ et les lettres de motivation d'une même ligne fonctionnent par paires.
Par exemple, pour que la lettre de motivation de la première ligne du cadre de droite (1NOM LM) et que le Curriculum Vitæ de l'avant-dernière ligne du cadre de gauche (2Prénom Nom) soient utilisés pour une même candidature, on procède de la façon suivante :

![](http://imgur.com/zPA8bs1.png) 

Il faut faire descendre le template de la lettre de motivation de la première ligne vers l'avant-dernière ligne. On la sélectionne et on utilise les boutons << monter >> et << descendre >> :

![](http://imgur.com/fqEUX0z.gif)
Astuce : les raccourcis 'alt+e' et 'alt+d', remplacent <<monter >> et << descendre >>.

# Seconde fenêtre

Une fois que les champs sont renseignés, il ne reste plus qu'à générer les candidatures en cliquant sur << génération des résultats >> :  

![](http://imgur.com/Al3JrW5.png)

Une seconde fenêtre apparaît. Elle présente un tableau des combinaisons générées pour chaque candidature de chaque annonce.
Enfin, il ne reste plus qu'à valider les combinaisons du tableau et à attendre l'apparition d'un message pop-up qui confirme la création des candidatures.