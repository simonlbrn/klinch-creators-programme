# Programme Klinch Creators

Site statique (HTML + images), sans build. Prêt pour Vercel.

## Mettre en ligne

### Option A : Vercel CLI (le plus rapide)

1. Installe Node.js si besoin : https://nodejs.org
2. Dans ce dossier, lance :

   ```bash
   npx vercel
   ```

   Connecte-toi quand c'est demandé, accepte les réglages par défaut
   (pas de framework, pas de commande de build, dossier `./`).
3. Pour passer en production :

   ```bash
   npx vercel --prod
   ```

### Option B : GitHub + Vercel (mises à jour automatiques)

1. Crée un dépôt GitHub et pousse ce dossier dedans.
2. Sur https://vercel.com/new, importe le dépôt.
   Framework Preset : « Other ». Pas de commande de build.
3. Chaque `git push` met le site à jour.

## Brancher un domaine Klinch

Vercel → ton projet → Settings → Domains → ajoute par ex. `creators.klinch.app`,
puis crée chez ton registrar l'enregistrement DNS indiqué par Vercel.

## Après la mise en ligne

L'aperçu du lien pointe sur https://klinch-creators-programme.vercel.app/og-v2.png. Si tu changes de domaine, mets à jour `og:url` et `og:image` dans `index.html`.
par ex. `content="https://creators.klinch.app/og.png"` : WhatsApp et Instagram
ont besoin d'une adresse complète pour afficher l'aperçu du lien.

## Contenu du dossier

- `index.html` : la page
- `img/` : captures d'écran des tutos
- `safe-zone-klinch.png` : le calque à télécharger (fond transparent)
- `logo.png`, `favicon.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` : logo et icônes
- `og.png` : image d'aperçu quand on partage le lien
- `manifest.webmanifest` : ajout à l'écran d'accueil du téléphone
- `vercel.json` : config Vercel (cache des images, téléchargement direct du calque)
