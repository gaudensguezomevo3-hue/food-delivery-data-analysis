# Food Delivery Data Analysis

## Objectif

Analyser les opérations de livraison de repas : comprendre, contrôler et nettoyer le dataset Food Delivery.

## Source des données

Dataset fourni dans le cadre du projet Kagnus. Les informations sur la source précise, la licence et les modalités de redistribution doivent être complétées après vérification du fichier officiel.

## Outils

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter/Colab

## Structure du dépôt

- `data/raw/README.md` : documentation des données brutes
- `data/processed/` : jeux de données nettoyés
- `notebooks/` : notebooks d'analyse
- `docs/` : journal et documentation du nettoyage
- `requirements.txt` : dépendances Python

## Livrables Semaine 1

- Chargement et compréhension du dataset
- Contrôle des valeurs manquantes, doublons, libellés, valeurs numériques et dates
- Copie nettoyée des données
- Journal détaillé des décisions de nettoyage

## Limites

Les valeurs aberrantes identifiées par la méthode IQR doivent être conservées et examinées avec le contexte métier tant qu'elles ne sont pas démontrées erronées. Les valeurs manquantes ne sont pas imputées automatiquement dans le guide afin d'éviter d'inventer des données.
