> Source : Vérifier que son poste est prêt. Version PDF et Word dans le [dépôt](https://github.com/LPROJET/cyberlog2027-ressources/blob/main/04-cours/guide-poste-pret.pdf).

Avant la séance 1, chacun vérifie son poste. Cela prend **cinq minutes** et évite de perdre la première heure.

## Ce qu'il faut avoir

| Outil | Pourquoi | Comment vérifier |
|---|---|---|
| Git | cloner, commiter, pousser | `git --version` |
| CMake | configurer et compiler | `cmake --version` |
| Un compilateur C++17 | compiler CyberLog | Visual Studio 2022 (charge de travail *Développement Desktop en C++*), ou `g++ --version` |
| Votre identité Git | signer vos commits | `git config --global user.name` et `git config --global user.email` |
| Un compte GitHub | accéder au dépôt de votre groupe | connexion sur github.com |

## Méthode 1 : à la main

Dans un terminal : `git --version`, `cmake --version`, puis (si vous avez cloné le dépôt) :

```
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

Résultat attendu sur `main` : `47 tests, 0 en echec, 38 en attente` dans la sortie (les tests à écrire sont « en attente »), et `100% tests passed` à la fin.

## Méthode 2 : avec un script

Copiez le script correspondant à votre poste dans un fichier **en dehors** du dossier du projet, puis lancez-le **depuis le dossier du projet**. Il ne modifie rien : il affiche `[ OK ]` ou `[ KO ]` pour chaque point, avec le conseil à suivre.

### Git Bash, Linux ou macOS : `verifier-poste.sh`

```bash
#!/usr/bin/env bash
# Vérifie qu'un poste (Linux, macOS ou Git Bash) est prêt pour CyberLog.
ok=0; ko=0
verifie() {   # verifie "nom" commande_a_tester "conseil"
  if command -v "$2" >/dev/null 2>&1; then
    echo "[ OK ] $1 : $("$2" --version 2>&1 | head -n 1)"; ok=$((ok+1))
  else
    echo "[ KO ] $1 introuvable. $3"; ko=$((ko+1))
  fi
}
verifie "Git" git "Installer Git pour Windows."
verifie "CMake" cmake "Installer l'outil CMake (ou le composant CMake de Visual Studio)."
if command -v g++ >/dev/null 2>&1; then verifie "Compilateur C++" g++ ""
elif command -v clang++ >/dev/null 2>&1; then verifie "Compilateur C++" clang++ ""
else echo "[ KO ] Compilateur C++ introuvable. Installer g++ (ou Visual Studio, voir verifier-poste.ps1)."; ko=$((ko+1)); fi
n=$(git config --global user.name 2>/dev/null); e=$(git config --global user.email 2>/dev/null)
if [ -n "$n" ] && [ -n "$e" ]; then echo "[ OK ] Identité Git : $n <$e>"; ok=$((ok+1))
else echo "[ KO ] Identité Git absente. Taper : git config --global user.name \"Prénom Nom\" puis git config --global user.email \"adresse@exemple.fr\""; ko=$((ko+1)); fi
if [ -f CMakeLists.txt ] && [ -d tests ]; then
  echo "[ OK ] Vous êtes dans le dossier du projet."; ok=$((ok+1))
  if [ -z "$(git status --porcelain 2>/dev/null)" ]; then echo "[ OK ] Dépôt propre (rien à commiter)."; ok=$((ok+1))
  else echo "[ -- ] Des fichiers sont modifiés : vérifiez avec git status."; fi
else echo "[ -- ] Pas dans le dossier du projet : placez-vous dans le dossier cloné pour tester la compilation."; fi
echo; echo "Résultat : $ok vérification(s) réussie(s), $ko à corriger."
[ "$ko" -eq 0 ]
```

Lancement : `bash chemin/vers/verifier-poste.sh`

### Windows PowerShell : `verifier-poste.ps1`

```powershell
# Vérifie qu'un poste Windows est prêt pour CyberLog (PowerShell).
$ok = 0; $ko = 0
function Verifie($nom, $commande, $conseil) {
    $c = Get-Command $commande -ErrorAction SilentlyContinue
    if ($c) { Write-Host "[ OK ] $nom : $($c.Source)"; $script:ok++ }
    else    { Write-Host "[ KO ] $nom introuvable. $conseil"; $script:ko++ }
}
Verifie "Git" "git" "Installer Git pour Windows."
Verifie "CMake" "cmake" "Installer le composant CMake de Visual Studio, ou cmake.org."
$vswhere = "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe"
if (Test-Path $vswhere) {
    $vs = & $vswhere -latest -products * -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64 -property displayName
    if ($vs) { Write-Host "[ OK ] Visual Studio avec outils C++ : $vs"; $ok++ }
    else { Write-Host "[ KO ] Visual Studio sans la charge de travail C++. Lancer Visual Studio Installer : Développement Desktop en C++."; $ko++ }
} else { Write-Host "[ KO ] Visual Studio introuvable. L'installer (édition Community) avec Développement Desktop en C++."; $ko++ }
$nom = git config --global user.name 2>$null; $mail = git config --global user.email 2>$null
if ($nom -and $mail) { Write-Host "[ OK ] Identité Git : $nom <$mail>"; $ok++ }
else { Write-Host "[ KO ] Identité Git absente. git config --global user.name `"Prénom Nom`" puis git config --global user.email `"adresse@exemple.fr`""; $ko++ }
if ((Test-Path CMakeLists.txt) -and (Test-Path tests)) { Write-Host "[ OK ] Vous êtes dans le dossier du projet."; $ok++ }
else { Write-Host "[ -- ] Pas dans le dossier du projet : placez-vous dans le dossier cloné." }
Write-Host ""
Write-Host "Résultat : $ok vérification(s) réussie(s), $ko à corriger."
if ($ko -gt 0) { exit 1 }
```

Lancement : `powershell -ExecutionPolicy Bypass -File chemin\vers\verifier-poste.ps1`. L'option `-ExecutionPolicy Bypass` ne vaut que pour cette exécution ; ne changez pas la politique de votre poste.

## Si un point est `[ KO ]`

Ne cherchez pas seul plus de dix minutes : notez le message exact et demandez de l'aide à l'enseignante avant la séance, ou au début de la séance 1. Pour Git, le guide de référence (`guide-git-reference.md`) a une partie dépannage.
