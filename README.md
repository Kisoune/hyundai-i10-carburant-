# Hyundai i10 Carburant — GitHub Pages

Mini web app iPhone-first pour suivre l'autonomie, les pleins, la consommation réelle et le coût au kilomètre de votre Hyundai i10 2008.

## Mise en ligne avec GitHub Pages

### Option simple via l'interface GitHub

1. Créez un nouveau dépôt GitHub public, par exemple `hyundai-i10-carburant`.
2. Téléversez tous les fichiers de ce dossier à la racine du dépôt :
   - `index.html`
   - `site.webmanifest`
   - le dossier `assets/`
3. Ouvrez le dépôt sur GitHub.
4. Allez dans **Settings** > **Pages**.
5. Dans **Build and deployment** :
   - **Source** = `Deploy from a branch`
   - **Branch** = `main`
   - **Folder** = `/ (root)`
6. Enregistrez.
7. Attendez 1 à 5 minutes que le site soit publié.
8. Votre URL sera généralement :
   - `https://VOTRE-UTILISATEUR.github.io/NOM-DU-DEPOT/`

## Mise en ligne en ligne de commande Git

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/VOTRE-UTILISATEUR/hyundai-i10-carburant.git
git push -u origin main
```

Ensuite activez GitHub Pages dans **Settings > Pages** avec `main` et `/ (root)`.

## Installation sur iPhone

1. Ouvrez l'URL GitHub Pages dans **Safari**.
2. Touchez **Partager**.
3. Choisissez **Ajouter à l'écran d'accueil**.
4. Activez **Ouvrir comme app web** si l'option apparaît.
5. Validez.

## Notes utiles

- Les données sont stockées localement sur l'iPhone dans Safari / Web App.
- Si vous videz les données du navigateur, l'historique peut être effacé.
- Si vous renommez le dépôt GitHub, l'URL changera.
- Le fichier principal doit rester `index.html` à la racine pour un déploiement simple sur GitHub Pages.
