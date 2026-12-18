> Source : Git et GitHub : commandes à copier. Version PDF et Word dans le [dépôt](https://github.com/LPROJET/cyberlog2027-ressources/blob/main/04-cours/2027-07-memo-github-commandes-etudiant.pdf).

*Mini-projet Cyber (CyberLog 2027) · remplace `g23b` par `g14b` si vous êtes dans le groupe G14B, `us-NN-sujet` par le nom de votre story (par exemple `us-03-force-brute`), `NN` par son numéro. Tout Git se fait **en console** ; Visual Studio sert à compiler et déboguer.*

## 1. Première fois : le poste et le dépôt

```bash
git --version
cmake --version
git config --global user.name "Prénom Nom"
git config --global user.email "prenom.nom@exemple.fr"
git config --global core.autocrlf true
```

Le dépôt de votre groupe (`cyberlog2027-g23b` ou `cyberlog2027-g14b`) est **créé par l'enseignante** avant le 5/01, avec toutes les branches (`fourni/`, `bonus/`, `depart-seance-…`). Vous recevez une **invitation GitHub par e-mail** : acceptez-la, puis clonez le dépôt. Personne ne recrée le dépôt.

**Chacun** clone (une seule fois) :

```bash
git clone https://github.com/LPROJET/cyberlog2027-g23b.git
cd cyberlog2027-g23b
git status
git branch -r
```

`git status` doit afficher `nothing to commit, working tree clean`. `git branch -r` doit montrer des branches `origin/fourni/…`, `origin/bonus/…` et `origin/depart-seance-…` : sinon, prévenez l'enseignante.

Premier essai de compilation :

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

## 2. Début de séance : partir d'un `main` à jour

```bash
git status
git switch main
git pull
git switch -c feature/us-NN-sujet
```

## 3. Pendant la séance : de petits commits

```bash
git status
git diff
git add src/fichier.cpp tests/test_fichier.cpp
git commit -m "feat: ce que ça fait (US-NN)"
```

Types de message : `feat` (nouvelle fonction), `fix` (correction), `test`, `docs`, `refactor`, `chore`. **Jamais** `git add .` sans avoir lu `git status`.

Sauvegarder sur GitHub (au moins en fin de séance) :

```bash
git push -u origin feature/us-NN-sujet
git push
```

La première fois, `-u` ; ensuite `git push` suffit.

## 4. Avant de proposer : la routine de 4 commandes

```bash
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
git status
git diff --staged
```

Puis mettre sa branche à jour avec `main` :

```bash
git fetch origin
git merge origin/main
git push
```

## 5. La pull request

1. Sur GitHub : bandeau *Compare & pull request*.
2. Remplir le modèle : `Closes #N`, ce que j'ai fait, comment le vérifier, la Definition of Done.
3. Attendre les **deux coches vertes** de la CI (Ubuntu et Windows).
4. La PR est relue par **le binôme suivant** ; vous relisez celle du binôme précédent.
5. Pour corriger après relecture : commiter sur la **même** branche puis `git push`.
6. Relue + CI verte : **Squash and merge**, puis **Delete branch**.

Nettoyer ensuite :

```bash
git switch main
git pull
git branch -d feature/us-NN-sujet
```

## 6. Un conflit

```bash
git fetch origin
git merge origin/main
git diff --name-only --diff-filter=U
```

Ouvrez chaque fichier listé : gardez ce qui est utile, supprimez les trois lignes de marques (`<<<<<<<`, `=======`, `>>>>>>>`), puis :

```bash
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
git add src/fichier.cpp
git commit -m "merge: intègre main dans feature/us-NN-sujet"
git push
```

Perdu(e) ? `git merge --abort` ramène à l'état d'avant.

## 7. Point de reprise (`depart-seance-3`, `3bis`, `4`, `5`)

À utiliser **après l'avoir dit au point de séance** : une story comprise vaut mieux qu'une story recopiée.

```bash
git fetch origin
git branch -r
```

**A. Il manque un seul fichier :**

```bash
git restore --source origin/depart-seance-3bis -- src/regles.cpp
git add src/regles.cpp
git commit -m "feat: reprise de regles.cpp du point de reprise (US-05)"
git push
```

**B. Repartir d'une nouvelle branche :**

```bash
git switch -c reprise/seance-3bis origin/depart-seance-3bis
git push -u origin reprise/seance-3bis
```

Puis une pull request vers `main`, relue comme les autres.

**C. Garder son travail et y ajouter le point de reprise :**

```bash
git switch feature/us-NN-sujet
git merge origin/depart-seance-3bis
```

En cas de conflit sur un fichier, pour prendre la version du point de reprise : `git checkout --theirs src/regles.cpp`, puis `git add` et `git commit`. Pour garder la vôtre : `git checkout --ours src/regles.cpp`. (Pendant un `merge`, *theirs* est la branche fusionnée, ici le point de reprise.)

## 8. J'ai un problème

| Situation | Solution |
|---|---|
| `failed to push some refs` | `git pull --rebase` puis `git push` |
| Git refuse de changer de branche | `git stash`, changer de branche, puis `git stash pop` |
| J'ai modifié un fichier par erreur | `git restore src/fichier.cpp` |
| J'ai commité sur `main` (pas encore poussé) | `git branch feature/us-NN-sujet`, puis `git reset --hard origin/main`, puis `git switch feature/us-NN-sujet` |
| J'ai ajouté un fichier par erreur (avant commit) | `git restore --staged fichier` |
| Mon commit a disparu | `git reflog`, puis `git switch -c sauvetage <numéro du commit>` |
| `Test not available without configuration` | ajouter `-C Release` à `ctest` |
| `git status` liste des centaines de fichiers `build/…` | `git rm -r --cached build` (le `.gitignore` du modèle l'ignore normalement) |
| J'ai poussé un mot de passe ou une clé | **le dire tout de suite** à l'enseignante et révoquer le secret ; supprimer le fichier ne suffit pas |
| CI rouge | GitHub → onglet *Actions* → étape en rouge → première ligne `ECHEC` ou `error:` |

Pour demander de l'aide, notez : le résultat de `git status`, la commande exacte tapée, le message d'erreur copié en entier, ce que vous avez déjà essayé.

## 9. Les règles

1. `main` compile toujours et passe `ctest`.
2. **Aucun commit direct sur `main`** : une branche par story.
3. Message : `type: ce que ça fait (US-NN)`.
4. Une pull request par story, relue par le binôme suivant.
5. **Aucune fusion avec une CI rouge.**
6. Compiler et tester **avant** de pousser.
7. **Aucun secret** dans le dépôt (mot de passe, jeton, `.key`, `.env`).
8. Pas de `git add .` sans avoir lu `git status`.
9. Pas de `git push --force`.

## 10. Voir la branche d'évolution POO (séance bonus du 2 février)

Pour la séance bonus (facultative, non notée), l'enseignante publie la branche `evolution/poo-regles` dans le dépôt de votre groupe, **après les soutenances**. Elle montre le projet réécrit avec des classes. Vous la **lisez** ; vous ne la fusionnez pas.

```bash
git status
git stash
git fetch origin
git switch evolution/poo-regles
git log --oneline -3
git show --stat HEAD
```

`git stash` n'est utile que si `git status` montre des modifications non commitées : il les met de côté. Le dernier `git show --stat` affiche les **5 fichiers** ajoutés par la branche (`src/regles_poo.h`, `src/regles_poo.cpp`, `tests/test_regles_poo.cpp`, `outils/demo_regles.cpp`, `docs/evolution-poo-regles.md`).

Compiler et lancer la démonstration :

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
build/demo_regles data/exemple.log
```

Résultat attendu : `83 tests, 0 en echec`, puis la liste des alertes. Sous Windows, l'exécutable est dans `build/Release/demo_regles.exe`.

Lire un fichier **sans changer de branche** :

```bash
git show origin/evolution/poo-regles:src/regles_poo.h
```

**Revenir à votre travail** :

```bash
git switch feature/us-NN-sujet
git stash pop
git status
```

(`git stash pop` seulement si vous aviez utilisé `git stash`.)

Deux précautions :
- **Ne faites pas `git merge` de cette branche** dans la vôtre : son historique est différent du vôtre et la fusion mélangerait tout. Pour un fichier précis, on le lit avec `git show`.
- Ne commitez rien sur `evolution/poo-regles`. Après la séance, `git switch main` suffit pour revenir à votre projet.

*Pour comprendre en détail : `guide-git-reference` (annuler, conflits, dépannage) et `guide-git-github` (le cycle d'une story). Les commandes locales de ce mémo ont été essayées dans un dépôt de test ; les écrans de GitHub peuvent avoir un intitulé légèrement différent.*
