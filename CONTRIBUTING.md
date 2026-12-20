# Contribuer à GitHub Desk

Merci de votre intérêt. Ce document explique comment proposer un changement
sans casser les builds Windows, macOS et Linux.

## Avant de commencer

- Pour un bug, ouvrez une issue avec le modèle **Rapport de bug**.
- Pour une idée, utilisez le modèle **Demande de fonctionnalité**.
- Pour une faille de sécurité, ne créez pas d'issue publique : suivez
  [SECURITY.md](SECURITY.md).
- Pour un changement important (nouvelle fonction, refonte), ouvrez d'abord
  une issue afin de discuter de l'approche.

## Installation de développement

```sh
git clone https://github.com/BEGY02300/GitHub-Desk.git
cd GitHub-Desk
python -m venv .venv
# Windows : .venv\Scripts\activate
# macOS / Linux : source .venv/bin/activate
python -m pip install -r requirements.txt
```

GitHub CLI (`gh`) doit être installé et authentifié une première fois avec
`gh auth login`. Sous Linux, installez aussi GTK 3 et WebKit2GTK 4.1 (voir le
[README](README.md#dépendances-linux-par-distribution)).

## Lancer l'application

```sh
python 1.py
```

## Tests

La suite utilise `unittest` et ne nécessite aucune dépendance supplémentaire :

```sh
python -m unittest discover -s tests -v
```

Tout changement de comportement doit être accompagné d'un test dans `tests/`.
Les tests doivent passer sur Windows, macOS et Linux ; ne supposez jamais un
chemin ou un séparateur spécifique à un système (utilisez `platform_paths.py`).

## Style

- Python : PEP 8, noms explicites, pas de dépendance nouvelle sans nécessité.
- Interface et documentation en français, ton direct et tutoiement cohérent
  avec l'application.
- Ne modifiez pas les fichiers générés (`__pycache__/`, `dist/`, `build/`).
- Ne commitez jamais de jeton, de clé, de fichier de configuration `gh` ou de
  donnée personnelle.

## Modèle de workflow Git

Le projet suit **GitHub Flow** : `main` reste stable et déployable, et chaque
changement passe par une branche temporaire puis une pull request.

| Workflow | Principe | Quand l'utiliser |
|---|---|---|
| **Linear** | Tout se fait sur `main`. | Projets personnels ou prototypes (1 à 2 développeurs) ; risqué dès qu'une équipe s'agrandit. |
| **GitHub Flow** | Une branche temporaire par fonctionnalité, PR obligatoire avant fusion dans `main`, puis déploiement. | Choix optimal pour la majorité des projets, équipes de 2 à 15 développeurs, applications web ou SaaS. |
| **GitFlow** | Branches permanentes `develop`, `release`, `hotfix`. | Projets à cycles de release longs (trimestres) et grandes équipes (+20 développeurs) ; complexité significative. |
| **Forking** | Chaque contributeur travaille sur son fork. | Projets open source acceptant des contributions externes sans droit d'écriture direct. |

Pour ce dépôt : GitHub Flow pour les mainteneurs, et un fork pour toute
contribution externe qui n'a pas les droits d'écriture.

## Branche et commits

- Partez toujours de `main` et travaillez sur une branche dédiée :
  `feat/...`, `fix/...`, `docs/...`, `chore/...` ou `test/...`.
- Un commit = un changement cohérent. Les messages suivent le style
  `type: description courte` (`feat:`, `fix:`, `docs:`, `test:`, `ci:`,
  `chore:`).
- Ne poussez jamais directement sur `main`.

## Pull request

1. Vérifiez que les tests passent.
2. Décrivez ce que la PR change et pourquoi.
3. Listez les vérifications faites (Windows, macOS, Linux si possible).
4. Remplissez le modèle de PR prévu à cet effet.

Une PR peut être refusée si elle change l'interface sans discussion préalable,
ajoute une dépendance lourde ou ne contient pas de test.

## Documentation

Le site de présentation se trouve dans `docs/` et est publié sur
https://github-desk.pages.dev/. Les changements visibles doivent être
répercutés dans le [CHANGELOG](CHANGELOG.md) et, si nécessaire, dans
[docs/roadmap.md](docs/roadmap.md).

## Licence

En proposant une contribution, vous acceptez qu'elle soit distribuée sous la
licence MIT du projet (voir [LICENSE](LICENSE)).
