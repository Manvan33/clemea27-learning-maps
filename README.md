# Cisco Live EMEA 2027 — Learning Maps

Site statique regroupant 62 learning maps dans 14 catégories, avec une page HTML et un PDF téléchargeable pour chaque parcours.

## Contenu

- `index.html` : page d’accueil et liste des learning maps.
- `assets/` : styles du site.
- `maps/` : pages HTML avec mini-calendrier, horaires, salles, speakers et descriptions repliables.
- `pdf/` : documents PDF avec descriptions complètes, sans biographies des speakers.
- `manifest.json` : inventaire des learning maps et date de l’extraction du catalogue.
- `.nojekyll` : désactive le traitement Jekyll sur GitHub Pages.

## Autonomie

Ce dépôt contient uniquement les fichiers du site statique. Il ne nécessite ni Python, ni Node.js, ni serveur applicatif et ne dépend pas de `ciscolive-explorer`.

Les pages utilisent des liens relatifs et fonctionnent aussi sous le chemin GitHub Pages d’un dépôt. Les liens vers le catalogue officiel nécessitent une connexion Internet. Les pages des maps utilisent Google Fonts pour Inter, avec une police système de remplacement si ce service est indisponible.

Le contenu est un instantané du catalogue RainFocus du 30 novembre 2026. Il ne se met pas à jour automatiquement.

## Publication sur GitHub Pages

1. Créer un dépôt GitHub destiné à héberger ce site.
2. Ajouter son URL comme remote `origin` de ce dépôt local.
3. Créer le premier commit et pousser la branche `main`.
4. Dans GitHub, ouvrir **Settings → Pages**.
5. Choisir **Deploy from a branch**, puis **main** et **/(root)**.
6. Utiliser l’URL affichée par GitHub lorsque le déploiement est terminé.

Conserver les dossiers et le fichier caché `.nojekyll` à la racine du dépôt.

## Mise à jour

Remplacer les fichiers HTML et PDF par une nouvelle version du site, mettre à jour `manifest.json`, puis committer et pousser les changements. Aucun générateur n’est inclus dans ce dépôt.

## À noter

Ce site est un complément au catalogue public, pas le site officiel d’inscription. Les sessions, horaires et salles peuvent changer. Vérifier les informations et réserver les sessions sur [ciscolive.com](https://www.ciscolive.com/emea/learn/session-catalog.html).
