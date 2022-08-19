# Fiches batch Kraftwerk

## 1.1.1 Règles d'exécution

**Description fonctionnelle**

Ce batch est inclus dans le programme Métallica. Il a pour objectif :

* de récupérer les données collectées au cours d'une enquête ;
* d'y appliquer les spécifications des concepteurs ;
* de ressortir des tables utilisables par l'aval des enquêtes et les gestionnaires de suivi.

**Règle de planification** : Règle calendaire

**Type traitement** : interface batch

**Exécution** : exclusif

**Reprise globale** : Interdite

# 1.2 Description des unités de traitement

## 1.2.1 Batch principal

**Description fonctionnelle**
Récupération des données, paradonnées et données de suivi collectées, application des spécifications des concepteurs et sortie des tables utilisables par l'aval.


**Règle d'exécution**

**Lancement :**
```
CLASSPATH=$(JARS=(/opt/insee/kraftwerk/dv/lib/kraftwerk-batch.jar); IFS=:; echo "${JARS[*]}")
export CLASSPATH
PROPERTIES="/opt/insee/kraftwerk/dv/properties"

echo "--------------------------------"
echo "- LANCEMENT DU BATCH KRAFTWERK -"
echo "--------------------------------"
echo $CLASSPATH

java -Xms512m -Xmx1024m -Dproperties.path=$PROPERTIES -jar $CLASSPATH

echo "--------------------------------"
echo "---     FIN D'EXECUTION      ---"
echo "--------------------------------"

```

**Options** : aucune

**Durée** : <1h

**Paramètres** : aucun

**Entrée externe (fichier en entrée)** : Fichier de paramétrage, fichiers à déposer dans in/NOM_ENQUETE/, incluant fichiers de données collectées, de paradonnées, de données de suivi, DDI (optionnels), script VTL de spécifications

**Entrée sortie (fichier intermédiaire)** :

**Sortie résultat (fichier en sortie)** : out/NOM_ENQUETE/ : fichiers en sortie, scripts d'intégration sous SAS et R

**Log**

### **Codes retour**

- 0 sans erreur 
- 201 anomalie non bloquante -> Prévenir Équipe Projet Métallica
- 202 arrêt -> Prévenir Équipe Projet Métallica
- 203 arrêt anomalie fonctionnelle -> Prévenir Équipe Projet Métallica

**Responsable du traitement** : Équipe Métallica - Alice Lambois, Loïc Henninger

# Éléments pour tester le batch

**Base de données** : aucune

**SQL à exécuter avant le batch** : néant

**Résultats attendus :** : code 0 et production des fichiers ci-dessus

**Pour relancer le batch** : réitérer opération
