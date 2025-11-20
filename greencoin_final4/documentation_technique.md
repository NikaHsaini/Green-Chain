# Documentation Technique - Site Green Coin by MyCryptoBank

## Vue d'ensemble

Ce document fournit une documentation technique complète pour le site Green Coin by MyCryptoBank. Le site a été développé en HTML/CSS/JavaScript vanilla pour le frontend, avec un backend Python Flask pour l'API et le serveur web.

## Structure du projet

```
greencoin-vanilla/
├── css/
│   ├── styles.css          # Styles originaux de Green Coin
│   └── styles-mycb.css     # Styles adaptés à l'identité MyCryptoBank
├── js/
│   ├── main.js             # Fonctionnalités principales et interactivité
│   ├── visual-effects.js   # Effets visuels avancés et animations
│   └── particles.min.js    # Bibliothèque pour les effets de particules
├── images/
│   └── icons/              # Icônes SVG pour les différentes sections
├── index.html              # Version originale du site Green Coin
├── index-mycb.html         # Version intégrée à MyCryptoBank
├── standalone.html         # Version autonome sans dépendances serveur
├── main.py                 # Backend Python avec API RESTful
├── requirements.txt        # Dépendances Python pour le backend
└── documentation_technique.md  # Ce document
```

## Versions disponibles

Le projet propose trois versions du site Green Coin :

1. **Version originale** (index.html) : Site Green Coin standard
2. **Version MyCryptoBank** (index-mycb.html) : Site Green Coin intégré à l'identité MyCryptoBank
3. **Version autonome** (standalone.html) : Version simplifiée avec tous les styles et scripts intégrés dans un seul fichier HTML

## Technologies utilisées

### Frontend
- **HTML5** : Structure sémantique et accessible
- **CSS3** : Styles avancés avec variables CSS, animations, et effets visuels
- **JavaScript ES6+** : Interactivité, animations et effets visuels
- **Responsive Design** : Adaptation à tous les appareils (mobile, tablette, desktop)
- **Optimisation des performances** : Chargement progressif, animations optimisées

### Backend
- **Python 3.x** : Langage de programmation principal
- **Flask** : Framework web léger pour l'API RESTful
- **Flask-CORS** : Gestion des requêtes cross-origin
- **API RESTful** : Endpoints pour les fonctionnalités du site
- **Simulation de base de données** : Pour démonstration (à remplacer par une vraie BDD en production)

## Fonctionnalités principales

### 1. Animation de chargement

Le site commence par une animation de chargement avec :
- Logo MyCryptoBank et Green Coin animé
- Barre de progression avec pourcentage
- Transition fluide vers le contenu principal

### 2. Effets de particules

Un arrière-plan dynamique avec des particules interactives :
- Particules de différentes couleurs (vert, rose, bleu)
- Connexions entre particules proches
- Optimisation pour les appareils mobiles

### 3. Navigation et header

- Navigation responsive avec menu hamburger sur mobile
- Effet de scroll sur le header (changement de transparence)
- Mise en évidence de la section active lors du défilement

### 4. Effets visuels avancés

- Effet de glitch sur les titres principaux
- Effets néon sur les statistiques et valeurs
- Effet 3D au survol des cartes
- Parallaxe sur certains éléments

### 5. Calculateur de staking

Calculateur interactif permettant aux utilisateurs de :
- Ajuster le montant de GRC à staker
- Définir la période de staking
- Visualiser les récompenses estimées

### 6. API Backend

Le backend fournit plusieurs endpoints API :
- `/api/stats` : Statistiques globales du projet
- `/api/projects` : Informations sur tous les projets MyCryptoBank
- `/api/wallet/balance` : Solde d'un wallet
- `/api/staking/info` : Informations de staking pour un wallet
- `/api/calculator/rewards` : Calcul des récompenses de staking
- `/api/eco/impact` : Données d'impact écologique
- `/api/language/<lang>` : Packs de langue pour l'internationalisation

## Identité visuelle

### Palette de couleurs

```css
/* Palette principale */
--black: #050505;
--white: #ffffff;

/* Verts (Green Coin) */
--green-light: #8AFF8A;
--green: #4CAF50;
--green-dark: #2E7D32;

/* Roses (Green Coin) */
--pink-light: #FF69B4;
--pink: #FF1493;
--pink-dark: #C71585;

/* Bleus (MyCryptoBank) */
--mycb-blue: #1E88E5;
--mycb-blue-dark: #0D47A1;
--mycb-blue-light: #64B5F6;
```

### Typographie

- **Titres** : Orbitron (font-weight: 400-900)
- **Corps de texte** : Rajdhani (font-weight: 300-700)

## Responsive Design

Le site s'adapte à différentes tailles d'écran :

### Desktop (> 992px)
- Affichage complet de toutes les fonctionnalités
- Animations et effets visuels maximaux

### Tablette (768px - 992px)
- Réorganisation des sections en colonnes
- Adaptation des grilles à 2 colonnes
- Réduction du nombre de particules

### Mobile (< 768px)
- Menu hamburger pour la navigation
- Empilage vertical des éléments
- Simplification des animations
- Réduction significative du nombre de particules

## Performance et optimisation

### Optimisations JavaScript
- Utilisation de requestAnimationFrame pour les animations
- Nettoyage des ressources lors de la fermeture de la page
- Adaptation du nombre de particules selon la taille de l'écran

### Optimisations CSS
- Utilisation de variables CSS pour la cohérence
- Transitions et animations optimisées
- Media queries pour le responsive design

### Optimisations Backend
- Mise en cache des réponses API fréquemment demandées
- Gestion des erreurs robuste
- Validation des entrées utilisateur

## Guide d'installation et déploiement

### Prérequis
- Python 3.6+
- Navigateur web moderne (Chrome, Firefox, Safari, Edge)

### Installation

1. **Cloner ou télécharger le projet**

2. **Installer les dépendances Python**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configurer les variables d'environnement** (optionnel)
   ```bash
   export SUMSUB_APP_TOKEN=your_token
   export SUMSUB_SECRET_KEY=your_secret
   ```

### Déploiement

#### Déploiement local
1. **Lancer le serveur backend**
   ```bash
   python main.py --port 5001
   ```

2. **Accéder au site**
   Ouvrir un navigateur et aller à `http://localhost:5001`

#### Déploiement en production
1. **Utiliser un serveur WSGI comme Gunicorn**
   ```bash
   gunicorn -w 4 -b 0.0.0.0:5001 main:app
   ```

2. **Configurer un proxy inverse (Nginx, Apache)**
   Pour la sécurité et les performances

## Personnalisation

### Modification des couleurs
Éditer les variables CSS dans `styles-mycb.css` :

```css
:root {
  --green: #votre-couleur;
  --pink: #votre-couleur;
  --mycb-blue: #votre-couleur;
}
```

### Modification du contenu
Éditer directement les fichiers HTML pour mettre à jour le contenu textuel.

### Modification des endpoints API
Éditer le fichier `main.py` pour ajouter ou modifier les endpoints API.

## Compatibilité navigateurs

Le site a été testé et est compatible avec :
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Opera 76+

## Problèmes connus et solutions

### Problème : Animations lentes sur appareils à faible puissance
**Solution** : Le site réduit automatiquement le nombre de particules et la complexité des animations sur les appareils mobiles ou à faible puissance.

### Problème : Effets visuels non supportés sur navigateurs anciens
**Solution** : Des fallbacks CSS sont fournis pour garantir une expérience utilisateur acceptable même sans les effets avancés.

### Problème : Conflit de port sur macOS
**Solution** : Le port par défaut est 5001 pour éviter les conflits avec AirPlay (port 5000). Vous pouvez spécifier un autre port avec l'option `--port`.

## Évolutions futures

- Intégration Web3 complète pour la connexion de wallet
- Fonctionnalité de staking réelle avec smart contracts
- Version multilingue (EN, ES, DE, etc.)
- Mode sombre/clair
- PWA (Progressive Web App) pour installation sur appareils mobiles
- Base de données réelle (MongoDB, PostgreSQL)
- Système d'authentification complet

## API Reference

### GET /api/stats
Retourne les statistiques globales du projet Green Coin.

**Réponse**
```json
{
  "staking": {
    "total_staked": 5000000,
    "total_rewards_distributed": 120000,
    "apy_current": 12.0,
    "stakers_count": 1250
  },
  "eco": {
    "carbon_reduction": 95,
    "renewable_energy": 100,
    "energy_efficiency": 87,
    "mining_farms": 30
  },
  "timestamp": "2025-05-29T21:34:51.123456"
}
```

### POST /api/calculator/rewards
Calcule les récompenses de staking estimées.

**Requête**
```json
{
  "amount": 10000,
  "period": 12
}
```

**Réponse**
```json
{
  "amount": 10000,
  "period": 12,
  "monthly_reward": 100.0,
  "total_reward": 1200.0,
  "apy": 12.0
}
```

### GET /api/language/{lang}
Retourne les traductions pour une langue spécifique.

**Paramètres**
- `lang` : Code de langue (fr, en)

**Réponse**
```json
{
  "language": "fr",
  "translations": {
    "home": "Accueil",
    "about": "À propos",
    "ecosystem": "Écosystème",
    "staking": "Staking",
    "projects": "Projets",
    "connect_wallet": "Connecter Wallet",
    "buy_tokens": "Acheter des tokens",
    "explore_whitepaper": "Explorer le whitepaper"
  },
  "timestamp": "2025-05-29T21:34:51.123456"
}
```

## Conclusion

Le site Green Coin by MyCryptoBank offre une expérience utilisateur immersive et professionnelle, avec une attention particulière portée au design, à l'accessibilité et aux performances. La structure modulaire du projet permet une maintenance facile et des évolutions futures. Le backend Python fournit une API RESTful complète pour toutes les fonctionnalités nécessaires.

---

© 2025 MyCryptoBank - Green Coin
