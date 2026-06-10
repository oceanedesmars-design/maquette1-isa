# Isabelle Broise — Maquettes de site

Deux propositions de design pour le site d'Isabelle Broise, artiste peintre.

## Aperçu en ligne (GitHub Pages)

| Style | URL |
|-------|-----|
| Style 1 — Noir & Or luxe | `https://[votre-compte].github.io/[repo]/style1-noir-or.html` |
| Style 6 — Organique & doux | `https://[votre-compte].github.io/[repo]/style6-organique.html` |

## Déploiement GitHub Pages

1. Créer un repo GitHub (ex: `isabelle-broise-maquettes`)
2. Uploader les deux fichiers `.html`
3. Dans **Settings → Pages** → Source : `Deploy from a branch` → `main` → `/ (root)`
4. Le site est en ligne en ~1 minute

## Fichiers

- `style1-noir-or.html` — Fond noir, typographie dorée sérifée, ambiance galerie haut de gamme
- `style6-organique.html` — Tons lin et terracotta, formes rondes, ambiance chaleureuse

## Contenu à remplacer

Les œuvres sont représentées par des aplats de couleur. Pour intégrer les vraies images :

```html
<!-- Remplacer les div .work-fill par : -->
<img src="chemin/vers/oeuvre.jpg" alt="Titre de l'œuvre" style="width:100%;height:100%;object-fit:cover;">
```

---
*Maquettes réalisées par Claude (Anthropic) — Juin 2026*
