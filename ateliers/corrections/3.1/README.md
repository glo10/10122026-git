# Correction atelier 3.1 : comprendre les principes de git

## Objectifs

- [x] Cloner des projets distants
- [x] Explorer l'historique d'un projet Git

## Compétences validées

- [x] Utiliser la commande `git clone` pour cloner un projet distant depuis GitHub
- [x] Utiliser la commande `git log` pour voir l'historique des commandes


## Synthèse commandes

|                                            | Commande                                    |
| ------------------------------------------ | ------------------------------------------- |
| Cloner un dépôt distant à partir de son URL         | `git clone URL`                 |
| Lire l'historique        | `git log`                 |

## Correction

1. Q1 : clonage du dépôt distant
```bash
# R1
git clone https://github.com/vuejs/core
```

2. Q2 : explorez l'historique à l'aide des commandes suivantes :
```bash
# R2
git log --oneline
# souvent l'historique du remote est linéaire car on fait des rebase et on supprime les autres branches
git log --graph --all 
```

3. Q3 : explorez le Web et cloner un projet git de votre choix.
- R3 : vous avez l'embarras du choix depuis [GitHub](https://github.com) ou bien [https://github.com/topics/awesome](https://github.com/topics/awesome) avec tous les dépôts à la mode.