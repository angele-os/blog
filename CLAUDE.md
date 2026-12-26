# CLAUDE.md — blog (angele-os/blog)

Instructions pour Claude Code. À lire au début de chaque conversation.

## Le projet

Blog statique d'Ange Bonkoski, étudiant en BUT Informatique parcours DACS
(réseaux et cybersécurité), qui cherche un stage. Deux types d'articles :

- **journal** : récits du homelab (serveur ZimaOS auto-hébergé) ;
- **writeups** : write-ups de labs de cybersécurité.

En ligne sur https://journal.ange-bonkoski.fr/ (GitHub Pages, déployé par GitHub Actions).
Langue du site : français uniquement.

## Comment on travaille

- Ange ne sait pas coder : **tu écris le code, il cherche à le comprendre.**
  Commente le code en français, simplement, en expliquant le *pourquoi*.
- **Une étape du plan par conversation**, en Plan Mode. Présente ton plan,
  attends la validation, puis code.
- À la fin de chaque étape, donne : ce qui a changé, comment le tester,
  et un message de commit au format **Conventional Commits** en français
  (ex. `feat: ajoute le gabarit d'article`).
- **Ange fait lui-même les commits et les push.** Ne lance jamais
  `git commit`, `git push` ni aucune commande qui modifie l'historique.
- Il travaille sur un **PC Windows** (PowerShell, VS Code) et parfois sur un
  **Mac**. Précise toujours où lancer une commande.

## Règles techniques (non négociables)

1. **Hugo uniquement** (édition extended). Aucune dépendance npm, pas de
   `package.json`, pas de thème téléchargé : le thème est écrit à la main
   dans `layouts/` et `assets/`.
2. **Zéro JavaScript** dans le site publié. Si une fonction semble en
   exiger, propose d'abord une solution en HTML/CSS et demande avant.
3. **Rien d'externe** : pas de CDN, pas de Google Fonts, pas d'analytics,
   pas de commentaires tiers, pas d'iframe. Polices, images et CSS sont
   servis depuis le site.
4. **CSP stricte** via `<meta http-equiv="Content-Security-Policy">` :
   `default-src 'none'; style-src 'self'; img-src 'self'; font-src 'self';
   base-uri 'none'; form-action 'none'`. Donc **aucun style en ligne**
   (`style="..."`) : la coloration du code utilise des classes CSS
   (`markup.highlight.noClasses = false`), jamais des styles en ligne.
5. **Fins de ligne LF** pour tous les fichiers (voir `.gitattributes`).
   Les scripts shell doivent tourner sous Linux (CI) et Git Bash (Windows).
6. Le site doit rester lisible et accessible : HTML sémantique, contrastes
   AA, navigation au clavier, `prefers-reduced-motion` respecté.

## Confidentialité (le plus important)

Ce dépôt est **public**. Ne mets jamais dans un fichier versionné :

- d'adresse IP privée (192.168.x.x, 10.x.x.x, 172.16-31.x.x) ni d'adresse
  Tailscale (100.64.0.0/10) ;
- d'URL de webhook (Discord ou autre), de jeton, de clé, de mot de passe ;
- de nom d'hôte interne, de nom de compte réel du serveur, de chemin
  système précis du serveur s'il n'apporte rien à l'article.

Les brouillons vivent dans `brouillons/` (ignoré par Git).
La DEX (document d'exploitation du serveur) est interne : ne jamais la
copier dans le dépôt, même en partie, sans version expurgée.
Les images ne doivent contenir aucune métadonnée EXIF.

## Structure visée

```
hugo.toml              configuration du site
content/
  journal/             articles du homelab
  writeups/            write-ups de labs
  a-propos.md
layouts/               gabarits du thème maison
assets/css/            CSS (traité par Hugo, empreinte dans le nom)
static/fonts/          Inter (variable), IBM Plex Mono (woff2, hébergées localement)
static/img/            favicon, image de partage, goutte d'encre
scripts/               garde-fous (anti-fuite, EXIF)
.github/workflows/     construction, vérifications, déploiement
```

## En-tête d'un article (front matter)

```yaml
title: "Titre de l'article"
date: 2026-10-18
summary: "Une ou deux phrases pour la liste et l'aperçu de partage."
tags: ["docker", "tailscale"]
# couverture (facultatif) :
trace: "403"           # ce que la machine a vraiment répondu, 14 caractères au maximum
ton: "menthe"          # bleu (par défaut) | brume | menthe | sable | rose | lilas
# writeups uniquement :
plateforme: "TryHackMe"
difficulte: "facile"   # facile | moyen | difficile
```

## Identité visuelle

Langage GLASSDROP, partagé avec le portfolio (ange-bonkoski.fr, verre graphite)
et net-toolkit (verre vert). Même atelier, objet différent : ici, **l'encre**.

- fond blanc `#FFFFFF`, texte `#1D1D1F`, secondaire `#6E6E73` ; en sombre,
  fond `#0B0B0D`, texte `#F5F5F7`. Modes automatiques : toutes les couleurs
  sont des variables en tête de `assets/css/main.css` ;
- seules couleurs : l'encre bleu nuit (goutte, phrase, fin de page) et les
  papiers très pâles des couvertures ;
- Inter partout (600 pour les titres, jamais 700) ; IBM Plex Mono pour le code
  et les traces ;
- une couverture = une **vraie** trace tirée de l'article (`trace`) et un papier
  (`ton`). Ne jamais inventer une trace que l'article ne contient pas ;
- le verre est réservé à ce qui se touche (barre, boutons) ;
- à éviter : petites capitales au-dessus des titres, points médians entre les
  informations, flèches dans les textes, apparitions en fondu à chaque section.

Mouvement en CSS seul, toujours sous `@supports` et `prefers-reduced-motion` :
sans lui, la page doit rester complète. Dans le texte d'un article, aucun effet :
la lecture passe avant tout.
