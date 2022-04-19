## Tests Fonctionnels avec Cucumber

[Cucumber](https://cucumber.io/) est un framework de tests pour le "Behavior Driven Development" qui permet de générer des tests fonctionnels simulant des scénarios d'utilisation d'une application.

Cucumber permet de transformer les scénarios d'une histoire en tests java automatisés, s'appuyant sur une suite de tests unitaires Junit qu'il orchestre.

Chaque étape d'un scénario est implémentée comme une méthode Java, appelée step. Le lien entre la description textuelle de l'étape et le code Java de la step est réalisé via des annotations.

![Cucumber](https://user-images.githubusercontent.com/54886154/161067832-beab2f44-b117-4f17-a915-baec14f6cbdb.png)
<div align="center">
 Un exemple de Test Cucumber
</div>

Chaque "brique" de l'application peut donc être testée grâce à un scénario d'utilisation, via Cucumber.

## Récupération des DDI

On teste la récupération des DDIs grâce à ce [test](https://gitlab.insee.fr/sic/service-agregation-echange-de-donnees/kraftwerk/-/blob/master/src/test/resources/features/do_we_get_ddis.feature).

## Récupération des variables

On teste la récupération des variables grâce à ce [test](https://gitlab.insee.fr/sic/service-agregation-echange-de-donnees/kraftwerk/-/blob/master/src/test/resources/features/do_we_get_variables.feature).

## Application des spécifications VTL

On teste la bonne applications des spécifications VTL sur un dataset présent dans les bindings grâce à deux tests :

- le [premier test](https://github.com/InseeFr/Kraftwerk/blob/main/kraftwerk-core/src/test/resources/features/do_we_apply_vtl_instruction.feature) permet de vérifier d'une simple instruction sera bien appliquée au dataset.
- le [second test](https://github.com/InseeFr/Kraftwerk/blob/main/kraftwerk-core/src/test/resources/features/do_we_apply_vtl_script.feature) permet de vérifier qu'on peut appliquer plusieurs instructions et qu'un script complet sera bien appliqué au dataset.

## Export d'un dataset Java et import en dataset VTL

On teste l'export et l'import des datasets grâce à ce [test](https://github.com/InseeFr/Kraftwerk/blob/main/kraftwerk-core/src/test/resources/features/do_we_export_datasets.feature). L'export et l'import sont testés en même temps, puisque le but ici est de confirmer qu'on convertit bien un dataset JSON en un dataset VTL. Le test fonctionnel Kraftwerk permet de vérifier qu'un dataset est bien récupéré et enregistré sans erreurs dans les bindings (ce qui garantit la structure des données) ainsi qu'une partie de leur contenu.

## Agrégation des datasets monomodaux

On teste l'agrégation des datasets grâce à ce [test](https://github.com/InseeFr/Kraftwerk/blob/main/kraftwerk-core/src/test/resources/features/do_we_aggregate.feature). L'agrégation se basant sur un script généré automatiquement en VTL, on teste le résultat final (nombre de variables du DDI, nombre d'observations, tests sur une variable particulière, ...).

Actuellement, on ne teste pas la bonne application d'un script VTL pendant l'agrégation.

## Chaîne complète

On teste la chaîne complète grâce à ce [test](https://gitlab.insee.fr/sic/service-agregation-echange-de-donnees/kraftwerk/-/blob/master/src/test/resources/features/main.feature).

L'avantage des Tests Cucumber est le fait de pouvoir ajouter autant d'étapes que nécessaires, pour lancer, à terme, la chaîne complète du batch sur des données de tests. Chaque brique étant contrôlée séparément dans d'autres tests, l'intérêt est alors de vérifier la succession des briques. On pourra alors vérifier que le résultat correspond à ce qu'on attend, sans contrôler les étapes intermédiaires.

## Incrémentation des données
Une fois la chaîne complète testée, on teste également le bon fonctionnement du batch sur plusieurs jours d'enquête à la suite, les données du jour X s'incrémentant aux données en sortie déjà existantes pour les jours 1 à X-1. On teste cela grâce à ce [test](https://gitlab.insee.fr/sic/service-agregation-echange-de-donnees/kraftwerk/-/blob/master/src/test/resources/features/do_we_increment.feature).
