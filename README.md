# Sévérité des allergies – base ACC

Défi data.gouv : identifier et prévoir les facteurs de sévérité des allergies
à partir de la base Allergen Chip Challenge (4 271 patients, 241 IgE).

## Installation
Prérequis : uv (https://docs.astral.sh/uv/)

    uv sync

Puis ouvrir les notebooks dans VS Code avec le noyau `.venv`,
ou lancer JupyterLab :

    uv run jupyter lab

## Données
- La base est à télécharger sur https://www.data.gouv.fr/datasets/allergen-chip-challenge
  et à placer dans data/raw/acc_data.csv (non versionnée).
- Les dictionnaires des variables sont dans docs/ :
  - dictionnaire-acc-english.pdf : description des variables
  - acc-dictionnaire-final.xls : codage des catégories

## Structure
- docs/ : dictionnaires des variables
- data/raw/ : données brutes
- data/processed/ : données nettoyées
- notebooks/01_exploration : découverte des données
- notebooks/02_nettoyage : codes 9 → NaN, puces, transformation log
- reports/figures/ : graphiques exportés
