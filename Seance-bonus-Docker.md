> Source : Séance bonus Docker : le serveur dans un conteneur. Version PDF et Word dans le [dépôt](https://github.com/LPROJET/cyberlog2027-ressources/blob/main/04-cours/2027-14-seance-docker-guide-etudiant.pdf).

---
title: "Séance bonus Docker : mettre le serveur CyberLog dans un conteneur"
subtitle: "Guide pas à pas en autonomie, vendredi 5 février 2027 (2 h, facultative, non notée)"
lang: fr
---

# Séance bonus Docker : mettre le serveur CyberLog dans un conteneur

**Vendredi 5 février 2027, 2 h.** Séance facultative et non notée, après les soutenances. Tu travailles en autonomie, en binôme, avec ce guide. Tu pars du **corrigé fourni** : le projet CyberLog complet, serveur TCP compris. Tu n'écris aucune ligne de C++.

À la fin, tu sauras construire une image Docker du serveur, le lancer dans un conteneur, l'arrêter proprement, et lancer le serveur et une rafale de clients avec une seule commande.

![Du code source au serveur dans un conteneur](images/docker-image-conteneur-port.png)

## Les mots à connaître

| Mot | Ce que c'est |
|---|---|
| **Image** | la recette figée : un système de base, plus ton programme déjà compilé. On la construit avec `docker build`. |
| **Conteneur** | un programme lancé à partir d'une image, isolé du reste de ton poste. On le lance avec `docker run`. |
| **Dockerfile** | le fichier texte qui décrit comment construire l'image. |
| **Port publié** | `-p 5000:5000` : le port 5000 de ton poste est relié au port 5000 du conteneur. |
| **Docker Compose** | un fichier `docker-compose.yml` qui décrit plusieurs conteneurs à lancer ensemble. |

## Déroulement conseillé

| Étape | Durée | Ce que tu fais |
|---|---|---|
| 0 | 10 min | vérifier que Docker fonctionne |
| 1 | 10 min | récupérer la branche de départ |
| 2 | 10 min | écrire le `.dockerignore` |
| 3 | 25 min | écrire la première moitié du `Dockerfile` : compiler et tester |
| 4 | 15 min | écrire la seconde moitié : l'image finale |
| 5 | 15 min | lancer le serveur et lui parler |
| 6 | 10 min | l'arrêter proprement |
| 7 | 20 min | tout lancer avec Docker Compose |
| 8 | 5 min | enregistrer ton travail avec Git |

Si tu prends du retard, passe à l'étape suivante avec le fichier complet donné dans le guide : tout est copiable.

---

## Étape 0 : vérifier que Docker fonctionne

Dans un terminal (PowerShell, Git Bash ou terminal de Linux) :

```bash
docker --version
docker compose version
docker info
```

- Les deux premières commandes affichent un numéro de version.
- `docker info` doit afficher des lignes `Server`. Si tu lis `Cannot connect to the Docker daemon`, Docker Desktop n'est pas lancé : démarre-le, attends que l'icône soit stable, puis recommence.

Appelle l'enseignante si Docker n'est pas installé ou si Docker Desktop refuse de démarrer : ne cherche pas pendant toute la séance.

## Étape 1 : récupérer la branche de départ

L'enseignante a publié la branche `bonus/docker-depart` dans le dépôt de ton groupe. Elle contient le projet corrigé, sans aucun fichier Docker. Dans le dossier de ton dépôt de groupe :

```bash
git fetch origin
git switch -c feature/docker-g23b-b2 origin/bonus/docker-depart
```

Remplace `g23b-b2` par **ton** groupe et **ton** binôme : deux binômes ne doivent pas utiliser le même nom de branche. Vérifie :

```bash
git status
ls
```

Tu dois voir les dossiers `src`, `app`, `outils`, `tests`, `data` et le fichier `CMakeLists.txt`. Il n'y a ni `Dockerfile`, ni `docker-compose.yml`.

## Étape 2 : le fichier `.dockerignore`

Quand tu construis une image, Docker envoie le dossier du projet à son moteur. Le `.dockerignore` liste ce qu'il ne doit **pas** envoyer : l'historique Git, les dossiers de compilation, les documents. Le build est plus rapide et l'image ne contient rien d'inutile.

Crée le fichier `.dockerignore` à la racine, avec exactement :

```text
# Ne pas envoyer à Docker ce qui ne sert pas à compiler
.git/
build/
out/
docs/
*.md
Dockerfile
docker-compose.yml
.dockerignore
```

## Étape 3 : première moitié du Dockerfile, compiler et tester

Crée le fichier `Dockerfile` (sans extension) à la racine, avec ceci :

```dockerfile
# ---------- Étape 1 : compiler et tester ----------
FROM ubuntu:24.04 AS compilation
RUN apt-get update \
 && apt-get install -y --no-install-recommends g++ cmake make \
 && rm -rf /var/lib/apt/lists/*
WORKDIR /src
COPY CMakeLists.txt ./
COPY src ./src
COPY app ./app
COPY outils ./outils
COPY tests ./tests
COPY data ./data
RUN cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
 && cmake --build build -j2
# Si un test échoue, la construction de l'image s'arrête ici
RUN ctest --test-dir build --output-on-failure
```

Ce que fait chaque ligne :

| Ligne | Explication |
|---|---|
| `FROM ubuntu:24.04 AS compilation` | on part d'un Ubuntu vide et on nomme cette étape `compilation` |
| `RUN apt-get install ...` | installe le compilateur, CMake et make **dans l'image** : ton poste n'a rien à installer |
| `WORKDIR /src` | dossier de travail dans l'image |
| `COPY ...` | copie les dossiers utiles de ton poste vers l'image |
| `RUN cmake ... && cmake --build ...` | exactement les commandes que tu connais, mais dans l'image |
| `RUN ctest ...` | lance les tests ; **si un test échoue, la commande échoue et l'image n'est pas créée** |

Construis seulement cette première étape :

```bash
docker build --progress=plain --target compilation -t cyberlog:build .
```

La première fois, c'est long (téléchargement d'Ubuntu et du compilateur). Fais défiler la sortie : tu dois lire la compilation, puis `100% tests passed, 0 tests failed out of 1`.

Relance ensuite la même commande : elle est presque instantanée, car Docker réutilise chaque ligne déjà exécutée (on parle de **cache**). Si tu modifies un fichier de `src`, seules les lignes à partir de `COPY src` sont refaites.

> **Question.** Pourquoi le `Dockerfile` copie-t-il `CMakeLists.txt` et les dossiers séparément, plutôt que tout le projet d'un coup ? *Réponse à vérifier en fin de séance : pour ne copier que ce qui sert, et pour que le cache soit utile.*

## Étape 4 : seconde moitié, l'image finale

L'image `compilation` contient le compilateur, les sources et les fichiers de build : elle est lourde. Pour lancer le serveur, on n'a besoin que des exécutables. Ajoute à la **fin** du `Dockerfile` :

```dockerfile

# ---------- Étape 2 : l'image finale, petite ----------
FROM ubuntu:24.04
# Un utilisateur sans droits : le serveur n'a pas besoin d'être root
RUN useradd --system --no-create-home cyberlog
COPY --from=compilation /src/build/serveur /src/build/serveur_sans_mutex /src/build/client /src/build/rafale /usr/local/bin/
USER cyberlog
EXPOSE 5000
ENTRYPOINT ["serveur"]
CMD ["5000", "4"]
```

| Ligne | Explication |
|---|---|
| `FROM ubuntu:24.04` | une nouvelle image repart de zéro : sans compilateur |
| `COPY --from=compilation ...` | ne prend que les quatre exécutables compilés à l'étape 1 |
| `USER cyberlog` | le serveur tourne avec un utilisateur sans droits : une faille dans le serveur donnerait moins de pouvoir |
| `EXPOSE 5000` | documente le port d'écoute (ne l'ouvre pas : c'est `-p` qui le fait) |
| `ENTRYPOINT ["serveur"]` | le programme lancé |
| `CMD ["5000", "4"]` | ses arguments par défaut : port 5000, 4 clients à la fois (comme `serveur 5000 4`) |

Construis l'image complète et compare les tailles :

```bash
docker build -t cyberlog:2027 .
docker images
```

Dans la liste, `cyberlog:build` (étape 1) est nettement plus grosse que `cyberlog:2027` (image finale) : c'est l'intérêt des deux étapes.

## Étape 5 : lancer le serveur et lui parler

```bash
docker run -d --name serveur -p 5000:5000 cyberlog:2027
docker ps
docker logs serveur
```

| Option | Rôle |
|---|---|
| `-d` | le conteneur tourne en arrière-plan |
| `--name serveur` | un nom pour le retrouver |
| `-p 5000:5000` | relie le port 5000 de ton poste au port 5000 du conteneur |

`docker ps` montre `0.0.0.0:5000->5000/tcp`. `docker logs` affiche `serveur en ecoute sur le port 5000 (4 clients a la fois)`.

Parle au serveur avec le programme `client`, qui est dans l'image :

```bash
docker exec -it serveur client 127.0.0.1 5000
```

Tape `PING` (réponse `PONG`), puis `LOG` suivi d'une ligne de journal de ton choix, puis `STATS`, puis `QUIT`. Dans un autre terminal, regarde le serveur réagir :

```bash
docker logs serveur
```

Tu peux suivre en direct avec `docker logs -f serveur` (arrêt : Ctrl+C).

> **Pourquoi `127.0.0.1` ?** `docker exec` lance le client **dans** le conteneur. Pour lui, le serveur est sur le même ordinateur. Le client doit recevoir une **adresse IP**, pas un nom comme `serveur`.

Si tu as compilé le projet sur ton poste, tu peux aussi lancer ton propre `client` ou `rafale` **depuis ton poste** : grâce à `-p 5000:5000`, `127.0.0.1:5000` arrive dans le conteneur.

## Étape 6 : arrêter proprement

Chronomètre l'arrêt :

```bash
docker stop serveur
```

Tu constateras que cela prend **environ 10 secondes**. Vérifie le code de sortie, puis supprime le conteneur :

```bash
docker inspect serveur --format "{{.State.ExitCode}}"
docker rm serveur
```

Le code est **137** : le serveur a été tué de force. Explication : `docker stop` envoie d'abord un signal d'arrêt poli (`SIGTERM`) au programme n° 1 du conteneur. Notre serveur ne sait pas le gérer ; et dans un conteneur, le programme n° 1 **ignore** `SIGTERM` s'il n'a pas prévu de le gérer. Docker attend donc 10 secondes puis force l'arrêt.

La solution, sans toucher au code : lancer avec un petit programme d'initialisation qui transmet les signaux. Option `--init` :

```bash
docker run -d --init --name serveur -p 5000:5000 cyberlog:2027
docker stop serveur
docker inspect serveur --format "{{.State.ExitCode}}"
docker rm serveur
```

L'arrêt est maintenant immédiat, avec le code **143** (arrêté par `SIGTERM`). Retiens : **un serveur dans un conteneur doit pouvoir s'arrêter vite**, par exemple pour être remplacé par une nouvelle version.

## Étape 7 : tout lancer avec Docker Compose

Taper de longues commandes à chaque fois est pénible. Docker Compose les range dans un fichier. Crée `docker-compose.yml` à la racine :

```yaml
# Lancer le serveur :        docker compose up -d serveur
# Lancer la rafale :         docker compose run --rm rafale
# Tout arrêter :             docker compose down
services:
  serveur:
    build: .
    image: cyberlog:2027
    ports:
      - "5000:5000"          # port de l'hôte : port du conteneur
    command: ["5000", "4"]   # port d'écoute, nombre de clients à la fois
    init: true               # un petit programme transmet le signal d'arrêt au serveur

  rafale:
    image: cyberlog:2027
    entrypoint: ["rafale"]
    command: ["4", "20000", "5000"]   # clients, messages par client, port
    network_mode: "service:serveur"   # même réseau que le serveur : 127.0.0.1 est le serveur
    depends_on:
      - serveur
    profiles: ["outils"]              # ne démarre pas avec « up », seulement avec « run »

  client:
    image: cyberlog:2027
    entrypoint: ["client"]
    command: ["127.0.0.1", "5000"]
    network_mode: "service:serveur"
    stdin_open: true
    tty: true
    depends_on:
      - serveur
    profiles: ["outils"]
```

Lis-le : chaque ligne correspond à une option que tu viens de taper (`init: true` = `--init`, `ports` = `-p`).

Un point à comprendre : `rafale` et `client` utilisent l'adresse `127.0.0.1`. Pour qu'ils trouvent le serveur, `network_mode: "service:serveur"` les place **dans le même réseau que le serveur** : pour eux, `127.0.0.1` est le serveur.

Lance le serveur, la rafale, puis arrête tout :

```bash
docker compose up -d serveur
docker compose run --rm rafale
docker compose logs serveur
docker compose down
```

La rafale envoie 4 clients × 20 000 messages. Tu dois lire :

```text
reponse du serveur : STATS requetes=80005
attendu            : STATS requetes=80005
```

(Les quelques requêtes en plus des 80 000 sont les requêtes de contrôle de la rafale.) **Relance** `docker compose up -d serveur` avant chaque rafale : le compteur du serveur n'est remis à zéro que quand le serveur redémarre.

Pour parler au serveur à la main avec Compose : `docker compose run --rm client`.

### Pour aller plus loin : l'expérience sans mutex

L'image contient aussi `serveur_sans_mutex`, le même serveur sans protection du compteur (séance 4). Dans un terminal :

```bash
docker run -d --init --name sm -p 5001:5000 --entrypoint serveur_sans_mutex cyberlog:2027 5000
```

Puis lance une rafale qui partage le réseau de ce conteneur (même principe que `network_mode` dans Compose) :

```bash
docker run --rm --network container:sm --entrypoint rafale cyberlog:2027 8 50000 5000
```

C'est 8 clients, 50 000 messages chacun, port 5000. Le total attendu est 400009 ; le serveur sans mutex en annonce le plus souvent moins, et le résultat change à chaque essai. Redémarre le serveur entre deux essais avec `docker restart sm`. Termine par `docker rm -f sm`.

## Étape 8 : enregistrer ton travail avec Git

Tu as créé trois fichiers. Ils respectent les règles habituelles : un message au format `type: description`.

```bash
git status
git add .dockerignore Dockerfile docker-compose.yml
git commit -m "feat: Dockerfile et docker-compose pour le serveur TCP"
git push -u origin HEAD
```

Il n'y a pas de pull request obligatoire : la séance n'est pas notée. Tu ne pousses **pas** sur `main`.

Ensuite, nettoie ton poste :

```bash
docker compose down
docker ps -a
docker image prune
docker system df
```

## Contrôle final

- [ ] `docker build -t cyberlog:2027 .` réussit et les tests passent pendant la construction.
- [ ] `docker run -d --init --name serveur -p 5000:5000 cyberlog:2027` démarre un serveur ; `docker logs serveur` le montre.
- [ ] `docker stop serveur` répond immédiatement avec `--init`, et dure 10 secondes sans.
- [ ] `docker compose up -d serveur` puis `docker compose run --rm rafale` affiche 80005 pour 80005.
- [ ] Les trois fichiers sont commités et poussés sur ta branche `feature/docker-...`.

## Dépannage

| Message ou symptôme | Cause | Solution |
|---|---|---|
| `Cannot connect to the Docker daemon` | Docker n'est pas lancé | démarrer Docker Desktop, attendre, relancer la commande |
| `port is already allocated` | le port 5000 est déjà pris (un ancien conteneur, ou un autre programme) | `docker ps` puis `docker rm -f <nom>` ; ou publier sur un autre port : `-p 5002:5000` |
| `the input device is not a TTY` | `-it` dans certains terminaux Windows (Git Bash) | utiliser PowerShell ; ou ajouter `winpty` devant la commande |
| `Conflict. The container name "/serveur" is already in use` | un conteneur de ce nom existe déjà | `docker rm -f serveur` |
| `COPY failed: file not found` | un dossier n'est pas dans le dossier de travail, ou il est listé dans `.dockerignore` | relancer depuis la racine du projet ; relire `.dockerignore` |
| `failed to solve: ... pull access denied` / `no such host` | pas d'accès à Internet ou au registre Docker | tester `docker run --rm hello-world` ; appeler l'enseignante |
| le build recommence tout | une ligne au-dessus a changé | normal : le cache s'arrête à la première ligne modifiée |
| `connexion impossible : serveur lance ? bon port ?` | le serveur n'est pas lancé ou pas sur ce port | `docker ps` puis `docker logs serveur` |
| le total de la rafale est plus grand que prévu | un test précédent a déjà compté des requêtes | `docker compose down` puis `docker compose up -d serveur` |

## Pour retenir

- Une **image** se construit une fois ; on lance autant de **conteneurs** qu'on veut.
- Le `Dockerfile` à deux étapes : on compile dans une image lourde, on livre une image légère.
- `-p hôte:conteneur` rend un port du conteneur joignable depuis ton poste.
- Le serveur doit pouvoir s'arrêter : `--init` (ou `init: true`) transmet les signaux.
- Docker rend l'installation reproductible : un autre poste, avec Docker, obtient le même serveur en deux commandes.

Documentation officielle : [docs.docker.com/get-started](https://docs.docker.com/get-started/) et [référence du Dockerfile](https://docs.docker.com/reference/dockerfile/).

*Les commandes de ce guide ont été essayées sous Linux sur le projet corrigé. Les écrans de Docker Desktop (Windows) n'ont pas pu être vérifiés ici.*
