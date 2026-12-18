> Source : Mémo illustré : Git et GitHub. Version PDF et Word dans le [dépôt](https://github.com/LPROJET/cyberlog2027-ressources/blob/main/04-cours/2027-12-memo-git-illustre-etudiant.pdf).

*Mini-projet Cyber (CyberLog 2027) · BTS CIEL option IR · à lire une fois, puis à garder à côté de vous.*

> **Référence.** Ce mémo est adapté du cours « Séance 13 : Git et GitHub, versionner et travailler à plusieurs », sans les exercices, avec les exemples et les schémas de CyberLog. Le livre de référence est **Pro Git** (Scott Chacon et Ben Straub), gratuit et en français : [git-scm.com/book/fr/v2](https://git-scm.com/book/fr/v2). Ici, on comprend **pourquoi** ; les commandes à copier sont dans le mémo « Git et GitHub : les commandes à copier ».

## 1. La vie d'un logiciel

Un logiciel n'est pas terminé le jour où on le livre. Il est utilisé pendant des années, et pendant tout ce temps on le corrige et on le fait évoluer. Dans la plupart des entreprises, on passe plus de temps à **maintenir** des logiciels existants qu'à en écrire de nouveaux.

![La vie de CyberLog : développement, livraison, utilisation, puis maintenance](images/git-cycle-vie.png)

**Lire le schéma.** L'équipe développe pendant les séances S1 à S4 et livre une première version (`v0.1.0`). Des utilisateurs analysent de vrais journaux, signalent des bugs et demandent de nouvelles fonctions : l'équipe repart en développement et livre une nouvelle version. Le cycle tourne jusqu'à la fin de vie du logiciel.

| Type de maintenance | Quand ? | Exemple dans CyberLog |
|---|---|---|
| Corrective | un bug est découvert | la règle de force brute compte mal les échecs : on corrige le calcul |
| Évolutive | on demande une nouvelle fonction | ajouter une règle de détection |
| Adaptative | l'environnement change | un nouveau format de journal, un autre système d'exploitation |

**Numéroter les versions.** On utilise la forme **MAJEUR.MINEUR.CORRECTIF** :

- `v0.1.1` : une correction, rien d'autre ne change (maintenance corrective) ;
- `v0.2.0` : une nouvelle fonction, compatible avec l'existant (évolution) ;
- `v1.0.0` : la version considérée comme stable ; un changement incompatible avec l'ancienne version fait passer au `v2.0.0`.

Un numéro devant 1 (`v0.x.y`) dit : « le logiciel n'est pas encore stable ». C'est le cas de CyberLog à la fin du projet.

Avec Git, on marque le commit livré par une **étiquette** (*tag*). À la fin du projet : `git tag -a v0.1.0 -m "Première version"` puis `git push origin v0.1.0`. Le workflow `release.yml` fabrique alors la *Release* sur GitHub. On saura toujours retrouver le code exact de chaque version livrée.

*Pro Git : chapitre 2, section « Étiquetage ».*

## 2. Pourquoi versionner ?

Dans le dossier partagé d'une équipe, on trouve : `forcebrute.cpp`, `forcebrute_v2.cpp`, `forcebrute_final.cpp`, `forcebrute_final_VRAI.cpp`. Personne ne sait quelle version est la bonne, qui a modifié quoi, ni comment revenir à celle d'hier. Quand deux personnes modifient le même fichier en même temps, l'une écrase le travail de l'autre.

Un **gestionnaire de versions** enregistre l'historique de tous les fichiers d'un projet. Chaque version enregistrée, un **commit**, garde la date, l'auteur, un message et l'état exact des fichiers. On peut comparer deux versions, revenir en arrière et travailler à plusieurs sans s'écraser. Concrètement, cela permet de :

- **retrouver le code exact** d'une version livrée, pour reproduire et corriger un bug ;
- **corriger la version livrée** (`v0.1.1`) pendant que la suivante est en cours de développement, grâce aux branches ;
- **savoir qui a modifié quoi, quand et pourquoi**, grâce aux messages de commit ;
- **revenir en arrière** quand une modification casse tout ;
- **trouver le commit** qui a fait apparaître un bug ;
- **travailler à plusieurs** sans écraser le travail des autres ;
- **sauvegarder** le projet sur un serveur distant : un ordinateur en panne ne fait pas perdre le code.

![Gestion de versions locale, puis distribuée avec Git et GitHub](images/git-local-distribue.png)

**Lire le schéma.** À gauche, toutes les versions sont rangées sur un seul disque : s'il tombe en panne, tout est perdu, et on ne peut pas travailler à plusieurs. À droite, avec Git, **chaque binôme possède une copie complète de l'historique**, et GitHub (`cyberlog2027-g23b` ou `-g14b`) sert de point de rendez-vous : si un poste casse, l'historique existe encore ailleurs.

*Pro Git : chapitre 1, section « À propos de la gestion de version ».*

## 3. Git et GitHub : deux choses différentes

| | Git | GitHub |
|---|---|---|
| C'est | un logiciel installé sur votre ordinateur | un site web qui héberge des dépôts Git |
| Il sert à | enregistrer l'historique, créer des branches, fusionner | partager le dépôt, relire le code (pull requests), suivre les tâches (issues, Kanban) |
| Sans Internet ? | il fonctionne | il ne fonctionne pas |

Git fonctionne sans GitHub ; GitHub ne fonctionne pas sans Git. Il existe d'autres hébergeurs (GitLab, Bitbucket). Dans le projet, tout est dans l'organisation GitHub **LPROJET**.

## 4. Les 4 zones et les 4 états

![Les 4 zones de Git : répertoire de travail, index, dépôt local, GitHub](images/git-4-zones-cyberlog.png)

**Lire le schéma.** Un fichier modifié reste dans le **répertoire de travail** (1). `git add` le place dans l'**index** (2) : vous choisissez ce qui entrera dans la prochaine version. `git commit` enregistre une version dans le **dépôt local** (3), sur votre ordinateur. `git push` envoie vos commits sur **GitHub** (4) ; `git pull` récupère ceux des autres. **Un commit non poussé n'existe que chez vous.**

![Les 4 états d'un fichier vus par git status](images/git-etats-fichier.png)

**Lire le schéma.** `git status` classe chaque fichier : *non suivi* (Git ne le connaît pas encore), *inchangé* (identique au dernier commit), *modifié* (changé mais pas encore indexé) ou *indexé* (prêt pour le commit). Après `git commit`, le fichier redevient *inchangé*. Dès que vous hésitez : `git status`.

*Pro Git : chapitre 1, section « Rudiments de Git » (les trois états) et chapitre 2, section « Enregistrer des modifications dans le dépôt ».*

## 5. Les commandes de base

| Commande | Rôle | Exemple dans CyberLog |
|---|---|---|
| `git config --global user.name "Nom"` | se présenter une fois pour toutes (avec `user.email`) | votre vrai nom, votre e-mail GitHub |
| `git clone URL` | copier le dépôt de votre groupe, la première fois | `git clone https://github.com/LPROJET/cyberlog2027-g23b.git` |
| `git status` | voir l'état des fichiers | avant chaque `add` et chaque `commit` |
| `git add fichier` | mettre un fichier dans l'index | `git add src/forcebrute.cpp` |
| `git commit -m "message"` | enregistrer une version | `git commit -m "feat: détecte la force brute (US-03)"` |
| `git log --oneline` | afficher l'historique, un commit par ligne | pour retrouver un commit |
| `git diff` | voir les lignes modifiées depuis le dernier commit | avant d'indexer |
| `git push` | envoyer ses commits sur GitHub | en fin de séance au moins |
| `git pull` | récupérer les commits des autres | au début de la séance |

**Un bon message de commit** dit ce que fait la version, en une ligne, avec la forme du projet : `type: phrase courte (US-xx)`. Les types : `feat` (nouvelle fonction), `fix` (correction), `test`, `docs`, `refactor`, `chore` (le reste). À éviter : `modif`, `ok`, `fini`, `aaa`. Règle : **un commit = une modification qui a un sens, et le code compile.**

## 6. Les branches

Une **branche** est une ligne de travail séparée. La branche principale s'appelle `main` : elle contient toujours une version qui fonctionne. Pour chaque user story, on crée une branche, on y fait ses commits sans gêner les autres, puis on la **fusionne** dans `main` quand elle est terminée.

![Une branche par story, fusionnée dans main par Squash and merge](images/git-branche-squash.png)

**Lire le schéma.** Le temps va de gauche à droite et les flèches pointent vers le commit **parent**, c'est-à-dire vers le passé. Après `C2`, on crée la branche `feature/us-05-heures-ouvrables` ; `C3` et `C4` sont faits sur cette branche, `main` ne les voit pas. Dans CyberLog, la fusion se fait par **Squash and merge** sur GitHub : `C3` et `C4` sont regroupés en **un seul** commit `C5` sur `main`, et la branche est supprimée. (Le livre Pro Git montre aussi la fusion classique, qui crée un commit à deux parents : le résultat dans `main` est le même, l'historique est seulement plus détaillé.)

| Commande | Rôle |
|---|---|
| `git branch` | lister les branches (la branche courante est marquée `*`) |
| `git switch -c feature/us-05-heures-ouvrables` | créer une branche et se placer dessus |
| `git switch nom` | changer de branche |
| `git merge origin/main` | faire entrer `main` dans votre branche, pour la mettre à jour |

Le nom d'une branche suit la forme **`feature/us-NN-sujet`**, avec le numéro de la story.

*Pro Git : chapitre 3, « Les branches en bref » et « Travailler avec les branches » (les branches thématiques).*

## 7. Travailler à plusieurs avec GitHub

![Le parcours d'une user story, de l'issue à main](images/git-parcours-story.png)

**Lire le schéma.** Chaque story suit le même chemin : on prend l'issue, on crée sa branche, on fait de petits commits, on pousse, on ouvre une **pull request** (une demande de fusion de votre branche dans `main`), on attend la CI verte et la relecture, puis *Squash and merge*. La phrase `Closes #N` dans la description ferme l'issue toute seule à la fusion. Si la CI est rouge ou si le relecteur demande une correction, on **commite sur la même branche** et on pousse : la pull request se met à jour.

![Qui relit la pull request de qui : un anneau par groupe](images/git-anneau-relecture.png)

**Lire le schéma.** Chaque pull request est relue par **le binôme suivant** : B1 est relu par B2, B2 par B3, et ainsi de suite jusqu'au dernier, relu par B1. La relecture fait partie de la *Definition of Done*.

**Le conflit.** Quand vous mettez votre branche à jour avec `git fetch origin` puis `git merge origin/main`, il arrive que deux binômes aient modifié les **mêmes lignes** d'un fichier. Git ne peut pas choisir : il signale un conflit et marque la zone dans le fichier. Exemple (inventé pour l'illustration) dans `src/detection.h` :

```
<<<<<<< HEAD
                          int seuil = 5, int fenetre = 60);
=======
                          int seuil = 5, int fenetre = 120);
>>>>>>> origin/main
```

Entre `<<<<<<<` et `=======` : **votre** version. Entre `=======` et `>>>>>>>` : celle de `main`. Pour résoudre :

1. parlez-en avec le binôme concerné : laquelle garder ?
2. gardez la bonne ligne et **supprimez les trois lignes de marqueurs** ;
3. relisez le fichier et compilez : un marqueur oublié empêche de compiler ;
4. `git add` du fichier, puis `git commit`.

**Le fichier `.gitignore`** liste ce que Git ne doit pas suivre : dossiers de génération (`build/`, `out/`), fichiers de Visual Studio (`.vs/`, `*.sln`, `*.vcxproj`) et binaires (`*.exe`, `*.o`, `*.dll`). Le dépôt du projet contient déjà ces règles. On ne pousse **jamais** un fichier compilé ni un secret (mot de passe, clé).

*Pro Git : chapitre 2, section « Travailler avec des dépôts distants » ; chapitre 6, « GitHub ».*

## 8. Git et GitHub dans un projet Scrum

Dans un projet Scrum, le produit avance par **incréments** : à la fin de chaque sprint, l'équipe a une version qui fonctionne. Git garde la trace de chaque incrément, et GitHub sert d'outil de suivi à toute l'équipe.

| Dans Scrum | Dans CyberLog, avec Git et GitHub |
|---|---|
| Backlog produit (user stories) | les **issues** GitHub, une par story (`US-xx`) ; l'enseignante joue le *Product Owner* |
| Sprint backlog et Kanban | le **tableau Kanban** : *Backlog*, *Sprint*, *En cours*, *En revue*, *Terminé* |
| Une story en cours | une **branche** `feature/us-NN-sujet` |
| Point de séance (10 minutes) | le Scrum Master du binôme du jour demande à chacun sur quelle branche il avance et quelles pull requests attendent une relecture |
| Definition of Done | projet compilé sans avertissement, tests verts en local et dans la CI (aucun test de la story « en attente »), code commenté, pull request relue par le binôme suivant |
| Incrément | l'état de `main` à la fin du sprint (fin du sprint 1 : séance S2 ; fin du sprint 2 : séance S4) |
| Revue de sprint | démonstration à partir de `main`, **jamais** depuis une branche en cours (revues R1 et R2) |
| Rétrospective | l'historique (commits, pull requests restées longtemps ouvertes) montre ce qui a bloqué |

Une story qui n'est pas terminée à la fin du sprint reste sur sa branche : elle n'entre pas dans l'incrément, et `main` reste une version qui fonctionne.

## À retenir

**add → commit → push** : on prépare, on enregistre, on partage. Une branche par story, une pull request relue pour fusionner dans `main`, et `git status` dès qu'on doute.

## Pour aller plus loin

- **Pro Git**, le livre de référence sur Git, gratuit et en français : [git-scm.com/book/fr/v2](https://git-scm.com/book/fr/v2). Chapitres conseillés : 1 (Démarrage rapide), 2 (Les bases de Git), 3 (Les branches avec Git). Sections citées dans ce mémo : [À propos de la gestion de version](https://git-scm.com/book/fr/v2/D%C3%A9marrage-rapide-%C3%80-propos-de-la-gestion-de-version), [Rudiments de Git](https://git-scm.com/book/fr/v2/D%C3%A9marrage-rapide-Rudiments-de-Git), [Travailler avec des dépôts distants](https://git-scm.com/book/fr/v2/Les-bases-de-Git-Travailler-avec-des-d%C3%A9p%C3%B4ts-distants), [Les branches en bref](https://git-scm.com/book/fr/v2/Les-branches-avec-Git-Les-branches-en-bref), [Travailler avec les branches](https://git-scm.com/book/fr/v2/Les-branches-avec-Git-Travailler-avec-les-branches).
- **GitHub**, pour créer son compte et ses dépôts : [github.com](https://github.com)
- **Documentation GitHub en français** (dépôts, pull requests, issues, Projects) : [docs.github.com/fr](https://docs.github.com/fr)
- **GitHub Skills**, des exercices guidés directement sur GitHub : [skills.github.com](https://skills.github.com)
- Dans le projet : le *guide de référence Git et GitHub* (annuler, conflits, dépannage) et le *mémo des commandes à copier*.

*Les schémas de ce mémo ont été dessinés pour le projet CyberLog. Les illustrations du livre Pro Git (Scott Chacon et Ben Straub, licence Creative Commons BY-NC-SA 3.0) sont à voir dans le livre en ligne.*
