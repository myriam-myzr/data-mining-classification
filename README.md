# Data Mining — Classification supervisée et non supervisée

Projet universitaire en binôme · Licence MIASHS · Novembre 2025

Deux études menées avec **Orange Data Mining** et l'extension **Text Mining**, afin de comparer une démarche exploratoire sans étiquettes et une démarche prédictive avec une variable cible.

## 1. Analyse non supervisée d'avis clients

**Objectif :** identifier des groupes d'avis sur des lits à partir de leur contenu textuel, sans utiliser les annotations de sentiment pour le clustering.

Chaîne de traitement :

	récupération des avis → sélection des commentaires → prétraitement linguistique
	→ Bag of Words → distances cosinus → classification hiérarchique
	→ dendrogramme, nuages de mots et interprétation des groupes

Le clustering fait apparaître trois groupes interprétés comme des avis axés sur le confort et la qualité, le rapport qualité-prix, et des problèmes de stabilité ou de finition. Cette segmentation est exploratoire ; elle ne constitue pas un classificateur de sentiments validé.

## 2. Classification supervisée des services hospitaliers

**Objectif :** comparer quatre algorithmes pour prédire la catégorie de service hospitalier associée aux variables d'un jeu de données réduit issu de données publiques.

- Préparation de 95 observations et sélection des variables.
- Séparation apprentissage (76 observations) / test (19 observations).
- Régression logistique, Random Forest, kNN et Naive Bayes.
- Évaluation dans Test & Score, matrices de confusion et analyse des erreurs.

### Performances sur le jeu de test

| Modèle | Exactitude (CA) |
|---|---:|
| Régression logistique | 52,6 % |
| Random Forest | 47,4 % |
| kNN | 42,1 % |
| Naive Bayes | 42,1 % |

La régression logistique obtient la meilleure exactitude et une AUC de 0,795 sur ce jeu de test. L'exactitude de 98,7 % à l'entraînement contraste fortement avec le score de test : la généralisation reste limitée. La petite taille de l'échantillon et les classes peu représentées imposent une lecture prudente.

Il s'agit d'un exercice de classification pédagogique, et non d'un outil de décision médicale.

## Compétences mobilisées

**Orange Data Mining · NLP · Bag of Words · Clustering hiérarchique · Classification supervisée · Validation et matrices de confusion · Analyse critique des résultats**

Les workflows Orange et données d'origine ne sont pas inclus dans cette présentation publique : ils nécessitent une vérification des chemins locaux, des droits de diffusion et de la confidentialité.
