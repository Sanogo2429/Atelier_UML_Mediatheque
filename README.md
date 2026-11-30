# Atelier UML – Médiathèque en ligne

EPSI · Bachelor · UMLE519 – Modélisation des données & UML

## Équipe et répartition

| Membre | Branche | Travaux |
|---|---|---|
| CHERIF | `cherif/tp1-tp2` | TP 1 Cas d'utilisation · TP 2 Diagramme de classes |
| ABDOULAYE | `abdoulaye/tp3-tp4` | TP 3 Diagramme d'objets · TP 4 États-transitions |
| SANOGO | `sanogo/tp5-tp6` | TP 5 Diagramme d'activités · TP 6 Séquence + communication |
| Ensemble | `main` | Dossier `4_ENSEMBLE` : tous les diagrammes réunis |

## Organisation du dépôt

```
1_CHERIF_TP1-TP2/       TP1_cas_utilisation, TP2_diagramme_classes
2_ABDOULAYE_TP3-TP4/    TP3_diagramme_objets, TP4_etats_transitions
3_SANOGO_TP5-TP6/       TP5_diagramme_activites, TP6_sequence_communication
4_ENSEMBLE/             les PNG finaux de tous les TP
5_RENDU/                explication détaillée des diagrammes (PDF pour le professeur)
```

L'explication détaillée de chaque diagramme, organisée par membre, est dans [5_RENDU/Atelier_UML_Mediatheque_Explication_CHERIF_ABDOULAYE_SANOGO.pdf](5_RENDU/Atelier_UML_Mediatheque_Explication_CHERIF_ABDOULAYE_SANOGO.pdf).

Chaque diagramme existe en source PlantUML (`.puml`) et en image (`.png`).

## Régénérer une image

```bash
plantuml -charset UTF-8 chemin/vers/diagramme.puml
```

## Workflow Git

1. `main` contient la structure de départ.
2. Chaque membre travaille sur sa branche et la pousse.
3. Les branches sont fusionnées dans `main`, puis le dossier `4_ENSEMBLE` est ajouté.
