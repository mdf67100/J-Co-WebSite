# J-Co Events - Site Web Événementiel

Site web professionnel pour une entreprise d'événementiel spécialisée en régie générale, gestion son et scénographie.

## 🎯 Caractéristiques

### Services Proposés
- **Régie Générale** : Coordination technique complète des événements
- **Gestion Son** : Solutions audio professionnelles avec matériel haut de gamme
- **Scénographie** : Conception et réalisation de décors sur mesure

### Sections du Site
1. **Accueil** : Hero section avec présentation de l'entreprise
2. **Services** : Détail des trois services principaux
3. **Expertise** : Types d'événements gérés (concerts, corporate, spectacles, etc.)
4. **Statistiques** : Chiffres clés avec animations
5. **Réalisations** : Portfolio des événements marquants
6. **Équipements** : Liste du matériel professionnel disponible
7. **Processus** : Étapes de réalisation d'un événement
8. **Contact** : Formulaire de contact et informations

## 🎨 Design

### Palette de Couleurs
- **Primaire** : Orange (#ff6b35) - Énergie et créativité
- **Secondaire** : Bleu foncé (#004e89) - Professionnalisme
- **Accent** : Orange doré (#f7931e) - Dynamisme
- **Fond** : Tons sombres pour un look moderne et élégant

### Fonctionnalités
- Design responsive (mobile, tablette, desktop)
- Animations au scroll
- Navigation fixe avec effet de transparence
- Compteurs animés pour les statistiques
- Formulaire de contact avec validation
- Effets hover sur les cartes
- Menu hamburger pour mobile

## 🚀 Utilisation

### Ouverture du Site
1. Ouvrez le fichier `index.html` dans votre navigateur
2. Ou utilisez un serveur local pour un meilleur rendu

### Serveur Local (Recommandé)
```bash
# Avec Python 3
python -m http.server 8000

# Avec Node.js (http-server)
npx http-server

# Avec PHP
php -S localhost:8000
```

Puis ouvrez : `http://localhost:8000`

## 📁 Structure des Fichiers

```
event-management-website/
├── index.html          # Page principale
├── css/
│   └── styles.css      # Styles CSS
├── js/
│   └── script.js       # JavaScript interactif
├── images/             # Dossier pour les images (à ajouter)
└── README.md           # Ce fichier
```

## 🔧 Personnalisation

### Modifier les Informations de Contact
Dans `index.html`, section `#contact` :
- Email : `contact@jco-events.fr`
- Téléphone : `+33 6 12 34 56 78`
- Localisation : `Paris & Île-de-France`

### Ajouter des Images
1. Placez vos images dans le dossier `images/`
2. Remplacez les placeholders dans `index.html` :
```html
<!-- Remplacer -->
<div class="image-placeholder">
    <i class="fas fa-image"></i>
</div>

<!-- Par -->
<img src="images/votre-image.jpg" alt="Description">
```

### Modifier les Couleurs
Dans `css/styles.css`, section `:root` :
```css
:root {
    --primary-color: #ff6b35;    /* Couleur principale */
    --secondary-color: #004e89;  /* Couleur secondaire */
    --accent-color: #f7931e;     /* Couleur d'accent */
}
```

### Connecter le Formulaire
Dans `js/script.js`, remplacez la simulation par un vrai appel API :
```javascript
// Ligne 180 environ
const response = await fetch('/api/contact', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: JSON.stringify(formData)
});
```

## 📱 Responsive Design

Le site est optimisé pour :
- **Desktop** : > 968px
- **Tablette** : 768px - 968px
- **Mobile** : < 768px

## ⚡ Performance

### Optimisations Incluses
- Animations CSS optimisées
- Lazy loading prêt pour les images
- Debounce sur les événements scroll
- Intersection Observer pour les animations
- Code JavaScript modulaire

### Recommandations
- Compresser les images avant upload
- Utiliser des formats modernes (WebP)
- Minifier CSS et JS en production
- Activer la compression GZIP sur le serveur

## 🌐 Compatibilité Navigateurs

- Chrome/Edge : ✅ Dernières versions
- Firefox : ✅ Dernières versions
- Safari : ✅ Dernières versions
- Opera : ✅ Dernières versions
- IE11 : ⚠️ Support limité (animations)

## 📝 Fonctionnalités JavaScript

### Navigation
- Menu mobile responsive
- Scroll smooth vers les sections
- Highlight de la section active
- Effet de transparence au scroll

### Animations
- Fade-in au scroll pour les cartes
- Compteurs animés pour les statistiques
- Effets hover sur les éléments interactifs
- Parallax subtil sur le hero

### Formulaire
- Validation côté client
- Messages de succès/erreur
- Désactivation du bouton pendant l'envoi
- Reset automatique après envoi

## 🎯 SEO

### Optimisations Incluses
- Meta description
- Balises sémantiques HTML5
- Structure de titres hiérarchique
- Attributs alt sur les icônes
- URLs propres avec ancres

### À Ajouter
- Fichier `robots.txt`
- Sitemap XML
- Open Graph tags
- Schema.org markup
- Google Analytics

## 🔒 Sécurité

### Recommandations
- Valider les données côté serveur
- Protéger contre les injections SQL
- Implémenter CSRF protection
- Utiliser HTTPS en production
- Sanitiser les entrées utilisateur

## 📞 Support

Pour toute question ou personnalisation :
- Email : contact@jco-events.fr
- Téléphone : +33 6 12 34 56 78

## 📄 Licence

© 2026 J-Co Events. Tous droits réservés.

---

**Développé avec ❤️ par Bob**