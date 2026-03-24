# Azur — Intelligence Humanisée

Application web progressive (PWA) pour humaniser, détecter et écrire du texte authentiquement humain.

## Fonctionnalités

- **Humaniser** : Transforme un texte généré par IA en écriture indétectable par les détecteurs
- **Détecter** : Analyse le taux humain / IA / mixte d'un texte (comme GPTZero)
- **Écrire humain** : Génère directement du contenu avec une vraie voix humaine

## Déploiement sur Netlify + GitHub

### 1. Créer un repository GitHub
1. Aller sur [github.com](https://github.com) → **New repository**
2. Nommer le repo `azur` (ou autre)
3. Laisser public ou privé selon votre préférence
4. **Ne pas** cocher "Initialize repository"

### 2. Pousser le code
```bash
cd azur
git init
git add .
git commit -m "Initial commit - Azur app"
git branch -M main
git remote add origin https://github.com/VOTRE_USERNAME/azur.git
git push -u origin main
```

### 3. Déployer sur Netlify
1. Aller sur [netlify.com](https://netlify.com) → **Add new site** → **Import an existing project**
2. Choisir **GitHub** → sélectionner le repo `azur`
3. Paramètres :
   - **Build command** : (laisser vide)
   - **Publish directory** : `.`
4. Cliquer **Deploy site**

### 4. Ajouter à l'écran d'accueil (iPhone/iPad)
1. Ouvrir l'URL Netlify dans **Safari**
2. Appuyer sur l'icône de partage (carré avec flèche)
3. Choisir **Sur l'écran d'accueil**
4. Nommer l'app **Azur** → Ajouter

L'app se lance alors en plein écran, comme une vraie app native.

## Utilisation

À la première ouverture, entrez votre clé API Anthropic (format `sk-ant-api03-...`).
La clé est sauvegardée localement dans votre appareil.

Obtenez votre clé sur [console.anthropic.com](https://console.anthropic.com).
