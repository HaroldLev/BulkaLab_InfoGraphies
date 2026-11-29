# Infographies de Harold

Galerie des infographies générées avec Vibe. Ouvrez `index.html` (ou activez GitHub Pages : Settings → Pages → Deploy from branch → main / root) pour parcourir les fiches en mode pagination : une fiche par page, flèches gauche/droite.

## Ajouter une fiche

1. Déposez le fichier HTML de la fiche dans `fiches/`.
2. Ajoutez une entrée dans `fiches/fiches.json` :

```json
{
  "id": "mon-infographie",
  "file": "fiches/mon-infographie.html",
  "icon": "🎣",
  "title": "Titre de la fiche",
  "date": "2026-11-29",
  "tags": ["WoW", "Pêche"]
}
```
