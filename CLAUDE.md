# Carré pointu

- Toute l'appli est dans `index.html` (sans build ni dépendance). Les règles du jeu sont décrites dans `README.md` : les garder à jour si une règle change.
- À chaque modification de `index.html`, augmenter `const VERSION='0.N'` en `0.N+1` (versions en 0.x tant que le propriétaire ne dit pas autre chose). L'appli compare ce numéro avec le fichier en ligne et propose « Mettre à jour » aux joueurs.
- Le site est servi par GitHub Pages depuis `main`. Le propriétaire ne veut pousser sur GitHub que quand il le demande : entre-temps, montrer chaque modification en republiant l'artifact claude.ai « Carré pointu » (https://claude.ai/artifact/UVK5AxgUte72349yv9hLpN), et commiter en local seulement.
- Les parties sont dans le localStorage (clé `yams-classic-v1`) : ne pas changer la clé, et convertir les anciennes données si le format des scores change.
