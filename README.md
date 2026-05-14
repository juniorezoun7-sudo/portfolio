# Portfolio Junior EZOUN

Site statique prêt à être publié.

## Déploiement sur GitHub Pages

1. Crée un dépôt GitHub vide.
2. Ajoute le dépôt distant :
   ```bash
   git remote add origin https://github.com/TON_UTILISATEUR/NOM_DU_REPO.git
   ```
3. Pousse vers GitHub :
   ```bash
   git branch -M main
   git push -u origin main
   ```
4. Active GitHub Pages dans les paramètres du dépôt (Settings > Pages).

Le workflow `.github/workflows/deploy-pages.yml` déploiera automatiquement le site après chaque push sur `main`.

## Déploiement alternatif

- **Netlify** : glisse le dossier `portfolio` dans Netlify ou connecte ton dépôt GitHub.
- **Vercel** : connecte ton dépôt GitHub et choisis le projet.

## Fichiers importants

- `index.html` — page d'accueil
- `CV_Junior_Ezoun.pdf` — CV téléchargeable
- `.github/workflows/deploy-pages.yml` — action de déploiement GitHub Pages
