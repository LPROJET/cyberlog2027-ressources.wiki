> Source : CMake : configurer, compiler, tester. Version PDF et Word dans le [dépôt](https://github.com/LPROJET/cyberlog2027-ressources/blob/main/04-cours/2027-10-memo-cmake-etudiant.pdf).

*Mini-projet Cyber (CyberLog 2027) · les commandes sont celles de la CI. Toutes ont été essayées sous Linux ; sous Windows, mêmes commandes dans le terminal de Visual Studio ou PowerShell.*

## 1. À quoi sert CMake

CMake **ne compile pas** : il lit `CMakeLists.txt` et prépare la compilation dans un dossier **`build/`**. Ensuite on compile, puis on lance les tests. Le dossier `build/` est **jetable** : vous pouvez le supprimer à tout moment, il se régénère. Il n'entre **jamais** dans Git.

## 2. Les trois commandes (à la racine du dépôt)

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

| Commande | Rôle |
|---|---|
| `cmake -S . -B build …` | **configurer** : lit `CMakeLists.txt`, écrit les fichiers dans `build/` |
| `cmake --build build …` | **compiler** : produit les programmes |
| `ctest --test-dir build …` | **tester** : lance `tests_unitaires` ; `--output-on-failure` affiche le détail en cas d'échec |

La configuration (`Release`) est donnée aux trois commandes : selon l'outil de compilation, elle se lit à un endroit ou à un autre. Donner les trois, c'est ce que fait la CI : ça marche partout.

## 3. Ce qu'il ne faut PAS faire

- **Ne modifiez pas `CMakeLists.txt`.** Il trouve tout seul vos fichiers : un `.cpp` dans `src/`, un `test_*.cpp` dans `tests/`, un `.cpp` dans `outils/`. Vous n'avez rien à y ajouter.
- Ne lancez pas `cmake .` à la racine : cela crée des fichiers parasites à côté de vos sources. Toujours `-S . -B build`.
- Ne commitez jamais `build/` ni `out/` (le `.gitignore` s'en occupe).

## 4. Ajouter un fichier

Créez-le au bon endroit, puis relancez **seulement** la compilation : `cmake --build build --config Release`. CMake revoit la liste des fichiers tout seul (essayé : un nouveau `tests/test_essai.cpp` est compilé sans reconfigurer).

| Votre fichier | Où | Résultat |
|---|---|---|
| code d'une story | `src/nom.cpp` et `src/nom.h` | compilé dans la bibliothèque `cyberlog_lib` |
| tests d'une story | `tests/test_nom.cpp` | ajouté à `tests_unitaires` |
| petit programme d'outil | `outils/nom.cpp` | exécutable `nom` |

## 5. Lancer un programme ou une partie des tests

```bash
build/cyberlog data/exemple.log
build/tests_unitaires
build/tests_unitaires ForceBrute
```

La dernière commande lance seulement les tests dont le nom **contient** `ForceBrute`. Sous Windows, les programmes sont dans `build/Release/` quand vous compilez en console, par exemple `build\Release\cyberlog.exe`.

**Pourquoi `ctest` annonce « 1 test » alors que le projet en a 79 ?** Pour `ctest`, le programme `tests_unitaires` est **un seul** test. Les 79 tests sont à l'intérieur : regardez la ligne `79 tests, 0 en echec` dans la sortie.

**Pourquoi je ne trouve pas `build/serveur` ou `build/demo_threads` ?** Ces programmes n'existent qu'après avoir fusionné la branche fournie de la story (`fourni/US-13-threads-mutex-semaphore`, puis `fourni/US-14-serveur-tcp`). Avant, CMake ne les crée pas : ce n'est pas une erreur.

## 6. Compiler plus vite

| Besoin | Commande |
|---|---|
| Compiler seulement les tests | `cmake --build build --target tests_unitaires` |
| Compiler en parallèle | `cmake --build build -j4` |
| Tout effacer et recommencer | supprimer le dossier `build`, puis les 3 commandes |

## 7. Visual Studio

Menu **Fichier > Ouvrir > Dossier** : Visual Studio reconnaît `CMakeLists.txt` et configure seul. La liste déroulante en haut choisit **Debug** (pour déboguer, points d'arrêt avec `F9`) ou **Release** (pour mesurer la vitesse). Si quelque chose semble figé : **Projet > Supprimer le cache et reconfigurer**. Visual Studio range ses fichiers dans `out/` et `.vs/` : ils sont ignorés par Git. (Ces menus n'ont pas pu être essayés ici : si un intitulé diffère, cherchez le mot voisin.)

## 8. Quand ça ne marche pas

| Message | Cause | Solution |
|---|---|---|
| `Could not find executable … tests_unitaires` | vous avez lancé `ctest` sans compiler | `cmake --build build --config Release` |
| `Test not available without configuration` | configuration manquante | ajouter `-C Release` |
| `does not appear to contain CMakeLists.txt` | mauvais dossier | `cd` à la racine du dépôt (là où est `CMakeLists.txt`) |
| `… is not a directory` | `build` n'existe pas encore | lancer d'abord `cmake -S . -B build …` |
| Mon nouveau fichier n'est pas compilé | mauvais nom ou mauvais dossier | `src/*.cpp`, `tests/test_*.cpp`, `outils/*.cpp` |
| `error: … does not name a type` | `#include` oublié | corriger le fichier source |
| Comportement bizarre après un changement | ancienne configuration en mémoire | supprimer `build` et recommencer |
| `CMakeCache.txt` ou `CMakeFiles/` dans `git status` | `cmake .` lancé à la racine | les supprimer (ils sont dans le `.gitignore`) |

*Pour aller plus loin : `guide-visual-studio` (déboguer) et `guide-integration-continue` (lire un journal de CI).*
