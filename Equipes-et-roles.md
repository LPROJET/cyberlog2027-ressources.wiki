> Source : Équipes et rôles. Version PDF et Word dans le [dépôt](https://github.com/LPROJET/cyberlog2027-ressources/blob/main/04-cours/guide-equipes-et-roles.pdf).

## 1. Le principe
- Un **groupe** = une équipe projet = **un dépôt GitHub** (créé depuis le modèle, dans l'organisation LPROJET).
- Dans le groupe, on travaille en **binômes** : un **pilote** (il tape) et un **copilote** (il relit, cherche, pense aux cas limites). **On échange les rôles toutes les 30 minutes.**
- **Groupe G23B : 3 binômes. Groupe G14B : 4 binômes.**

## 2. Les rôles Scrum
| Rôle | Qui ? | Ce qu'il fait |
|---|---|---|
| **Product Owner** | l'enseignant | porte le besoin, ordonne le backlog, accepte ou refuse les stories |
| **Scrum Master** | **un binôme différent à chaque séance** | mène le point de séance (10 min) et les 20 dernières minutes, tient le Kanban à jour, vérifie la CI |
| **Développeurs** | tous, Scrum Master du jour compris | code, tests, diagrammes, documents |

**Scrum Master** : tableau tournant. Groupe G23B : S1 B1, S2 B2, S3 B3, S3 bis B3 (même binôme que S3), S4 B1 (un second Scrum Master peut être un binôme choisi en séance 1, par défaut B1). Groupe G14B : S1 B1, S2 B2, S3 B3, S3 bis B3 (même binôme que S3), S4 B4.

## 3. Qui fait quelles stories ?
La distribution se fait **en S1, selon le niveau** de chacun (le binôme le plus à l'aise prend US-03).

### Groupe G14B (4 binômes)
| Binôme | Sprint 1 | Sprint 2 |
|---|---|---|
| B1 | US-01 | US-06 |
| B2 | US-02 (les tests en S1, le code en S2) | US-05 |
| B3 | US-03 | US-11 |
| B4 | US-04 et US-10 | US-13 et US-14 |

### Groupe G23B (3 binômes)
| Binôme | Sprint 1 | Sprint 2 |
|---|---|---|
| B1 | US-01 et US-02 | US-06 |
| B2 | US-03 | US-11 et US-13 |
| B3 | US-04 et US-10 | US-05 et US-14 |

**Dépendances** : US-06 s'appuie sur US-03 à US-05 (déjà fusionnées) ; US-11 s'ajoute dans `analyser` (fichier de US-06 : prévenez-vous) ; US-14 utilise le compteur et le sémaphore de US-13 : lisez-les ensemble.

## 4. Revues en anneau
La PR de B1 est relue par B2, celle de B2 par B3, et ainsi de suite ; la dernière est relue par B1 (groupe G23B : B3 → B1 ; groupe G14B : B4 → B1). Le relecteur utilise `.github/pull_request_template.md`. **R1 (15/01) et R2 (26/01)** : revues non notées qui situent votre niveau (1 à 4) et donnent lieu à un échange oral.

## 5. Évaluation
Soutenance de 10 minutes par étudiant, le 29/01. Page commune du binôme (conservée) et **page personnelle** (notée). Poids : C01 30 %, C03 20 %, C08 25 %, C10 25 %. Les élèves en attente restent dans la salle.

## 6. Conseils
- Un conflit Git n'est pas une faute : lisez `guide-git-github.md`, § 8.
- Si votre binôme est en retard, **dites-le au point de séance**.
- À l'oral, vous expliquez **votre** code et votre binôme **complète** ; chacun répond sur ses diagrammes.
