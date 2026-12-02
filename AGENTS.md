# AGENTS.md — Projet Infographies (BulkaLab)

## De quoi parle ce projet

Ce dossier est le projet **« Infographies »** du labo BulkaLab. On y conçoit,
produit et documente des **infographies** : des visuels qui rendent des données
complexes lisibles en un coup d'œil (HTML/SVG pour le web, exports PNG/PDF).

- Dépôt GitHub associé : `HaroldLev/BulkaLab_InfoGraphies`
  (https://github.com/HaroldLev/BulkaLab_InfoGraphies)
- Les skills et apprentissages créés dans la partie **WORK** de Le Chat y sont
  centralisés dans `docs/APPRENTISSAGES_WORK.md`.

## Objectif

Avoir un endroit unique pour :
1. La **méthode** de création d'une infographie (`docs/METHODOLOGIE.md`)
2. Les **apprentissages et skills** issus de la partie WORK (`docs/APPRENTISSAGES_WORK.md`)
3. Les **sources de données** et inspirations (`docs/SOURCES.md`)
4. Les **infographies produites** (`infographies/`)

## Règles de travail dans ce projet

- Toute infographie produite doit être **sourcée** (source + date + unité, voir
  `docs/SOURCES.md`).
- **Sourcing WoW / WoW Forever : la référence principale est Wowhead**
  (`https://www.wowhead.com/forever/...` pour WoW Forever, `/classic/` pour Classic).
  Les guides communautaires (judgehype, mamytwink, etc.) viennent en complément.
  Citer Wowhead en premier dans les sources de l'infographie.
- Pour les infographies WoW : intégrer des **liens cliquables vers Wowhead**
  (objets, recettes, guides) et des **images officielles** récupérées sur le CDN
  Wowhead (`static.wowhead.com/images/wow/icons/large/...`), archivées dans
  `assets/wowhead/`.
- Suivre la méthode en 5 étapes : cadrer → sourcer → structurer → designer → vérifier.
- Le français est la langue de travail par défaut ; garder les termes anglais
  techniques (ex : dataviz) tels quels.
- Ne pas toucher aux autres dossiers du BulkaLab (`01_Porte_chat`, `02_Olympiade`,
  `03_milo`, `04_Projet_lego_Ariane`).

## Structure

```
05_Infographies/
├── AGENTS.md                  ← ce fichier (contexte du projet)
├── README.md                  ← vue d'ensemble
├── docs/
│   ├── METHODOLOGIE.md
│   ├── APPRENTISSAGES_WORK.md
│   └── SOURCES.md
├── infographies/              ← productions (à créer au fil de l'eau)
└── assets/                    ← visuels, icônes, polices
```
