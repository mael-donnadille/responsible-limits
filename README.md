# Responsible Limits

## Présentation

Projet réalisé dans le cadre du cours d'architecture hexagonale à l'ESN81.

Ce projet fait partie d'une plateforme collaborative de paris sportifs fictifs.

**Élève 6 — Limites responsables**

## Objectifs

- Gérer le budget fictif des joueurs.
- Gérer les plafonds journaliers.
- Autoriser ou refuser les mises.
- Enregistrer et exposer l'historique des décisions.
- Garantir l'autonomie des microservices.

## Microservices

| Microservice | Responsabilité | Port prévu |
|---|---|---|
| Responsible Limits | Gestion des budgets et des limites | 8086 |
| Decision History | Historique des décisions | 8087 |

## Architecture

Chaque microservice respecte les principes de l'architecture hexagonale.

- **Domain** : règles métier indépendantes des technologies.
- **Application** : cas d'utilisation et interfaces des ports.
- **Infrastructure** : adaptateurs HTTP, XML et persistance.

Les dépendances sont orientées vers le domaine métier.

## Technologies

- C++20
- CMake
- HTTP
- XML
- Git et GitHub
- GitHub Actions

## Interconnexion

| Élève | Service | Interaction prévue |
|---|---|---|
| 1 | Catalogue Matchs | Consultation des matchs, si nécessaire |
| 3 | Probabilités et Joueurs | Vérification des joueurs |
| 5 | Ticket de pari | Autorisation ou refus des mises |

## Autonomie

Les microservices pourront fonctionner selon deux modes :

- **Integrated** : communication avec les microservices externes.
- **Stub** : simulation des microservices externes avec des données fictives.

## Contrats API

Les contrats d'échange XML seront disponibles dans le dossier `contracts/v1/`.

Les contrats sont actuellement en cours de définition.

## Sécurité

Les paramètres sensibles seront stockés dans un fichier `.env` exclu du dépôt Git.

Un fichier `.env.example` présentera les variables de configuration nécessaires.

## Tests

Le projet comportera des tests unitaires et des tests d'intégration.

## Compilation et exécution sous Windows

Prérequis pour PowerShell :

- CMake 3.20 ou supérieur, avec CTest, accessibles dans le `PATH`.
- GCC/G++ de MSYS2 avec prise en charge de C++20. Pour MSYS2 UCRT64, ajoutez `C:\msys64\ucrt64\bin` au `PATH` de la session pour accéder au compilateur et à ses bibliothèques d'exécution.
- `mingw32-make` ou Ninja, accessible dans le `PATH`.

Depuis la racine du dépôt, configurez le projet avec MinGW Makefiles si `mingw32-make` est disponible.

```powershell
cmake -S . -B build -G "MinGW Makefiles"
```

Sinon, configurez avec Ninja en sélectionnant explicitement G++.

```powershell
cmake -S . -B build -G Ninja -DCMAKE_CXX_COMPILER=g++
```

Choisissez un seul générateur par dossier de compilation. Pour en changer après une première configuration, utilisez un nouveau dossier de compilation et adaptez les commandes suivantes.

```powershell
cmake --build build
.\build\services\responsible-limits\responsible-limits.exe
.\build\services\decision-history\decision-history.exe
ctest --test-dir build -N
```

Pour compiler un seul service, ajoutez `--target responsible-limits` ou `--target decision-history` à la commande de compilation.

## État du projet

Les deux exécutables sont des programmes de validation technique. Ils affichent chacun le nom de leur service puis se terminent. Les serveurs HTTP, la logique métier et le traitement XML restent à implémenter. CTest est activé et aucun test n'est encore enregistré.
