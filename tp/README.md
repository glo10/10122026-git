# TP validation des acquis : Ligue des champions 2026-2027

## Prérequis et recommandations

- Lisez dans son intégralité le sujet avant de commencer
- Respectez la convention de nommage [Angular](https://www.conventionalcommits.org/en/v1.0.0/)
- Commit et branches idéalement en **Anglais**
- Ne travaillez pas directement sur la branche *main*
- Attention à la casse (majuscules et minuscules) dans le nom de vos dossiers et fichiers
    - pour Git le dossier *pronostics/* est différent du dossier *Pronostics/*
    - Si vous ne respectez pas la casse, il y a des grandes chances de ne pas avoir des conflits à résoudre dans le cadre de ce TP.

---

## Objectifs 

- [x] Le travail collaboratif en binôme ou trinôme avec Git & GitHub
- [x] Commandes de base de Git
- [x] Gestion des conflits
- [x] La manipulation des branches locales & distantes
- [x] Les tags
- [x] L'application de patchs avec cherry-pick

---

## Contexte

Vous travaillez en binôme ou trinôme pour créer un dépôt Git contenant les fichiers Markdown décrivant la compétition de la **Ligue des champions 2026-2027** :

Vous pouvez utiliser les données [d'EuroSport](https://www.eurosport.fr/football/ligue-des-champions/calendrier-resultats.shtml) pour obtenir les informations (équipes, calendrier, etc.).
Votre aborescence des dossiers se composent des dossiers suivants : 

- `calendrier/` : dossiers contenant chaque journée nommée par la date du match au format ***jjmmaaaa*** par exemple *19012027.md* et dont le contenu est le calendrier des matchs du jour concerné.
- `pronostics/` : dossiers contenant vos pronostics de chaque journée nommée par la date du match en respectant le format ***jjmmaaaa*** par exemple *19012027.md* et dont le contenu est votre pronostic sur les matchs du jour concerné.
- `equipes/` : un fichier par équipe et nommé par le nom de l'équipe par exemple *psg.md*, *arsenal.md*, etc.

### Illustration de l'arborescence de vos fichiers et dossiers

```
calendrier/
    19012027.md
    20012027.md
equipes/
    psg.md
    arsenal.md
    barcelone.md
    realmadrid.md
    lens.md
pronostics/
    19012027.md
```

---

## Travail à réaliser

### Partie I : création du dépôt par une seule personne du binôme ou trinôme

1. Créez un dépôt GitHub **en cochant la case add README.md**. Cela permet d'avoir directement le premier commit et permettre aux autres de pouvoir effectuer immédiatement un clone.

![check](./img/check.png)

2. Protégez la branche *main* depuis GitHub ***Settings > branches > add classic branch protection rule*** en cochant les règles suivantes
- [x] *Require a pull request before merging*
- [x] *Require approvals*
- [x] *Lock branch*

![branch](./img/branch_rule_1.png)
![rules](./img/rules.png)

3. Depuis ***Settings > Access > Collaborators > add people***, ajoutez les autres membres en tant que collaborateur à partir de leur pseudo sur GitHub et ajoutez le formateur dont le pseudo est *glo10*.

![add_people](./img/access.jpg)

4. le(s) collaborateur(s), veuillez accepter l'invitation reçu dans votre boite email associé à votre compte GitHub.

5. En local, **tout le monde clone le dépôt**.

---

# Partie II : création des fichiers en simultanée

6. Répartissez-vous les tâches
- 1 collaborateur crée une nouvelle branche *feature/teams* pour ajouter les équipes dans le dossier *equipes/*
- 1 autre collaborateur crée une nouvelle branche *feature/calendar* pour ajouter les jours de match dans le dossier *calendrier/*
- **Tous les collaborateurs** font leurs pronostics dans une branche dédiée associée à leur prénom *feature/predications/votre-prenom* sans se concerter sur les scores.

7. Chaque collaborateur envoie ses modifications en ligne et demande à intégrer ces modifications dans la branche principale un(e) *pull request* en l'assignant à un autre collaborateur.

8. Chaque collaborateur récupère au fur à mesure les mises à jour effectuées depuis le dépôt distant.

---

## Partie III : résolution des conflits

9. Une fois que tout le monde a effectué ses pronostics, en local depuis un seul poste (un seul collaborateur fait la manipulation et les autres l'assistent), vous devez fusionner toutes les branches *feature/predications/\** dans *main* et résoudre les conflits ensemble.

10. Toujours en local et toujours avec un seul collaborateur qui effectue les manipulations, ajoutez un nouveau tag à votre projet avec la version *v1.0.0*.

11. Envoyez ce tag sur GitHub.

---

## Partie IV : application des patchs avec cherry-pick

12. Chaque collaborateur crée une nouvelle branche nommée *feature/the-winner/votre-prenom*

13. Dans cette branche, chaque collaborateur crée un dossier ***winners/***

14. A l'intérieur de ce dossier, chaque collaborateur crée un fichier *[votre-prenom].md* contenant son pronostic de l'équipe gagnante et effectue un commit.

15. Chaque collaborateur applique cette modification dans *main* par l'utilisation de la commande `git cherry-pick`

16. Ajoutez un nouveau tag à votre projet.

---

## Partie V : nettoyage

17. Si ce n'est pas déjà fait, effectuez tous les merges des autres branches dans *main* en local

18. Sur GitHub, supprimez toutes autres branches et gardez uniquement la branche *main*

19. Supprimez également les autres branches que *main* en local dans chaque dépôt git local

---
<!-- 
## Partie VI : introduction d'un bug dans le calendrier

20. Le collaborateur *glo10* a introduit un bug dans l'un des fichiers de votre projet (il vous communiquera précisément le nom du fichier) depuis la branche *feature/calendar/bug*.

21. Récupérez en local cette branche et recherchez quand est-ce qu'à été introduit le mot ***bug*** dans le fichier. -->

