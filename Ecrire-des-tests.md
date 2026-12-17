> Source : Écrire des tests et réutiliser la méthode. Version PDF et Word dans le [dépôt](https://github.com/LPROJET/cyberlog2027-ressources/blob/main/guides/guide-ecrire-des-tests.pdf).

> Ce guide est **commun à toutes les stories**. Les guides « si bloqué » de chaque story y renvoient.

## 1. Pourquoi tester ?

Un test est un petit programme qui **vérifie** qu'une fonction fait ce qu'on attend. Il se relance en une seconde, à chaque modification. Sans test, on découvre les erreurs trop tard (à la soutenance !) ; avec des tests, on peut modifier le code sans crainte, et la CI vérifie à notre place.

## 2. Anatomie d'un test

Trois temps : **préparer**, **agir**, **vérifier** (« arrange, act, assert »).

```cpp
TEST(Compromission, SuccesDUneAutreIpNeComptePas) {
    std::vector<LogEntry> v = cinqEchecs();
    v.push_back(creer(45, "10.0.0.2", "alice", "LOGIN", "SUCCESS"));
    EXPECT_EQ(0, nb(detecterSuccesApresEchecs(v)));
}
```

| Ligne | Ce qu'elle fait, et pourquoi |
|---|---|
| `TEST(Compromission, SuccesDUneAutreIpNeComptePas) {` | Un test a un **groupe** (`Compromission`, la fonctionnalité) et un **nom** qui dit ce qu'on vérifie : on doit comprendre ce qui est cassé en lisant seulement le nom du test rouge. |
| `std::vector<LogEntry> v = cinqEchecs();` | **Préparer** : les données d'entrée. |
| `v.push_back(creer(45, "10.0.0.2", "alice", "LOGIN", "SUCCESS"));` | Un cas précis : le succès vient d'une **autre** IP. |
| `EXPECT_EQ(0, nb(detecterSuccesApresEchecs(v)));` | **Agir** et **vérifier** : on appelle la fonction et on compare avec la valeur attendue (le premier argument est **l'attendu**, le second l'obtenu). |

Un bon test : **un seul sujet**, un nom clair, des données minuscules et lisibles, indépendant des autres tests, et reproductible (pas d'aléatoire, pas d'heure du jour).

## 3. Que tester ? La méthode des cas

Pour chaque fonction, écrivez au moins : le cas **normal**, un cas **limite** (juste avant / juste après le seuil), un cas **vide**, un cas **invalide**. Exemples dans le projet : une ligne valide, une ligne vide, une ligne avec un champ de trop, 59 s contre 60 s pour la fenêtre de la force brute.

## 4. Les macros de `mini_test.h`

| Macro | Rôle |
|---|---|
| `TEST(groupe, nom) { … }` | Déclare un test. Il s'enregistre tout seul : pas de liste à tenir. |
| `EXPECT_EQ(attendu, obtenu)` | Vérifie l'égalité. Si c'est faux : le test est **ECHEC**, mais il **continue** (on voit tous les problèmes). |
| `EXPECT_TRUE(c)` / `EXPECT_FALSE(c)` | Vérifie une condition. |
| `ASSERT_EQ(attendu, obtenu)` | Comme `EXPECT_EQ`, mais **arrête** le test si c'est faux. À utiliser avant d'accéder à `a[0]` : inutile de continuer si le vecteur est vide. |
| `A_COMPLETER();` | Test **à trous** : à remplacer par vos `EXPECT_…`. Tant qu'il est là, le test est « en attente ». |
| `EN_ATTENTE("message");` | Test **déjà écrit**, mais pas encore actif : le reste du test **n'est pas exécuté**. À supprimer quand on commence la story. |

## 5. Les trois états d'un test

| État | Signification | Compte dans la CI |
|---|---|---|
| `OK` | Tous les `EXPECT_` sont vrais | vert |
| `ECHEC` | Au moins un `EXPECT_` est faux | **rouge** |
| `EN ATTENTE` | Pas encore à faire (`A_COMPLETER` ou `EN_ATTENTE`) | vert, mais compté à part |

Le résumé final donne les trois nombres : `N tests, M en echec, P en attente`. Le programme retourne 0 si `M = 0`, **même s'il reste des tests en attente** : la CI est donc verte au départ du projet. À la livraison (`tests_unitaires --strict`, étiquette `vX.Y.Z`), le programme retourne **2 s'il reste un test en attente** : on ne livre pas un projet inachevé.

**Pourquoi « en attente » plutôt que « rouge » ?** Au départ du projet, 38 tests décrivent du code que vous n'avez pas encore écrit. S'ils étaient rouges, la CI serait rouge en permanence et plus personne ne la regarderait. En attente, la CI ne devient rouge que pour un **vrai** problème. Le test en attente n'est pas un test réussi : il ne prouve **rien** tant que vous ne l'avez pas activé.

## 6. Le cycle d'une story

1. **Activer** les tests de la story : supprimer `EN_ATTENTE` ou remplacer `A_COMPLETER` par vos `EXPECT_`.
2. Lancer : les tests sont **rouges** (c'est normal : le code n'existe pas encore).
3. **Écrire le code** minimal pour faire passer **un** test.
4. Relancer : vert. Passer au test suivant.
5. Quand tout est vert : **tous** les tests du projet, commit, pull request.

Écrire le test avant le code force à savoir **ce qu'on veut**. C'est le principe du **TDD** (*test-driven development*).

## 7. Lancer les tests

```
build\Release\tests_unitaires.exe                      tous les tests
build\Release\tests_unitaires.exe Journal               seulement le groupe Journal
build\Release\tests_unitaires.exe Journal.LigneValide    un seul test
build\Release\tests_unitaires.exe --strict               refuse les tests en attente
ctest --test-dir build -C Release --output-on-failure    comme la CI
```

Le texte donné est un **filtre** : tout test dont le nom commence par ce texte est lancé.

## 8. Réutiliser la méthode dans un autre projet

Deux solutions.

### Solution A : copier `mini_test.h`

Copiez le seul fichier `tests/mini_test.h` et `tests/main_tests.cpp` dans votre projet. Dans `CMakeLists.txt` :

```cmake
enable_testing()
add_executable(tests_unitaires tests/main_tests.cpp tests/test_exemple.cpp)
target_include_directories(tests_unitaires PRIVATE tests)
target_link_libraries(tests_unitaires ma_bibliotheque)
add_test(NAME tests_unitaires COMMAND tests_unitaires)
```

Puis un fichier de test :

```cpp
#include "mini_test.h"
#include "mon_code.h"

TEST(MonCode, AdditionSimple) {
    EXPECT_EQ(4, addition(2, 2));
}
```

Point important : le code à tester doit être dans une **bibliothèque** (`add_library`) séparée du `main`, pour que le programme principal **et** les tests puissent l'utiliser (c'est le rôle de `cyberlog_lib` dans ce projet).

### Solution B : un vrai framework (GoogleTest ou Catch2)

Pour un projet réel, utilisez un framework éprouvé. `mini_test.h` a été écrit avec les **mêmes noms** que GoogleTest, pour faciliter le passage.

| Idée | `mini_test.h` | GoogleTest | Catch2 (v3) |
|---|---|---|---|
| Déclarer un test | `TEST(Groupe, Nom)` | `TEST(Groupe, Nom)` | `TEST_CASE("nom")` |
| Égalité, test continue | `EXPECT_EQ(a, b)` | `EXPECT_EQ(a, b)` | `CHECK(a == b)` |
| Égalité, test s'arrête | `ASSERT_EQ(a, b)` | `ASSERT_EQ(a, b)` | `REQUIRE(a == b)` |
| Condition | `EXPECT_TRUE(c)` | `EXPECT_TRUE(c)` | `CHECK(c)` |
| Test en attente | `EN_ATTENTE("…")` | `GTEST_SKIP() << "…";` | `SKIP("…");` |
| Brancher sur `ctest` | `add_test(…)` | `gtest_discover_tests(cible)` | `catch_discover_tests(cible)` |

Avec GoogleTest, `GTEST_SKIP()` marque le test comme **ignoré** (« skipped ») sans le faire échouer : c'est l'équivalent de notre « en attente ». Vérifiez dans la documentation de votre version : ces macros existent dans les versions récentes des deux frameworks.

Exemple minimal avec GoogleTest et CMake (`FetchContent`) :

```cmake
include(FetchContent)
FetchContent_Declare(googletest URL https://github.com/google/googletest/archive/refs/tags/v1.14.0.zip)
FetchContent_MakeAvailable(googletest)
enable_testing()
add_executable(tests tests/test_exemple.cpp)
target_link_libraries(tests GTest::gtest_main ma_bibliotheque)
include(GoogleTest)
gtest_discover_tests(tests)
```

## 9. La CI lance les tests à votre place

À chaque push et pull request, `.github/workflows/ci.yml` compile puis lance `ctest`. Un test **ECHEC** donne une croix rouge sur la pull request : **ne fusionnez jamais une pull request rouge**. Les tests des threads sont en plus lancés avec **ThreadSanitizer** (job `threads-sanitizer`).

## 10. Pour vérifier que vous avez compris

1. Quelle est la différence entre `EXPECT_EQ` et `ASSERT_EQ` ? Quand utiliser chacun ?
2. Pourquoi un test « en attente » ne rend-il pas la CI rouge ? Que faut-il savoir à son sujet ?
3. Que retourne `tests_unitaires --strict` s'il reste un test en attente ? Pourquoi à la livraison seulement ?
4. Écrivez de tête 4 tests (normal, limite, vide, invalide) pour une fonction `estPremier(int)`.
5. Pourquoi sépare-t-on le code dans une bibliothèque avant d'écrire des tests ?
