# Suivi financier

Application de suivi de budget en une seule page HTML, sans serveur.
Les données restent dans le navigateur de l'appareil (localStorage).

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | L'application |
| `icone-fs-180.png` | Icône d'écran d'accueil iPhone (`apple-touch-icon`) |
| `icone-fs-192.png`, `icone-fs-512.png` | Icônes de l'application web (`manifest.json`) |
| `manifest.json` | Nom, couleurs et icônes de l'application installée |
| `.nojekyll` | Demande à GitHub Pages de publier les fichiers tels quels |
| `sources/` | Dessins vectoriels de l'icône (non utilisés par la page) |

## Publication

Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.

## Sauvegarde

Paramètres → Données → « Copier JSON », à coller dans Notes. À faire avant
de supprimer l'icône de l'écran d'accueil : sur iPhone, ses données peuvent
partir avec elle.
