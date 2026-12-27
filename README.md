# Customer Marketing Analysis

Projet de Data Mining sur 2 240 clients : prédire qui répondra à une campagne marketing et
regrouper les clients selon leur comportement d'achat.

## Données

[Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)
(Kaggle) : profil, dépenses par catégorie, canaux d'achat et réponses aux campagnes. Seulement
15 % des clients ont répondu à la dernière campagne.

## Démarche

1. Exploration : distributions, valeurs manquantes, valeurs aberrantes, corrélations
2. Préparation : ancienneté du client, totaux d'achats, imputation du revenu, encodage
3. Prédiction de la réponse avec une Random Forest
4. Segmentation avec K-Means, nombre de groupes choisi par coude et silhouette

## Résultats

### Prédiction (448 clients de test)

| Accuracy | Précision | Rappel | F1 |
|---|---|---|---|
| 0,877 | 0,611 | 0,493 | 0,546 |

L'accuracy est trompeuse : répondre toujours « non » donnerait déjà 0,850. Le modèle retrouve
environ un client intéressé sur deux.

![Matrice de confusion](images/matrice_confusion.png)

### Segmentation (K = 2, silhouette 0,386)

| Groupe | Clients | Revenu moyen | Dépenses moyennes | Achats moyens |
|---|---|---|---|---|
| Forte valeur | 959 (43 %) | 70 860 | 1 201 | 19,6 |
| Faible activité | 1 281 (57 %) | 38 297 | 160 | 7,3 |

![Segments de clients](images/segments.png)

## Lancer le notebook

    git clone https://github.com/souhail-elbettachi/Customer-Marketing-Analysis.git
    cd Customer-Marketing-Analysis
    python -m venv .venv
    source .venv/bin/activate        # Windows : .venv\Scripts\activate
    pip install -r requirements.txt
    jupyter lab notebooks/

Le rapport complet est dans `report/`.

## Limites et suite

- Un seul découpage entraînement/test et un seul modèle : une validation croisée et une
  comparaison avec d'autres modèles rendraient le résultat plus solide.
- Le seuil de décision de 0,5 n'est pas réglé. L'abaisser augmenterait le rappel.
- Deux groupes donnent la meilleure silhouette, mais une segmentation assez grossière.

## Auteurs

Ali Nouar et Souhail El Bettachi, Master Big Data & Intelligence Artificielle, Université Ibn Tofail.
Encadrement : Pr. Sanae Baqqass.
