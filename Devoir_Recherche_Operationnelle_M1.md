# DEVOIR DE RECHERCHE OPÉRATIONNELLE
## Master 1 - Année Académique 2025-2026

**Durée:** 3 heures  
**Documents autorisés:** Calculatrice non programmable uniquement  
**Barème:** 100 points au total

---

## EXERCICE 1: PROGRAMMATION LINÉAIRE (30 points)

Une entreprise de fabrication de meubles produit deux types de tables: des tables standard (S) et des tables de luxe (L). La production nécessite trois ressources principales:

- **Bois:** 4 m² pour une table S, 6 m² pour une table L (disponibilité: 240 m²)
- **Main d'œuvre:** 2 heures pour une table S, 5 heures pour une table L (disponibilité: 150 heures)
- **Finition:** 3 heures pour une table S, 2 heures pour une table L (disponibilité: 120 heures)

Les profits unitaires sont de 60€ pour une table S et 100€ pour une table L.

### Questions:

**a) (5 points)** Formulez le problème de programmation linéaire pour maximiser le profit.

**b) (10 points)** Résolvez graphiquement ce problème:
   - Tracez les contraintes dans le plan (x₁, x₂)
   - Identifiez la région réalisable
   - Déterminez la solution optimale

**c) (8 points)** Calculez les variables d'écart pour la solution optimale. Quelles ressources sont saturées?

**d) (7 points)** Si le prix d'une table de luxe augmente à 120€, la solution optimale change-t-elle? Justifiez votre réponse en utilisant l'analyse de sensibilité.

---

## EXERCICE 2: MÉTHODE DU SIMPLEXE (25 points)

Considérez le problème de programmation linéaire suivant:

```
Maximiser: Z = 3x₁ + 5x₂ + 4x₃

Sous contraintes:
    2x₁ + 3x₂ + x₃ ≤ 18
    x₁ + 2x₂ + 2x₃ ≤ 12
    3x₁ + x₂ + 2x₃ ≤ 15
    x₁, x₂, x₃ ≥ 0
```

### Questions:

**a) (5 points)** Mettez le problème sous forme standard en introduisant les variables d'écart.

**b) (12 points)** Résolvez ce problème par la méthode du simplexe. Présentez tous les tableaux successifs jusqu'à l'optimalité.

**c) (5 points)** Identifiez les variables de base et hors-base à l'optimum. Quelle est la valeur optimale de la fonction objectif?

**d) (3 points)** Interprétez économiquement les variables d'écart à la solution optimale.

---

## EXERCICE 3: PROBLÈME DE TRANSPORT (20 points)

Une entreprise possède trois usines (U₁, U₂, U₃) et doit approvisionner quatre entrepôts (E₁, E₂, E₃, E₄). Les capacités de production, les demandes et les coûts unitaires de transport sont donnés ci-dessous:

| Usine/Entrepôt | E₁ | E₂ | E₃ | E₄ | Capacité |
|----------------|----|----|----|----|----------|
| **U₁**         | 8  | 6  | 10 | 9  | 150      |
| **U₂**         | 9  | 12 | 13 | 7  | 200      |
| **U₃**         | 14 | 9  | 16 | 5  | 100      |
| **Demande**    | 120| 80 | 110| 90 | 400      |

### Questions:

**a) (3 points)** Vérifiez que le problème est équilibré. Si non, équilibrez-le.

**b) (8 points)** Déterminez une solution initiale réalisable en utilisant la méthode du coin Nord-Ouest. Calculez le coût total associé.

**c) (9 points)** Améliorez cette solution en utilisant la méthode du stepping-stone ou MODI. Présentez la solution optimale et son coût.

---

## EXERCICE 4: THÉORIE DES GRAPHES (15 points)

Un projet de construction comprend les activités suivantes:

| Activité | Prédécesseurs | Durée (jours) |
|----------|---------------|---------------|
| A        | -             | 5             |
| B        | -             | 3             |
| C        | A             | 7             |
| D        | A, B          | 6             |
| E        | B             | 4             |
| F        | C, D          | 8             |
| G        | D, E          | 5             |
| H        | F, G          | 3             |

### Questions:

**a) (5 points)** Construisez le graphe PERT du projet.

**b) (6 points)** Déterminez le chemin critique et la durée minimale du projet en utilisant la méthode MPM (Méthode des Potentiels Metra).

**c) (4 points)** Calculez les marges totales et libres pour chaque activité. Quelles activités peuvent être retardées sans affecter la durée totale du projet?

---

## EXERCICE 5: PROGRAMMATION DYNAMIQUE (10 points)

Un investisseur dispose de 10 000€ à répartir entre trois projets. Les rendements attendus (en milliers d'euros) en fonction du montant investi sont donnés dans le tableau suivant:

| Montant investi (k€) | Projet 1 | Projet 2 | Projet 3 |
|----------------------|----------|----------|----------|
| 0                    | 0        | 0        | 0        |
| 2                    | 3        | 2        | 4        |
| 4                    | 6        | 5        | 7        |
| 6                    | 8        | 9        | 9        |
| 8                    | 10       | 11       | 10       |
| 10                   | 11       | 12       | 11       |

### Questions:

**a) (6 points)** Utilisez la programmation dynamique pour déterminer la répartition optimale des 10 000€ entre les trois projets. Présentez les tableaux de décision pour chaque étape.

**b) (4 points)** Quelle est la valeur maximale du rendement total? Quelle est l'allocation optimale?

---

## BONUS: QUESTION DE RÉFLEXION (5 points)

Discutez brièvement (maximum 10 lignes) des limites de la programmation linéaire dans la modélisation de problèmes réels. Donnez deux exemples de situations où les hypothèses de la PL ne sont pas respectées et proposez des alternatives méthodologiques.

---

## BARÈME RÉCAPITULATIF

- Exercice 1 (Programmation Linéaire): 30 points
- Exercice 2 (Méthode du Simplexe): 25 points
- Exercice 3 (Problème de Transport): 20 points
- Exercice 4 (Théorie des Graphes): 15 points
- Exercice 5 (Programmation Dynamique): 10 points
- Question Bonus: 5 points

**Total: 105 points (ramenés sur 100)**

---

## CONSIGNES IMPORTANTES

1. Toutes les réponses doivent être justifiées
2. Les calculs intermédiaires doivent être présentés
3. La clarté de la présentation sera prise en compte
4. Utilisez des notations mathématiques rigoureuses
5. Les graphiques doivent être tracés avec précision

**Bonne chance!**
