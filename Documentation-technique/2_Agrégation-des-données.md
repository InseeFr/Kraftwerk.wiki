# Contexte

La première phase du batch est terminée, le batch compte désormais dans ses bindings VTL les différents datasets de chaque mode de collecte, avec leurs données collectées. L'objectif de cette seconde phase va désormais être de réconcilier ces données monomodes en un dataset unique, multimode, et d'exporter ce dataset en plusieurs tables regroupant les informations d'un même niveau de groupe. Pour une enquête classique auprès des ménages, cela se traduit notamment par une table "ménages", contenant les informations propres au ménage même, et une table "individus", contenant les données collectées individuelles sur les habitants du ménage.
<img align="right" width="400" src="https://user-images.githubusercontent.com/54886154/161060444-ddc08e0a-eef5-4402-a557-9eb85e25bffa.png">

Deux grandes phases vont alors se succéder :

- On réconcilie les données monomodes en un dataset unique et multimode. Une étape réalisée entièrement en VTL. C'est également là que pourra se faire, à terme, les traitements des doublons éventuels, grâce aux spécifications du concepteur.

---

- On exporte les données dans des tables destinées à l'aval. On récupère les blocs de variables du questionnaire grâce aux DDI de références. Chaque bloc donnera lieu à un fichier de sortie. Les fichiers de sortie sont alors produits selon ce modèle, au format csv, à destination de l'aval des enquêtes.

## 2.1 - Agrégation des données monomodes

On a donc les données monomodes regroupées au sein des _bindings VTL_, un espace de stockage des objets VTL dans Java. L'agrégation même se déroule par défaut en VTL, grâce à des instructions générées automatiquement dans un script d'agrégation. Dans la version V1 de Kraftwerk, ce script garde les identifiants, partie obligatoire des datasets, ainsi que les variables communes aux différents modes. À terme, ce script sera implémenté pour garder les toutes les données du DDI de référence multimode, ce qui n'existe pas aujourd'hui (les enquêtes multimodes ayant un DDI par mode).

Si le concepteur souhaite appliquer certains spécifications pendant l'agrégation, il en a l'opportunité, afin de créer des variables calculées multimodes, de retirer d'éventuels doublons ou de préciser comment les traiter... Pour ce faire, il lui faudra noter dans le [fichier de paramétrage](https://gitlab.insee.fr/sic/service-agregation-echange-de-donnees/kraftwerk/-/wikis/Documentation-utilisateur/Fichier-de-param%C3%A8trage), dans le champ _"pre_aggregation_specifications"_ le chemin vers le script VTL en question.

## 2.2 - Export des tables Aval

L'export des tables aval se fait selon le niveau de groupe des variables du DDI. Les variables au niveau racine, notamment d'adressage, sont exportées dans une table commune. Les variables appartenant à un groupe précis de variables, comme les variables individuelles typiquement, sont exportées dans une table à part. Si le concepteur le souhaite, il peut faire appliquer des spécifications après l'étape d'agrégation, afin possiblement de créer des nouvelles variables à partir des données agrégées, ou de supprimer certaines variables désormais obsolètes pour l'aval.
L'export des tables aval se fait selon le niveau de groupe des variables du DDI. On crée plusieurs scripts VTL qui vont permettre de générer chacun une table intermédiaire, à partir de la table multimode. À l'issue de cette étape, on crée :

- La table des variables du groupe racine. Pour une enquête classique ménages-individus, cela correspond à la table des logements.
- Une table par groupe de variables. Cela correspond à la table des individus pour une enquête ménages-individus, mais également, dans le cas d'enquêtes plus diversifiées comme Mobilités, à la table des véhicules, des voyages, etc.
- Une table spécifique si le concepteur souhaite en créer une, via les scripts VTL, afin de regrouper des informations de plusieurs groupes à la fois par exemple. Cette étape est à implémenter et à tester actuellement.

## 2.3 - Scripts d'import
En simultané de l'export des fichiers aval sont produits des scripts R et SAS pour les importer dans l'outil aval souhaité. Chaque script contient les procédures générées automatiquement pour importer les différentes tables, nécessitant uniquement de la part de l'utilisateur la spécification du chemin où seront déposés les fichiers. La première partie de chaque script contient l'import standard de R ou SAS, et une seconde partie spécifie les format des colonnes, avec les métadonnées.

### 2.3.1 - Script R
Le script R est un fichier nommé _import_with_data_table.R_.
La première partie du script décrit un data.table::fread classique avec un encodage en UTF-8 (pour ne pas corrompre les valeurs des réponses contenant des caractères spéciaux).

La seconde partie est une liste d'intructions spécifiant le format de chaque colonne (R n'a pas besoin d'informations sur la taille d'une variable)
Les valeurs sont les suivantes : 
- Variable texte : RACINE$varChar<- as.character(RACINE$varChar). Les variables créées par des spécifications VTL sont des variables texte par défaut.
- Variable numérique décimale : RACINE$varNum<- as.numeric(RACINE$varNum)
- Variable numérique entière: RACINE$varInt<- as.integer(RACINE$varInt)
- Variable booléenne : RACINE$varBool<- as.logical(RACINE$varBool)
- Variable date : RACINE$varDate<- as.Date(RACINE$varDate)


_Note : R a son propre format standard de variables booléennes. Dans Kraftwerk, les valeurs sont conservées à 0 et 1 pour **false** et **true** respectivement,dans les csv d'entrée la valeur de ces variables est de 0 et 1 également mais lors de l'import R les valeurs reviennent à un format **false** et **true**._


### 2.3.2 - Script SAS 
Le script SAS est un fichier nommé _import.sas_.

La première partie du script spécifie le chemin du dossier où l'utilisateur dépose les exports.

La seconde partie est une procédure d'import de chaque fichier contenant : 
- Une succession d'instructions INFORMAT de SAS (pour indiquer le typage des colonnes affichées dans SAS)
- Une succession d'instructions FORMAT de SAS (pour indiquer le typage des colonnes lors de calculs). Cette étape est la même que la première étape au niveau des formats de variables, avec uniquement le libellé "FORMAT" au lieu de "INFORMAT".
- Une succession d'instructions pour indiquer à SAS si la variable est caractère ou numérique (essentielle pour SAS pour récupérer les données en entrée.)

Concernant la longueur des variables, le format des variables est globalement le même que celui des métadonnées du DDI, à l'exception : 
- Des variables numériques, qui sont d'au moins de longueur 3, et qui n'ont pas de spécification des valeurs décimales. Pour une variable de longueur 4.2 dans le DDI, on aura ainsi une instruction SAS avec une longueur de 6 (longueur de la partie entière et longueur de la partie décimale).
- Des variables booléennes, qui sont considérées comme des variables caractères de longueur 1 dans SAS, avec pour valeurs standardisées 0 ou 1. Dans le DDI le format n'est pas explicitement déclaré.
- Les variables créées par des spécifications VTL ont un format standard, caractère de longueur 255.
