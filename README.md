# L’envers du réseau — portfolio de Soulaym A

Portfolio statique en français avec trois études de cas : SAÉ 501, AXIOM et l’évolution du homelab vers une architecture multi-VPS. L’interface, les schémas et les animations tournent dans le navigateur, sans compilation ni dépendance npm.

## Prévisualiser sur ta machine

Depuis le dossier extrait, lance :

```sh
python -m http.server 8000
```

Ouvre [http://localhost:8000](http://localhost:8000). Les modules JavaScript sont servis par HTTP. La séquence `setup website` se lance à la première visite sur chaque domaine, avec un bouton pour la passer. Pour rejouer l’assemblage 3D de l’interface, ajoute `?intro=1` à l’adresse. Les pages et sous-onglets s’animent quand tu changes de section. Le bouton de pause permet de désactiver les animations.

## Publier sur GitHub Pages

1. Crée un dépôt GitHub vide, par exemple `portfolio`, puis extrais le ZIP. `index.html`, `.nojekyll` et les autres fichiers doivent être à la racine du dépôt.
2. Envoie les fichiers sur la branche `main`. Tu peux passer par l’interface GitHub (**Add file → Upload files**) en veillant à inclure `.nojekyll`, ou utiliser le terminal depuis le dossier extrait :

   ```sh
   git init -b main
   git add .
   git commit -m "Publier le portfolio"
   git remote add origin https://github.com/TON-COMPTE/portfolio.git
   git push -u origin main
   ```

3. Sur GitHub, ouvre **Settings → Pages**, sélectionne **Deploy from a branch**, puis **main** et **/(root)**. Clique sur **Save**. L’adresse publiée apparaît dans ces mêmes paramètres. Pour un dépôt `portfolio`, elle prend normalement la forme `https://TON-COMPTE.github.io/portfolio/`.

[Documentation GitHub Pages](https://docs.github.com/fr/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Modifier le site

- `index.html` contient les modèles de pages, le profil et les textes des projets.
- `main.js` gère les routes et les onglets. Les fichiers `boot.*`, `comparison.*`, `topology.*`, `infrastructure.*` et `cursor.*` gèrent les interactions correspondantes.
- Les médias et polices sont servis avec le site. Les notices fournies pour les polices et icônes figurent à la racine.

L’archive contient les fichiers publics du portfolio. Les documents de travail (CV, énoncés, fichiers de laboratoire) et les réglages du site ChatGPT sont conservés à part.
