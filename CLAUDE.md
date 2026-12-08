# Carré pointu

- Toute l'appli est dans `index.html` (sans build ni dépendance). Les règles du jeu sont décrites dans `README.md` : les garder à jour si une règle change.
- À chaque modification de `index.html`, augmenter `const VERSION='…'` de 1. L'appli compare ce numéro avec le fichier en ligne et propose « Mettre à jour » aux joueurs.
- Le site est servi par GitHub Pages depuis `main` : le propriétaire veut que chaque modification soit commitée et poussée directement sur `main`.
- Les parties sont dans le localStorage (clé `yams-classic-v1`) : ne pas changer la clé, et convertir les anciennes données si le format des scores change.
