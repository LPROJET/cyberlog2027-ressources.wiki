> Source : ThreadSanitizer : lire une alerte de data race. Version PDF et Word dans le [dépôt](https://github.com/LPROJET/cyberlog2027-ressources/blob/main/04-cours/fiche-threadsanitizer-etudiant.pdf).

BTS CIEL IR · mini-projet Cyber · fiche étudiante. Sans connexion Internet : la sortie à lire est **dans ce document** (option A). Pour la refaire vous-mêmes sous Linux ou WSL : option B.

## C'est quoi ?

ThreadSanitizer (TSan) surveille les accès mémoire d'un programme compilé avec `-fsanitize=thread -g`. Il signale une **data race** : deux threads, une même variable, au moins une écriture, aucun mutex. Il la détecte même quand le résultat paraît juste ce jour-là.

## Option A : lire la sortie préparée (aucun réseau, aucun Linux)

Cette sortie a été obtenue sous Linux (g++ 13.3) sur `demo_threads`, branche `fourni/US-13`. Cherchez quatre repères :

1. `WARNING: ThreadSanitizer: data race` : l'alerte ;
2. `Read of size 4 … by thread T2` et `Previous write of size 4 … by thread T1` : les deux threads qui se battent ;
3. `demo_threads.cpp:27` : la ligne en cause ;
4. `SUMMARY` : le résumé.

Questions : quelle ligne est en cause ? Quels threads se battent ? Pourquoi la démonstration « avec mutex » ne produit-elle aucune alerte ?

```text
# ThreadSanitizer sur demo_threads (branche fourni/US-13), Linux, g++ 13.3, -fsanitize=thread -g
# Commande : ./build-tsan/demo_threads   (code de sortie 66 : ThreadSanitizer a trouvé des data races)

===== SORTIE STANDARD =====
1. Sans protection : 309979 (attendu 400000)
2. Avec mutex      : 400000 (attendu 400000)
3. Parking (2 places, 5 voitures) :
  voiture 1 entre
  voiture 2 entre
  voiture 1 sort
  voiture 2 sort
  voiture 3 entre
  voiture 4 entre
  voiture 3 sort
  voiture 4 sort
  voiture 5 entre
  voiture 5 sort
  duree totale : 601 ms (3 vagues de 200 ms)

===== SORTIE D'ERREUR (ThreadSanitizer) =====
==================
WARNING: ThreadSanitizer: data race (pid=731)
  Read of size 4 at 0x7ffc6afa2310 by thread T2:
    #0 operator() outils/demo_threads.cpp:27 (demo_threads+0x25d4)
    #1 __invoke_impl<void, compteurSansProtection()::<lambda()> > /usr/include/c++/13/bits/invoke.h:61 (demo_threads+0x400f)
    #2 __invoke<compteurSansProtection()::<lambda()> > /usr/include/c++/13/bits/invoke.h:96 (demo_threads+0x3e92)
    #3 _M_invoke<0> /usr/include/c++/13/bits/std_thread.h:292 (demo_threads+0x3cb6)
    #4 operator() /usr/include/c++/13/bits/std_thread.h:299 (demo_threads+0x3ba8)
    #5 _M_run /usr/include/c++/13/bits/std_thread.h:244 (demo_threads+0x3aca)
    #6 <null> <null> (libstdc++.so.6+0xecdb3)

  Previous write of size 4 at 0x7ffc6afa2310 by thread T1:
    #0 operator() outils/demo_threads.cpp:27 (demo_threads+0x25e2)
    #1 __invoke_impl<void, compteurSansProtection()::<lambda()> > /usr/include/c++/13/bits/invoke.h:61 (demo_threads+0x400f)
    #2 __invoke<compteurSansProtection()::<lambda()> > /usr/include/c++/13/bits/invoke.h:96 (demo_threads+0x3e92)
    #3 _M_invoke<0> /usr/include/c++/13/bits/std_thread.h:292 (demo_threads+0x3cb6)
    #4 operator() /usr/include/c++/13/bits/std_thread.h:299 (demo_threads+0x3ba8)
    #5 _M_run /usr/include/c++/13/bits/std_thread.h:244 (demo_threads+0x3aca)
    #6 <null> <null> (libstdc++.so.6+0xecdb3)

  Location is stack of main thread.

  Location is global '<null>' at 0x000000000000 ([stack]+0x1f310)

  Thread T2 (tid=734, running) created by main thread at:
    #0 pthread_create ../../../../src/libsanitizer/tsan/tsan_interceptors_posix.cpp:1022 (libtsan.so.2+0x5ac1a)
    #1 std::thread::_M_start_thread(std::unique_ptr<std::thread::_State, std::default_delete<std::thread::_State> >, void (*)()) <null> (libstdc++.so.6+0xeceb0)
    #2 compteurSansProtection outils/demo_threads.cpp:26 (demo_threads+0x2678)
    #3 main outils/demo_threads.cpp:72 (demo_threads+0x2e78)

  Thread T1 (tid=733, running) created by main thread at:
    #0 pthread_create ../../../../src/libsanitizer/tsan/tsan_interceptors_posix.cpp:1022 (libtsan.so.2+0x5ac1a)
    #1 std::thread::_M_start_thread(std::unique_ptr<std::thread::_State, std::default_delete<std::thread::_State> >, void (*)()) <null> (libstdc++.so.6+0xeceb0)
    #2 compteurSansProtection outils/demo_threads.cpp:26 (demo_threads+0x2678)
    #3 main outils/demo_threads.cpp:72 (demo_threads+0x2e78)

SUMMARY: ThreadSanitizer: data race outils/demo_threads.cpp:27 in operator()
==================
==================
WARNING: ThreadSanitizer: data race (pid=731)
  Write of size 4 at 0x7ffc6afa2310 by thread T2:
    #0 operator() outils/demo_threads.cpp:27 (demo_threads+0x25e2)
    #1 __invoke_impl<void, compteurSansProtection()::<lambda()> > /usr/include/c++/13/bits/invoke.h:61 (demo_threads+0x400f)
    #2 __invoke<compteurSansProtection()::<lambda()> > /usr/include/c++/13/bits/invoke.h:96 (demo_threads+0x3e92)
    #3 _M_invoke<0> /usr/include/c++/13/bits/std_thread.h:292 (demo_threads+0x3cb6)
    #4 operator() /usr/include/c++/13/bits/std_thread.h:299 (demo_threads+0x3ba8)
    #5 _M_run /usr/include/c++/13/bits/std_thread.h:244 (demo_threads+0x3aca)
    #6 <null> <null> (libstdc++.so.6+0xecdb3)

  Previous write of size 4 at 0x7ffc6afa2310 by thread T1:
    #0 operator() outils/demo_threads.cpp:27 (demo_threads+0x25e2)
    #1 __invoke_impl<void, compteurSansProtection()::<lambda()> > /usr/include/c++/13/bits/invoke.h:61 (demo_threads+0x400f)
    #2 __invoke<compteurSansProtection()::<lambda()> > /usr/include/c++/13/bits/invoke.h:96 (demo_threads+0x3e92)
    #3 _M_invoke<0> /usr/include/c++/13/bits/std_thread.h:292 (demo_threads+0x3cb6)
    #4 operator() /usr/include/c++/13/bits/std_thread.h:299 (demo_threads+0x3ba8)
    #5 _M_run /usr/include/c++/13/bits/std_thread.h:244 (demo_threads+0x3aca)
    #6 <null> <null> (libstdc++.so.6+0xecdb3)

  Location is stack of main thread.

  Location is global '<null>' at 0x000000000000 ([stack]+0x1f310)

  Thread T2 (tid=734, running) created by main thread at:
    #0 pthread_create ../../../../src/libsanitizer/tsan/tsan_interceptors_posix.cpp:1022 (libtsan.so.2+0x5ac1a)
    #1 std::thread::_M_start_thread(std::unique_ptr<std::thread::_State, std::default_delete<std::thread::_State> >, void (*)()) <null> (libstdc++.so.6+0xeceb0)
    #2 compteurSansProtection outils/demo_threads.cpp:26 (demo_threads+0x2678)
    #3 main outils/demo_threads.cpp:72 (demo_threads+0x2e78)

  Thread T1 (tid=733, finished) created by main thread at:
    #0 pthread_create ../../../../src/libsanitizer/tsan/tsan_interceptors_posix.cpp:1022 (libtsan.so.2+0x5ac1a)
    #1 std::thread::_M_start_thread(std::unique_ptr<std::thread::_State, std::default_delete<std::thread::_State> >, void (*)()) <null> (libstdc++.so.6+0xeceb0)
    #2 compteurSansProtection outils/demo_threads.cpp:26 (demo_threads+0x2678)
    #3 main outils/demo_threads.cpp:72 (demo_threads+0x2e78)

SUMMARY: ThreadSanitizer: data race outils/demo_threads.cpp:27 in operator()
==================
ThreadSanitizer: reported 2 warnings
```

## Option B : en direct sous Linux ou WSL (facultatif, chez vous)

Sur Windows 10 ou 11, WSL s'installe avec `wsl --install` (terminal administrateur), puis dans Ubuntu :

```bash
sudo apt update
sudo apt install -y g++ cmake git
```

Puis, depuis le dépôt de votre groupe (remplacez `X` par 1 ou 2) :

```bash
git clone https://github.com/LPROJET/cyberlog2027-gX.git
cd cyberlog2027-gX
git fetch origin
git switch -c essai-tsan origin/fourni/US-13-threads-mutex-semaphore
cmake -S . -B build-tsan -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS="-fsanitize=thread -g"
cmake --build build-tsan --target demo_threads
./build-tsan/demo_threads
echo $?
```

Le code de sortie `66` signifie que TSan a trouvé des data races. Sur une branche où votre story est intégrée, les tests de threads se lancent ainsi :

```bash
cmake --build build-tsan
./build-tsan/tests_unitaires Parallele
./build-tsan/tests_unitaires Mutex
./build-tsan/tests_unitaires Semaphore
./build-tsan/tests_unitaires Protocole
```

Vous devez obtenir `0 en échec` et aucune ligne `WARNING: ThreadSanitizer`.

## Pièges

- TSan ralentit le programme : ne mesurez jamais une performance avec lui.
- `-g` est nécessaire pour avoir les numéros de ligne.
- Sur certains noyaux, si TSan affiche « unexpected memory mapping », lancez `sudo sysctl vm.mmap_rnd_bits=28` puis relancez (cela règle le plus souvent le problème ; non essayé ici).
- Dans GitHub, la CI lance les mêmes tests avec TSan (tâche `threads-sanitizer`).
