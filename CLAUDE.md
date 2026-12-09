# Carré pointu

- Toute l'appli est dans `index.html` (sans build ni dépendance). Les règles du jeu sont dans le tableau `CATS` de `index.html` (points, textes d'aide), plus `PAIR` (cases liées) et `BONUS_AT`/`BONUS`. Le propriétaire ne veut pas de README : ne pas en recréer.
- Précision de règle : un Yams de 1 peut aussi compter comme Carré pointu ou Double paire pointue.
- À chaque modification de `index.html`, augmenter `const VERSION='0.N'` en `0.N+1` (versions en 0.x tant que le propriétaire ne dit pas autre chose). L'appli compare ce numéro avec le fichier en ligne et propose « Mettre à jour » aux joueurs.
- Le site est servi par GitHub Pages depuis `main`. À chaque modification : commiter et pousser sur `main`, et republier aussi l'artifact claude.ai « Carré pointu » (https://claude.ai/artifact/UVK5AxgUte72349yv9hLpN) pour montrer le résultat. Le propriétaire précisera quand il ne faut pas pousser.
- Les parties sont dans le localStorage (clé `yams-classic-v1`) : ne pas changer la clé, et convertir les anciennes données si le format des scores change.
