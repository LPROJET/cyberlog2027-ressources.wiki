> Source : Utiliser Code::Blocks pour CyberLog. Version PDF et Word dans le [dépôt](https://github.com/LPROJET/cyberlog2027-ressources/blob/main/04-cours/fiche-codeblocks-cyberlog.pdf).

BTS CIEL IR · mini-projet Cyber · à la place de Visual Studio, pour ceux qui préfèrent Code::Blocks. Visual Studio 2022 reste l'outil de référence en classe.

## Avant de commencer : trois vérifications

```bash
cmake --version
g++ -v
git --version
```

-   `cmake --version` affiche une version (3.16 au minimum). Sinon, installez CMake et cochez « Add CMake to the PATH ».
-   `g++ -v` doit afficher `Thread model: posix`. Avec `win32`, `std::thread` et `std::mutex` ne compilent pas : prévenez l'enseignante.

## 1. Cloner, puis générer le projet dans `build/`

```bash
cd C:\projets
git clone https://github.com/LPROJET/cyberlog2027-g23b.git
cd cyberlog2027-g23b
cmake -S . -B build -G "CodeBlocks - MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release
```

(`g14b` pour le groupe G14B.) Selon la version de CMake, un avertissement indique que ce générateur est obsolète : il fonctionne quand même.

## 2. Ouvrir et compiler

1.  Dans Code::Blocks : *File → Open*, puis `build\CyberLog.cbp`.
2.  *Build → Build*. Le résultat attendu : la compilation se termine sans erreur.
3.  Autre possibilité, sans l'IDE : `cmake --build build`.

## 3. Lancer les tests de démonstration

```bash
build\tests_unitaires.exe Demo
```

Résultat attendu : quatre tests passent, avec la ligne finale `4 tests, 0 en echec`. Lancé sans `Demo`, le programme affiche des tests en échec : c'est le travail à faire.

## 4. Les règles à respecter

-   **Ne créez jamais le projet Code::Blocks à la racine du dépôt.** Gardez-le dans `build/` : ce dossier n'est pas envoyé sur GitHub.
-   Avant chaque commit, vérifiez avec `git status` qu'aucun fichier `.cbp`, `.layout` ou `.depend` n'apparaît.
-   Git et Doxygen se font en console, comme pour tout le monde.

## Si ça ne marche pas

  Symptôme                                                      Solution
  ------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------
  Un nouveau fichier `.cpp` n'apparaît pas dans Code::Blocks   Relancez la commande `cmake -S . -B build ...` de l'étape 1, puis rouvrez `CyberLog.cbp`.
  `cmake` n'est pas reconnu                                    CMake n'est pas dans le PATH : réinstallez-le en cochant l'option, puis ouvrez un nouveau terminal.
  Le générateur « CodeBlocks » est refusé                       Utilisez `-G "MinGW Makefiles"`, puis compilez avec `cmake --build build` en console.
  Aucun avertissement chez vous, mais la CI GitHub en signale   Normal : la CI Windows utilise un autre compilateur (MSVC). La CI fait foi pour la Definition of Done : lisez son message et corrigez.
  ThreadSanitizer (séance S3 bis)                               Il n'existe pas avec MinGW : regardez la sortie préparée par l'enseignante.
