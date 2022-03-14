# Projet d'utilisation de cette plateforme pour les législatives

Lors des élections législatives, les électeurs désignent les députés qui siègent à l'Assemblée nationale.
<br>
Les élections législatives sont organisées les 12 et 19 juin 2022, soit deux mois après l’élection présidentielle.

[Toutes les informations concernant les législatives](https://www.vie-publique.fr/questions-reponses/283409-legislatives-2022-lessentiel-en-questions-reponses)
<br>

[Cartographie des résultats des législatives de 2017](https://www.cartosport.com/legislatives/)
<br>
<img src="https://user-images.githubusercontent.com/19731340/157612852-2797814f-23fb-4096-af87-a936e04e72f5.png" width="350">
<br>
[ Observatoire citoyen de l'activité parlementaire](https://www.nosdeputes.fr/)

## Cahier des charges

Les fonctionnalités attendues seraient :
<br>
* Liste des circonscriptions (Au lieu d'un élu, la fiche de base sera une circo).
* Possibilité de s'assigner la recherche de candidature pour une circo
* On garde les systèmes de statuts / possibilité d'écrire des notes
  * Statuts envisagés : Sans candidature citoyenne, démarches en cours, candidature envisagée, candidature déclarée, adhérent caisse claire…
* Carte des circos et de l'état de celles-ci (authentification nécessaire)
* Gestion de création des comptes via un SSO externe (CivicID ?)
<br>

Listes des données intéressantes pour la démarche de recherche de candidatures :
<br>
* Le nombre de bureaux de vote sur la circo
* Les résultats des législatives 2017 par bureau de vote (1er et 2e tour)
* Le nombre de bénévoles mobilisables dans chaque circo (collectif Taubira avec une distribution par département pour simplifier ou alors par circo ce qui serait idéal)
* Les députés sortants
* Les résultats des législatives 2017 (1er et second tour) par circo puis par bureaux de vote par circo
* Les résultats des législatives de 2012 (second tour surtout) L’idée est de savoir quel était la couleur politique de la circo avant l’irruption du phénomène LREM
 
Sources de données :
[Data gouv élections]( https://www.data.gouv.fr/fr/pages/donnees-des-elections/)

<br>
Utilisation éventuelle avec CivicID de Civic Power :

1. L'appli web demande de s'authentifier
2. Si la personne n'a pas de compte CivicID, demande de création.
3. Une fois que la personne a un compte elle s'authentifie
4. La personne a accès à l'application, avec des paramètres (type de droits) gérés par l'application






