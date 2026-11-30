# Compiler GitArt

GitArt est un fork de [Gittyup](https://github.com/Murmele/Gittyup), basé sur Qt 6, C++17 et libgit2.

## Prérequis

- CMake ≥ 3.19
- Ninja (ou un autre générateur CMake)
- Qt6 ≥ 6.4 (Concurrent, Core, Core5Compat, Gui, Network, Widgets, Test, +DBus sur Linux)
- git (CLI, utilisé par l'app)
- libgit2, libssh2, OpenSSL, cmark, hunspell, Lua (ou leurs sous-modules fournis dans `dep/`)
- Le dépôt utilise des sous-modules git : à cloner avec `--recurse-submodules`.

## macOS

```bash
# Dépendances via Homebrew
brew install qt cmake ninja libgit2 libssh2 openssl cmark hunspell lua

# Cloner (si pas déjà fait) avec les sous-modules
git clone --recurse-submodules https://github.com/Tiama01/GITART.git
cd GITART

# Configurer et compiler
mkdir -p build/release && cd build/release
cmake -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_PREFIX_PATH="$(brew --prefix qt)" \
      ../..
ninja

# Lancer l'application
./src/app/gitart.app/Contents/MacOS/gitart
```

GitArt cible `CMAKE_OSX_DEPLOYMENT_TARGET=11.0` : les paquets produits doivent
pouvoir s'installer sur macOS 11 (Big Sur) et versions ultérieures, pas
seulement sur la version du Mac utilisé pour compiler.

## Linux

```bash
# Exemple Debian/Ubuntu — adapter selon la distribution
sudo apt install cmake ninja-build qt6-base-dev qt6-5compat-dev \
                  libgit2-dev libssh2-1-dev libssl-dev git

git clone --recurse-submodules https://github.com/Tiama01/GITART.git
cd GITART

mkdir -p build/release && cd build/release
cmake -G Ninja -DCMAKE_BUILD_TYPE=Release ../..
ninja

./src/app/gitart
```

## Windows

```powershell
# Qt6 (via l'installeur officiel ou vcpkg), CMake et Ninja doivent être
# disponibles dans le PATH.

git clone --recurse-submodules https://github.com/Tiama01/GITART.git
cd GITART

mkdir build\release
cd build\release
cmake -G Ninja -DCMAKE_BUILD_TYPE=Release ..\..
ninja

.\src\app\gitart.exe
```

## Créer un paquet installable

Une fois le build terminé, depuis le dossier `build/release` :

```bash
ninja package
```

Produit selon la plateforme : `.dmg` (macOS), `.exe` NSIS (Windows), ou
`.tar.gz`/AppImage/Flatpak (Linux), nommé `GitArt-<version>`.

## Dépannage

- **CMake ne trouve pas Qt6** : passer `-DCMAKE_PREFIX_PATH=<chemin vers Qt6>`
  explicitement (ex. `$(brew --prefix qt)` sur macOS, ou le dossier
  `<Qt install>/6.x.x/<arch>` sur Windows/Linux).
- **Sous-modules manquants** : relancer `git submodule update --init --recursive`
  depuis la racine du dépôt.
- **Tests** : désactivables avec `-DENABLE_TESTS=OFF` si la compilation des
  tests pose problème.
