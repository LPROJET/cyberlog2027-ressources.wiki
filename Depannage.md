# Dépannage

Les erreurs les plus fréquentes, avec leur solution.

## CMake et compilation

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


Plus de détails : [[Git et GitHub|Git-et-GitHub]] et [[CMake]].
