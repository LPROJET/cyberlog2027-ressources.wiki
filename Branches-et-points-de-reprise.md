> Source : Branches fournies et points de reprise. Version PDF et Word dans le [dépôt](https://github.com/LPROJET/cyberlog2027-ressources/blob/main/04-cours/guide-branches-et-todo.pdf).

Le dépôt étudiant est organisé comme un vrai projet d'équipe : **`main` compile et reste vert** ; vous créez **une branche par story** (`feature/us-xx-...`) ; le code « fourni » vit sur des branches `fourni/...` et `bonus/...` que vous **fusionnez** quand la story arrive ; des branches `depart-seance-...` servent de points de reprise.

## 1. Que contient `main` ?
- Le **squelette** compile ; les fonctions à écrire contiennent un commentaire `TODO` et un `@todo` Doxygen.
- Les tests sont de trois sortes : **verts** (déjà complets) ; **« à trous »** (le test contient `A_COMPLETER();` : il est **en attente** tant que vous ne l'avez pas écrit) ; **écrits, mais en attente** (le test est écrit, le code manque : sa première ligne est `EN_ATTENTE("...")`).
- Un test **en attente** n'est ni vert ni rouge : il ne fait pas échouer la CI. C'est ce qui garde `main` vert au départ. Le résumé affiche `N tests, 0 en echec, M en attente`.
- Le fichier de la story : `docs/stories/US-xx.md`.

**Le cycle d'une story** (TDD) :
1. **Test à trous** : remplacez `A_COMPLETER();` par vos `EXPECT_...`. Le test devient **actif** : il est rouge tant que le code n'existe pas.
2. **Test déjà écrit** : **supprimez** la ligne `EN_ATTENTE(...)` au début du test. Il devient actif, donc rouge.
3. **Code** : écrivez le minimum pour que les tests de votre story passent au vert, **avant** de pousser.
4. **Pull request** : aucun test de votre story ne doit rester « en attente » (c'est dans la Definition of Done). À la livraison (tag `vX.Y.Z`), le mode strict refuse **tout** test en attente.

Si un test est en attente parce qu'il dépend d'une autre story pas encore fusionnée, son message le dit : supprimez la ligne quand cette story est dans `main`.

## 2. Les branches fournies
| Branche | Story | À quel moment | Contenu |
|---|---|---|---|
| `fourni/US-11-succes-apres-echecs` | US-11 | S3 | règle `detecterSuccesApresEchecs` + 8 tests |
| `fourni/US-13-threads-mutex-semaphore` | US-13 | S3 bis | analyse parallèle, compteur, sémaphore, `demo_threads` |
| `fourni/US-14-serveur-tcp` | US-14 | S4 | serveur, client, rafale, protocole |
| `bonus/US-09-force-brute-rapide` | US-09 | bonus | test de performance |
| `bonus/US-12-options-ligne-de-commande` | US-12 | bonus | `arguments.h`, tests |

**Ordre de fusion conseillé** : US-11, puis US-13, puis US-14. L'analyse parallèle (US-13) utilise la règle de US-11, et le serveur (US-14) utilise le compteur et le sémaphore de US-13 : fusionnée seule, une branche `fourni/` ne compile donc pas.

```
git switch main
git pull
git switch -c feature/us-11-integration
git merge origin/fourni/US-11-succes-apres-echecs
```
Puis : ajouter l'appel dans `analyser`, relancer les tests, **pousser**, ouvrir la PR.

## 3. Travailler sur votre story
```
git switch main && git pull
git switch -c feature/us-03-force-brute
# compléter les tests, écrire le code, compiler, tester
git add src/forcebrute.cpp tests/test_forcebrute.cpp
git commit -m "feat: détecter la force brute (US-03)"
git push -u origin feature/us-03-force-brute
```
Puis la pull request, relue par le **binôme suivant**.

## 4. Si vous êtes en retard : les points de reprise
Dites-le au point de séance. Mieux vaut une story **comprise** qu'une story recopiée : le point de reprise n'est là que pour ne pas bloquer le reste du groupe. Chaque branche `depart-seance-...` contient le code corrigé de tout ce qui précède la séance, sans toucher à ce qui reste à faire.

| Branche | Début de | Contient en plus de `main` | Il reste à faire |
|---|---|---|---|
| `depart-seance-3` | S3 (mar. 19/01) | US-01, US-02, US-03, US-04 corrigées (tests complets) | US-05, US-06 (tests à trous, code à écrire) ; US-11 à intégrer |
| `depart-seance-3bis` | S3 bis (ven. 22/01) | + US-05, US-06 corrigées, US-11 intégrée (4 alertes), tests du rapport complets | US-13 |
| `depart-seance-4` | S4 (mar. 26/01) | + US-13 : compteur à mutex, sémaphore, analyse parallèle, `demo_threads` | US-14, revue R2, Doxygen, dossier de conception |
| `depart-seance-5` | S5 (ven. 29/01) | + US-14 : serveur, client, rafale | soutenance |

Les stories bonus (US-09, US-12) ne sont jamais incluses. Pour repartir d'un point de reprise sans perdre votre travail :
```
git fetch origin
git switch -c reprise/seance-3bis origin/depart-seance-3bis
```
Puis, si vous avez déjà des commits de votre binôme, fusionnez-les avec `git merge` ou prenez seulement les fichiers qui vous manquent avec `git restore --source origin/depart-seance-3bis -- src/regles.cpp`. Dites toujours au Scrum Master quelle branche vous avez utilisée.

**Le dépôt du groupe est créé par l'enseignante** avec toutes les branches `fourni/`, `bonus/` et `depart-seance-...`. S'il en manque, prévenez-la.
