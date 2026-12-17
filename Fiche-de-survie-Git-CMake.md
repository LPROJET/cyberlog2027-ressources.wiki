> Source : Fiche de survie Git et CMake. Version PDF et Word dans le [dépôt](https://github.com/LPROJET/cyberlog2027-ressources/blob/main/04-cours/fiche-survie-git-cmake.pdf).

**Chaque séance, dans l'ordre**

| # | Je veux | Commande |
|---|---|---|
| 1 | Voir où j'en suis (toujours) | `git status` |
| 2 | Repartir de `main` à jour | `git switch main` puis `git pull` |
| 3 | Créer ma branche de story | `git switch -c feature/us-NN-sujet` |
| 4 | Compiler et tester | `cmake -S . -B build -DCMAKE_BUILD_TYPE=Release` · `cmake --build build --config Release` · `ctest --test-dir build -C Release --output-on-failure` |
| 5 | Choisir les fichiers du commit | `git add <fichier>` (jamais `git add .` sans `git status`) |
| 6 | Commiter | `git commit -m "feat: ce que ça fait (US-NN)"` |
| 7 | Envoyer ma branche | `git push -u origin feature/us-NN-sujet` (ensuite `git push`) |
| 8 | Proposer | GitHub : *Compare & pull request*, `Closes #N`, relue par le binôme suivant |
| 9 | Fusionner | CI verte + approbation → *Squash and merge* → *Delete branch* |
| 10 | Nettoyer | `git switch main` · `git pull` · `git branch -d feature/us-NN-sujet` |

**Les quatre interdits** : pas de commit sur `main` · pas de mot de passe ni de clé dans Git · pas de `git add .` sans lire `git status` · pas de fusion avec la CI rouge.

**Je suis perdu(e)**

| Message ou situation | Réflexe |
|---|---|
| `failed to push some refs` | `git pull --rebase` puis `git push` |
| `CONFLICT (content)` | ouvrir le fichier, garder ce qui est utile, supprimer `<<<<<<<` `=======` `>>>>>>>`, `git add`, `git commit` |
| J'ai commité sur `main` (pas encore poussé) | `git branch feature/us-NN-sujet` · `git reset --hard origin/main` · `git switch feature/us-NN-sujet` |
| Je veux annuler mes modifications d'un fichier | `git restore <fichier>` |
| Git refuse de changer de branche | commiter, ou `git stash` puis `git stash pop` |
| `Test not available without configuration` | ajouter `-C Release` à `ctest` |
| CI rouge | onglet *Actions* → étape en rouge → première ligne `ECHEC` ou `error:` |

**CMake en trois lignes** : `cmake -S . -B build` prépare · `cmake --build build --config Release` compile · `ctest --test-dir build -C Release --output-on-failure` teste. Un nouveau fichier `tests/test_*.cpp` ou `outils/*.cpp` est trouvé **automatiquement** : relancez simplement la première commande.

**Visual Studio** : `F5` lancer avec débogueur · `Ctrl+F5` sans · `F9` point d'arrêt · `F10` ligne suivante · `F11` entrer dans la fonction.
