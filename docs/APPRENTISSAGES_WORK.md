# Apprentissages & Skills — partie WORK (Le Chat)

> Ce fichier centralise les skills et apprentissages créés dans la partie **WORK** de Le Chat, appliqués au projet d'infographies.

## Skills

| # | Nom du skill | Ce qu'il apporte au projet infographie | Statut |
|---|--------------|----------------------------------------|--------|
| 1 | Aucun skill Vibe spécifique requis | Le workflow natif (recherche web + HTML/SVG + GitHub App) suffit pour produire et publier une infographie de A à Z | 🟢 validé |

## Apprentissages clés

Retours d'expérience de la production « Le métier de forgeron — WoW Forever » (`infographies/forgeron-wow-forever.html`, publiée dans la galerie `fiches/`) :

- **L'accroche chiffrée en en-tête fait la différence** : « ≈ 440 recettes au catalogue » donne immédiatement l'échelle du sujet. Toujours chiffrer le titre si possible.
- **Une palette thématique sombre fonctionne bien** : fond « charbon » + 2 accents (braise/or) lisibles et mémorables, ici le thème forge.
- **5 blocs numérotés, 1 idée par bloc, lecture en Z** : progression → spécialisations → légendaires → quotidien → chiffres clés. Ne pas dépasser 7 blocs.
- **Varier les formes de données** : jauge de progression, barres horizontales comparées, arbre de décision, cartes chiffres clés. Un seul type de visuel par infographie fatigue.
- **Croiser plusieurs sources et afficher les écarts** : les guides donnent des estimations différentes (364 vs 534 crafts pour monter 1→300) → afficher une fourchette plutôt qu'un chiffre faux.
- **Toujours un bloc « Sources » datées en pied de page** : nom des sites + date de consultation + avertissement que ce sont des estimations communautaires.
- **Format HTML/SVG autonome en `viewBox` fixe (1400 px de large)** : s'intègre directement en iframe dans la galerie GitHub Pages sans retouche.
- **Prévisualisation locale** : sans Python/Node dispo, un mini-serveur `System.Net.HttpListener` en PowerShell suffit pour ouvrir le fichier en HTTP dans le navigateur.

## Règles retenues pour les infographies

1. Accroche chiffrée obligatoire en en-tête (haut-droite), compétence/unité précisée.
2. Palette limitée : 1 fond sombre thématique + 2 couleurs d'accent max + neutres.
3. Maximum 5–7 blocs numérotés, un seul point focal par bloc, ordre de lecture en Z.
4. Toute donnée chiffrée sourcée et datée en pied de page (source + date + unité) — **Wowhead en première source pour tout sujet WoW / WoW Forever** (`wowhead.com/forever/`), guides communautaires en complément.
5. Infographies WoW : **liens cliquables vers Wowhead** (objets, recettes, guides de spécialisation) + **icônes officielles** servies par le CDN Wowhead (`static.wowhead.com/images/wow/icons/large/...`), archivées localement dans `assets/wowhead/`.
6. Livrable = HTML/SVG autonome, publiable tel quel dans `fiches/` + entrée dans `fiches/fiches.json` (id, file, icon, title, subtitle, date, tags).

## Outils privilégiés

- `connector_web_search` (web_search + open_url sur raw.githubusercontent.com) pour sourcer et lire les dépôts distants.
- Édition de fichiers locaux + `connector_github_app.push_files` pour publier en un commit sur `main` (GitHub Pages).
- Serveur HTTP local PowerShell (`HttpListener`) pour la prévisualisation navigateur.
- `browser.open` pour vérifier le rendu dans le panneau navigateur.
