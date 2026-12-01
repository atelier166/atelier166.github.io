# L'Atelier 166

Site d'une page pour L'Atelier 166, atelier hebdomadaire de musique en groupe (débutants et intermédiaires) à Allonnes (49).
HTML + CSS simples, hébergé sur GitHub Pages. Le formulaire écrit dans le Google Sheet « Élèves » via Google Apps Script et envoie un mail de notification.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | La page d'accueil (contenu, formulaire, FAQ) |
| `mentions-legales.html` | Mentions légales (sans nom de société) + données personnelles |
| `style.css` | Styles (bois, crème, noir), responsive |
| `images/` | Photo d'en-tête en 800 et 1448 px |
| `logo.svg` | Logo « 166 », sert aussi d'icône d'onglet |
| `apps-script/Code.gs` | Script à coller dans le Google Sheet (pas utilisé par GitHub Pages) |
| `.nojekyll` | Dit à GitHub Pages de servir les fichiers tels quels |

## Crédits photo

- Bloc d'en-tête : photo de la salle de l'atelier (photo personnelle). Deux tailles dans `images/` : `atelier-800.jpg` et `atelier-1448.jpg` (via `srcset`, la photo source fait 1448 px de large), sans métadonnées.

## À compléter avant la mise en ligne

1. `samuel@guitarisation.fr` → le mail dédié de l'atelier (dans `index.html` et `mentions-legales.html`).
2. `URL_APPS_SCRIPT` dans `index.html` (étape 1 ci-dessous).

## Étape 1 : formulaire relié (fait le 2026-12-01)

- Google Sheet **« Élèves »** (compte laguitarisation@gmail.com), onglet « Atelier 166 » créé automatiquement :
  https://docs.google.com/spreadsheets/d/1snWJlo0vnNSY3YUV6SCH1JHjIEfsNZozZpQ0y88txHk/edit
- Projet Apps Script autonome **« Atelier 166 · Inscriptions »** (même compte), code = `apps-script/Code.gs`.
  Déployé en application Web (exécuter en tant que : moi ; accès : tout le monde).
- Notification : mail à samuel@guitarisation.fr, envoyé depuis l'alias samuel@guitarisation.fr.
- Si le script est modifié : coller le nouveau code, puis **Déployer > Gérer les déploiements > Modifier > Nouvelle version** (l'URL `/exec` reste la même).

## Étape 2 : en ligne (fait le 2026-11-26)

- Dépôt : `atelier166/atelier166.github.io` (organisation GitHub gratuite « atelier166 », propriétaire samFTN).
- GitHub Pages : branche `main`, dossier racine.
- Adresse : **https://atelier166.github.io/**
- Chaque `git push` met le site à jour en 1 à 2 minutes.

## Plus tard : brancher un nom de domaine

1. Acheter le domaine (ex. chez OVH).
2. GitHub : **Settings > Pages > Custom domain**, saisir le domaine (ex. `atelier166.fr`). GitHub crée un fichier `CNAME` dans le dépôt.
3. Chez le registrar, zone DNS :
   - domaine nu : 4 enregistrements **A** vers `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www` : un **CNAME** vers `atelier166.github.io.`
4. Une fois le certificat prêt, cocher **Enforce HTTPS**.

Tous les liens du site sont relatifs : rien d'autre à changer.
