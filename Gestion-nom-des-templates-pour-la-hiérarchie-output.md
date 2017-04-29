Voici quelques exemples de noms de template de CV :
1P_NOM.doc, 2NOM.doc, 3Prénom Nom.doc, 3NOM, P_NOM.doc, NOM.doc .....

On peut voir que les noms des templates contiennent 2 informations importante : le ********type de template******** et le ********nom de sortie********.
   
***
   
### Le type du template
Le type du template est définie par le chiffre présent (ou non) au début du nom de fichier. Il peut ainsi y avoir jusqu'à un maximum de 10 types de templates différents de 0 à 9.
* Si un template commence par le chiffre 1 il sera créé dans : dossier_de_sortie/annonce_numero_X/type 1
* Si un template commence par le chiffre 2 il sera créé dans : dossier_de_sortie/annonce_numero_X/type 2
* Si un template commence par le chiffre 3 il sera créé dans : dossier_de_sortie/annonce_numero_X/type 3
* ...
* ...
* Si un template ********ne commence pas******** par un chiffre il sera créé dans : dossier_de_sortie/annonce_numero_X/
   
***
   
### Le nom de sortie
Le nom de sortie est définie par la suite du nom de fichier : P_NOM, NOM, Prénom Nom...
Ici on remplace par le nom et prénom de la personne du CV en respectant les définitions ainsi avec comme exemple Pierre Dupont on a :
* P_NOM devient P_DUPONT.doc
* NOM devient DUPONT.doc
* Prénom Nom devient Pierre Dupont.doc

   
***
   
### Conclusion
Pour conclure on va reprendre des exemples du début et définir leur nom et dossier de sortie, avec l'**annonce numéro 1** et la personne **Pierre Dupont** :
* nom de template -> chemin_de_sortie/nom_de_sortie.doc
* 1P_NOM.doc -> dossier_de_sortie/annonce 1/type 1/P_DUPONT.doc
* 2NOM.doc -> dossier_de_sortie/annonce 1/type 2/DUPONT.doc
* 3Prénom Nom.doc -> dossier_de_sortie/annonce 1/type 3/Pierre Dupont.doc