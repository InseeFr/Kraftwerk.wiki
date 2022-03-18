# Stratégie de tests KraftwerK

On considère deux types de tests :

- Tests unitaires, avec Junit 5.
- Tests fonctionnels, avec le framework Cucumber.

## Organisation des données de tests dans le code

### Tests unitaires

`src/test/resources/unit_tests`

|  |  |
| --- | --- |
| `/data` | Fichiers de données générés pour tester unitairement les parsers. |
| `/data/lunatic_json` | Format Lunatic en .json. |
| `/data/lunatic_xml` | Format Lunatic en .xml. |
| `/data/paper` | Format papier (.csv). |
| `/data/xforms` | Format xforms (.xml). |
| `/dii` | DDI de tests pour Kraftwerk (vide pour l'instant, on utilise les DDI des tests fonctionnels). |
| `/out` | Poubelle pour les tests unitaires qui ont besoin d'écrire des fichiers. |
| `/paradata` | Paradonnées pour les tests unitaires. |
| `/reporting_data` | Données de suivi pour les tests unitaires. |
| `/user_inputs` | Fichiers de config utilisateur. Plusieurs cas de fichiers valides / invalides. |
| `/utils` | Fichiers pour tester les classes utilisaire. |
| `/utils/xslt` | Scripts pour tester l'exécution du XSL depuis Kraftwerk. |
| `/variables_xml` | Fichiers issus du passage du XSLT dédié sur des DDI. |
| `/vtl_scripts` | Divers scripts VTL. |

### Tests fonctionnels

`src/test/resources/features`

Description en Gherkin des scénarios à tester via Cucumber.

`src/test/resources/functional_tests`

|        |                                                        |
| ------ | ------------------------------------------------------ |
| `/in`  | Équivalent du dossier `/in` de l'application en main.  |
| `/out` | Équivalent du dossier `/out` de l'application en main. |

_Rappel :_ mode d'exécution de kraftwerk : une campagne =

- Un dossier dans le in/ dont le nom sera interprété comme étant le nom de la campagne en question. Ce dossier contient les données (d'enquête, de suivi, paradonnées) et métadonnées + les fichier de configuration de l'utilisateur.
- Un dossier dans le out/, généré par Kraftwerk si inexistant, avec le nom de la campagne

**Jeux de données pour les tests fonctionnels**

| Nom de la campgane | Description |
| --- | --- |
| LOG-2021-t01 | Enquête logement, premier test de juillet 2021. Données web, paradonnées + un échantillon de données de suivi. |
| LOG-2021-x01 | Test '0' pour la séquence 1 web. Données web + paradonnées. |
| LOG-2021-x12 | Test '1' pour la séquence 2 web. Données web. |
| LOG-2021-x21 | Test '2' pour la séquence 1 web. Données web. |
| LOG-2021-x22 | Test '2' pour la séquence 2 web. Données web. |
| SIMPSONS-v1 | Enquête de test Simpsons, première mouture. Données xforms et papier. |
| SIMPSONS-v2 | Enquête de test Simpsons, seconde mouture. TODO : générer des fichiers de données. |
| TIC-2021-a00 | Enquête TIC 2021. Pas de données car pas anonymisées. |
| TIC-2021-a00 | Enquête VQS 2021. Données réelles d'enquête anonymisées. Formats Xforms (enquête web) et papier. |
