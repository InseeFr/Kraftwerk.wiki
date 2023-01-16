## Contexte

<img align="right" width="320" src="https://user-images.githubusercontent.com/54886154/161067762-26eabc72-aeb7-442e-a104-6aade31ed987.png">

En supplément des données collectées propres à une enquête, Kraftwerk récupère également des données supplémentaires sur les interrogations, comme les paradonnées, les données de suivi...

Ces données sont récupérées en plus des données collectées, et sont intégrées aux variables du DDI déjà existantes lors de l'étape 1 de construction des datasets modomodaux. Les informations sont présentes à la suite des données simples.

## Paradonnées

Les paradonnées regroupent les informations sur tout événement métier lors d'une réponse à une enquête :

- Capture d'information sur la **session** : horodatage, création et type de sortie (sauvegarder&quitter, time-out, déconnexion brutale), type de matériel utilisé.
- Capture d'information sur les **champs de collecte** : horodatage entrée/sortie et différentes valeurs saisies à l'entrée/sortie du champs
- Capture d'information sur les **comportements internes** de type filtre et contrôle : horadatage, type d'événement, valeur du filtre/contrôle avant/après
- Capture d'information sur les **objets 'cliquables'** (boutons enregistrer, quitter, info-bulles, liens) : horodatage des clics

Kraftwerk récupère des informations sur les paradonnées, les met en forme, et les inclut au fichier Racine. Actuellement, le prototype renvoie :

- Le nombre d'orchestrateurs impliqués dans une session.
- La durée totale de la session.

## Données de suivi

Les données de suivi donnent toutes les informations nécessaires pour suivre les états par lesquels passent une UE lors d'une enquête, notamment :

- Les données d'adressage, ainsi que les informations de contact.
- Les identifiants de l'UE.
- Les états de l'unité enquêtée.

Kraftwerk récupère des informations sur les données de suivi, les met en forme, et les inclut au fichier Racine. Actuellement, le prototype renvoie notamment la liste des états par lesquels passe une unité enquêtée.
