# Briques fonctionnelles & couverture de test

Briques fonctionnelles par package. Les fonctionnalités sont décrites au niveau de la classe, pour plus de détails, voir la documentation des modules.

Couverture de tests unitaires via Junit 5.

**Checklist :**

| Fonctionnalité | Classe java | Contrat de la classe | Test ( :heavy_check_mark: / :x: ) |
| --- | --- | --- | --- |

### Package `inputs`

|  |  |  |  |
| --- | --- | --- | --- |
| lecture des properties | pas de classe spécifique | les properties sont récupérées dans _Launcher_ via les annotations Spring Batch | :heavy_check_mark: |
| lecture du fichier json utilisateur | UserInputs | Entrées : le dossier 'in' (qui vient des properties), le fichier json de l'utilisateur. La classe lit le fichier json et l'objet UserInputs contient les chemins des fichiers à passer dans le batch. Une exception est levée si l'utilisateur a mal renseigné le fichier (json malformé, paramètre obligatoire manquant ou valeur incorrecte). | :heavy_check_mark: |

### Package `metadata`

|  |  |  |  |
| --- | --- | --- | --- |
| objets de métadonnées | Variable, Group, VariablesMap | cf. diagramme de classe. | :heavy_check_mark: |
| lecture du variables.xml tiré du DDI | DDIReader | Entrée : chemin vers un DDI. Passage du xslt dédié sur le DDI, puis lecture de ce fichier. Sortie : un objet VariablesMap | :heavy_check_mark: |

### Package `rawdata`

|  |  |  |  |
| --- | --- | --- | --- |
| objets de données brutes | SurveyRawData, QuestionnaireData, GroupData, GroupInstance et leurs méthodes | cf. diagramme de classe | :heavy_check_mark: |

### Package `paradata`

todo

### Package `reportingdata`

todo

### Package `parsers`

|  |  |  |  |
| --- | --- | --- | --- |
| interface pour parser un fichier de données | DataParser | Entrées : chemin vers un fichier de données, les métadonnées du DDI dans un VariablesMap. Sortie : un objet SurveyRawData. | :heavy_check_mark: |
| instanciation d'un parser concret via un manager | DataParserManager | design pattern factory | :heavy_check_mark: |
| parser xforms | XformsDataParser | implémentation de DataParser pour les données Xforms | :heavy_check_mark: |
| parser lunatic json | LunaticJsonDataParser | implémentation de DataParser pour les données Lunatic format json | :x: |
| parser lunatic xml | LunaticXmlDataParser | implémentation de DataParser pour les données Lunatic format xml. Le parser a la responsabilité d'ajouter les variables FILTER_RESULT à la VariablesMap. | Collected :heavy_check_mark: Calculated :heavy_check_mark: Filter_result :heavy_check_mark: |
| parser des csv issus du papier | PaperDataParser | implémentation de DataParser pour les données papier. Le parser a la responsabilité d'identifier les variables QCU. | :heavy_check_mark: |

### Package `vtl`

|  |  |  |  |
| --- | --- | --- | --- |
| écriture d'un fichier json dataset à partir de SurveyRawData | VtlJsonDatasetWriter | Entrée : un objet SurveyRawData avec son VariablesMap. La classe écrit un fichier json au format attendu par Trevas. Sortie : le chemin vers le fichier json écrit dans le dossier système temp | :heavy_check_mark: |
| import d'un json dataset dans les bindings | VtlBindings | écriture du fichier + mapping par Trevas encapsulés dans la méthode _convertToVtlDataset_ | :heavy_check_mark: |
| lecture des variables d'un InMemoryDataset pour récupérer un objet de variables | VtlBindings | Entrée : le nom d'un dataset présent dans les bindings. Sortie : un VariablesMap | :heavy_check_mark: |
| évaluation d'un script vtl | VtlBindings | Entrée : un script vtl. La méthode évalue le script, les instructions vtl soumises modifies les datasets dans les bindings concernés. | :heavy_check_mark: |

### Package `dataprocessing`

|  |  |  |  |
| --- | --- | --- | --- |
| mécanisme de cascade traitement auto -> traitement script utilisateur | DataProcessing | Interface. Méthode abtraite _applyVtlTransformations_ avec en entrée le nom du dataset concerné et le chemin vers un script vtl (donné par l'utilisateur, null si l'utilisateur n'a pas donné de vtl) + des paramètres additionnels si besoin. La méthode génère puis exécute les instructions standard pour l'étape concernée (méthode _generateVtlInstructions_ implémentée dans les classes filles), puis exécute le vtl donné par l'utilisateur. | :white_check_mark: |
| instanciation au runtime de la bonne classe de processing pour les traitements mono-mode | UnimodalDataProcessing et ses implémentations + une classe manager | interface qui hérite de DataProcessing, classe manager et les implémenation concrètes. | ok |
| génération de script vtl pour le traitement standard du papier (recodage des QCU) | PaperDataProcessing |  | :heavy_check_mark: |
| génération de script vtl pour la réconciliation de données | Reconciliation |  | :heavy_check_mark: |
| génération de script vtl pour les niveaux d'information | InformationLevels |  | :heavy_check_mark: |

### Package `outputs`

|  |  |  |  |
| --- | --- | --- | --- |
| sélection des fichiers à écrire | OutputTables | À la fin du batch on a dans les bindings : un dataset par mode, un dataset multimode, un dataset par groupe (groupes décrits dans les DDI). On veut écrire uniquement une table par niveau de groupe (ie pas les mono-mode, ni le multimode). | :heavy_check_mark: |
| création du dossier de sorties | OutputTables | La classe prend en entrée le dossier 'out' des properties + le nom de la campagne (renseigné dans le json utilisateur), les fichiers sont enregistrés dans un sous dossier nommé du nom de la campagne. TODO: sous dossier avec timestamp ? | :heavy_check_mark: |
| écriture d'un CSV à partir d'un dataset VTL | CsvTableWriter | Entrée : un Dataset + chemin du fichier à écrire. La classe écrit le fichier CSV pour le dataset donné. | :heavy_check_mark: |

Pour les scripts d'import, pas de pipeline de test (à tester via les ide des langages concernés).

|  |  |  |  |
| --- | --- | --- | --- |
| écriture de scripts d'import | ImportScripts | Canevas pour la génération de scripts d'import pour Python/R/SAS pour importer les CSV avec les bons formats. | :heavy_check_mark: |
| R de base | ImportScripts | pas implémenté |  |
| R avec data.table | ImportScripts | implémenté sans l'argument "colClasses" pour les typages (R arrive pas à interpréter si la liste des variables est trop longue), mais data.table s'en tire bien. | :heavy_check_mark: |
| python avec pandas | ImportScripts | pas implémenté |  |
| SAS | ImportScripts | pas implémenté |  |

### Package `utils`

|                            |     |     |     |
| -------------------------- | --- | --- | --- |
| lecture de fichiers texte  |     |     |     |
| écriture de fichiers texte |     |     |     |
| lecture de fichiers json   |     |     |     |
| écriture de fichiers json  |     |     |     |
| lecture de fichiers xml    |     |     |     |
| écriture de fichiers xml   |     |     |     |

### Package `utils/xsl`

|  |  |  |  |
| --- | --- | --- | --- |
| éxecution d'un script xslt sur un fichier xml | SaxonTransformer | Entrées : chemin vers le xml input, chemin vers le xsl, chemin vers le fichier output |  |
