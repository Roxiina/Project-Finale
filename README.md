# Projet final - Data Scientist & Développeur d'application en IA (RNCP 37827)

Projet personnel **GameScope** : comprendre, à partir de données réelles, ce qui fait le succès d'un jeu sur Steam.

## Dépôts

- **Projet 1 - données (E1)** : https://github.com/Roxiina/Gamescope
- **Projet 2 - intelligence artificielle (E2)** : https://github.com/Roxiina/Gamescope-IA

## Détail par bloc

Chaque bloc de compétences a son propre dépôt, qui contient son code, sa documentation et son rapport professionnel.

| Bloc | Dépôt | Contenu | Rapport |
|---|---|---|---|
| E1 (C1 à C5) | [Roxiina/Gamescope](https://github.com/Roxiina/Gamescope) | Collecte de 6 sources, nettoyage, base PostgreSQL conforme au RGPD, API REST | [PDF](Docs/Rapport%20E1%20-%20GameScope.pdf) · [Word](Docs/Rapport%20E1%20-%20GameScope.docx) |
| E2 (C6 à C8) | [Roxiina/Gamescope-IA](https://github.com/Roxiina/Gamescope-IA) | Veille, benchmark de 11 services d'IA, intégration de Claude Haiku 5.5 | [PDF](Docs/Rapport%20E2%20-%20GameScope.pdf) · [Word](Docs/Rapport%20E2%20-%20GameScope.docx) |

Le dossier [Docs](Docs) regroupe les rapports professionnels et les modèles de rapport fournis par Simplon.

## Installation locale

Le bloc E2 lit les données produites par le bloc E1 : il faut cloner les deux dépôts côte à côte.

```bash
git clone https://github.com/Roxiina/Gamescope.git Project-1-gamescope
git clone https://github.com/Roxiina/Gamescope-IA.git Project-2-gamescope-ia
```
