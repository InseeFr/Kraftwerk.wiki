## Stratégie de récupération des métadonnées

:arrow_right: voir la [documentation DDI / Kraftwerk](Documentation-technique/DDI)

## Objets de métadonnées

| Classe | Rôle |
| --- | --- |
| `Variable` | Contenir les métadonnées d'une variable. |
| `McqVariable` | Classe fille de `Variable` pour les QCM. |
| `UcqVariable` | Classe fille de `Variable` pour les QCU. |
| `VariableType` | Classe d'énumération pour les types de variables. |
| `Group` | Représenter un groupe de variables (cf. DDI). |
| `VariablesMap` | Classe principale pour contenir des métadonnées DDI. Orchestre les liens entre les variables et leur groupe. |

-> schema

## Lecture des métadonnées

Casse `DDIReader`.
