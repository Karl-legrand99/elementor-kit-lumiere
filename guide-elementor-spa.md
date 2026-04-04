# 🎨 Guide Complet Elementor - Landing Page Spa

## Structure globale de la page

```
┌─────────────────────────────────────────────────────────────┐
│  SECTION (Full Width, Background: #F5F1ED)                  │
│  ┌────────────────────────┬───────────────────────────────┐ │
│  │                        │                               │ │
│  │   COLONNE GAUCHE       │     COLONNE DROITE            │ │
│  │   (50% width)          │     (50% width)               │ │
│  │                        │                               │ │
│  │   🏷️ Badge             │    ┌─────────────────────┐    │ │
│  │   TITRE                │    │                     │    │ │
│  │   Description          │    │   🧖‍♀️ Illustration  │    │ │
│  │                        │    │                     │    │ │
│  │   [Bouton1] [Bouton2]  │    │   ┌─────────────┐   │    │ │
│  │                        │    │   │ Prochain RDV│   │    │ │
│  │   ⭐⭐⭐⭐⭐ 4.9/5        │    │   └─────────────┘   │    │ │
│  │   +500 clientes        │    │                     │    │ │
│  │                        │    └─────────────────────┘    │ │
│  │                        │                               │ │
│  └────────────────────────┴───────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## ÉTAPE 1 : Créer la Section Principale

### 🛠️ Widget : Section (conteneur principal)

| Paramètre | Valeur |
|-----------|--------|
| **Layout** > Structure | 2 colonnes (50/50) |
| **Layout** > Hauteur | Min Height: 600px |
| **Layout** > Gap | 60px |

### 🎨 Style > Background

| Paramètre | Valeur |
|-----------|--------|
| **Background Type** | Classic |
| **Color** | `#F5F1ED` (Beige clair) |

### 📱 Responsive

- **Tablette** : Direction > Column (verticale)
- **Mobile** : Direction > Column (verticale)

---

## ÉTAPE 2 : Colonne Gauche - Le Badge

### 🛠️ Widget : **HTML** (ou Text avec classes custom)

```html
<div class="spa-badge">
  🕐 Réservez en ligne 24h/24
</div>
```

### 🎨 Style > Custom CSS (pour la classe .spa-badge)

```css
.spa-badge {
    display: inline-block;
    background-color: #E8DFD5;
    color: #8B7355;
    font-size: 13px;
    padding: 8px 16px;
    border-radius: 20px;
    font-family: 'Open Sans', sans-serif;
    margin-bottom: 20px;
}
```

---

## ÉTAPE 3 : Colonne Gauche - Titre Principal

### 🛠️ Widget : **Heading**

| Onglet | Paramètre | Valeur |
|--------|-----------|--------|
| **Content** | Title | `Révélez votre éclat naturel` |
| **Content** | HTML Tag | H1 |
| **Style** > Typography | Family | Playfair Display (ou Georgia) |
| **Style** > Typography | Size | 52px (desktop), 36px (mobile) |
| **Style** > Typography | Weight | 700 |
| **Style** > Typography | Color | `#2C2C2C` |
| **Style** > Typography | Line Height | 1.2 |
| **Advanced** > Margin | Bottom | 24px |

---

## ÉTAPE 4 : Colonne Gauche - Description

### 🛠️ Widget : **Text Editor**

| Onglet | Paramètre | Valeur |
|--------|-----------|--------|
| **Content** | Text | `Soins visage haute technologie et modelage relaxant dans un cocon de sérénité au cœur de Lyon.` |
| **Style** > Typography | Family | Open Sans / Roboto |
| **Style** > Typography | Size | 16px |
| **Style** > Typography | Color | `#666666` |
| **Style** > Typography | Line Height | 1.6 |
| **Advanced** > Margin | Bottom | 32px |
| **Advanced** > Padding | Right | Définir max-width ~450px |

---

## ÉTAPE 5 : Colonne Gauche - Les Boutons

### 🛠️ Widget : **Inner Section** (2 colonnes) OU utiliser "Button Group"

**Option recommandée :** 2 widgets Button dans un conteneur Flex

---

### Bouton 1 : "Réserver un soin"

| Onglet | Paramètre | Valeur |
|--------|-----------|--------|
| **Content** | Text | `Réserver un soin` |
| **Content** | Link | #reservation (ou URL) |
| **Style** > Background | Color | `#C4A574` |
| **Style** > Typography | Size | 15px |
| **Style** > Typography | Weight | 600 |
| **Style** > Border | Border Radius | 25px (tous les coins) |
| **Advanced** > Padding | All | 12px 32px |

**Style > Hover:**
- Background: `#B39464`

---

### Bouton 2 : "Découvrir nos soins"

| Onglet | Paramètre | Valeur |
|--------|-----------|--------|
| **Content** | Text | `Découvrir nos soins` |
| **Content** | Link | #soins (ou URL) |
| **Style** > Background | Color | `transparent` |
| **Style** > Border | Border Type | Solid |
| **Style** > Border | Border Width | 2px |
| **Style** > Border | Color | `#C4A574` |
| **Style** > Typography | Text Color | `#C4A574` |
| **Style** > Border | Border Radius | 25px |
| **Advanced** > Padding | All | 12px 32px |

---

### 🎯 Conteneur des boutons (Flex)

Ajoutez ce CSS custom au conteneur parent :

```css
.button-container {
    display: flex;
    gap: 16px;
    flex-wrap: wrap;
}
```

---

## ÉTAPE 6 : Colonne Gauche - Section Avis

### 🛠️ Widget : **HTML** (pour les étoiles + texte)

```html
<div class="spa-rating">
  <div class="stars">
    <span>★</span><span>★</span><span>★</span><span>★</span><span>★</span>
    <span class="rating-text">4.9/5 (127 avis)</span>
  </div>
  <div class="satisfaction">+500 clientes satisfaites</div>
</div>
```

### 🎨 CSS Custom pour les avis

```css
.spa-rating {
    margin-top: 32px;
}

.spa-rating .stars span {
    color: #FFD700;
    font-size: 18px;
    letter-spacing: 2px;
}

.spa-rating .rating-text {
    color: #666666;
    font-size: 14px;
    font-weight: 500;
    margin-left: 12px;
}

.spa-rating .satisfaction {
    color: #999999;
    font-size: 13px;
    margin-top: 8px;
    margin-left: 2px;
}
```

---

## ÉTAPE 7 : Colonne Droite - Conteneur Visuel

### 🛠️ Widget : **Container** (Elementor Pro) ou **Inner Section**

| Onglet | Paramètre | Valeur |
|--------|-----------|--------|
| **Layout** > Width | Width | 420px (fixed) |
| **Layout** > Height | Min Height | 380px |
| **Layout** > Position | Position | Center |

### 🎨 Style > Background

| Paramètre | Valeur |
|-----------|--------|
| **Background Type** | Classic |
| **Color** | `#F0E6DC` (Beige pêche) |
| **Border Radius** | 20px |

---

## ÉTAPE 8 : Colonne Droite - L'Emoji/Illustration

### 🛠️ Widget : **Image** OU **Icon** (pour l'emoji)

**Option 1 : Image**
- Upload une illustration spa (format PNG transparent)
- Centrer avec : `text-align: center`
- Dimensions : ~120x120px

**Option 2 : HTML avec emoji**

```html
<div class="spa-illustration">
  🧖‍♀️
</div>
```

```css
.spa-illustration {
    font-size: 100px;
    text-align: center;
    margin-top: 60px;
}
```

---

## ÉTAPE 9 : Colonne Droite - Carte "Prochain RDV"

### 🛠️ Widget : **HTML** (pour la carte complète)

```html
<div class="appointment-card">
  <div class="card-icon">🧴</div>
  <div class="card-content">
    <div class="card-title">Prochain RDV</div>
    <div class="card-subtitle">HydraFacial - 14h30</div>
  </div>
</div>
```

### 🎨 CSS pour la carte

```css
.appointment-card {
    background: #FFFFFF;
    border-radius: 12px;
    padding: 16px 20px;
    display: flex;
    align-items: center;
    gap: 12px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
    position: absolute;
    bottom: 30px;
    left: 50%;
    transform: translateX(-50%);
    width: 260px;
}

.card-icon {
    font-size: 24px;
}

.card-title {
    font-size: 14px;
    font-weight: 600;
    color: #2C2C2C;
}

.card-subtitle {
    font-size: 12px;
    color: #999999;
    margin-top: 2px;
}
```

---

## 🎯 CSS Global à ajouter (Elementor > Site Settings > Custom CSS)

```css
/* Container des boutons */
.spa-buttons-wrapper {
    display: flex;
    gap: 16px;
    flex-wrap: wrap;
}

/* Responsive */
@media (max-width: 768px) {
    .appointment-card {
        width: 220px;
        padding: 14px 16px;
    }
    
    .spa-illustration {
        font-size: 80px;
    }
}
```

---

## 📋 Récapitulatif des Couleurs

| Élément | Code HEX |
|---------|----------|
| Fond section | `#F5F1ED` |
| Fond badge | `#E8DFD5` |
| Texte badge | `#8B7355` |
| Titre principal | `#2C2C2C` |
| Texte description | `#666666` |
| Bouton primaire | `#C4A574` |
| Bouton hover | `#B39464` |
| Fond carte droite | `#F0E6DC` |
| Blanc | `#FFFFFF` |
| Or étoiles | `#FFD700` |
| Gris avis | `#999999` |

---

## 📱 Points de Rupture Responsive

| Breakpoint | Colonnes | Ajustements |
|------------|----------|-------------|
| Desktop (>1024px) | 2 colonnes | Pleine taille |
| Tablette (768-1024px) | 1 colonne | Image en dessous |
| Mobile (<768px) | 1 colonne | Polices réduites, padding réduit |

---

## ✅ Checklist de Validation

- [ ] Badge bien arrondi (pill shape)
- [ ] Police serif pour le titre (Playfair Display)
- [ ] Boutons avec border-radius 25px
- [ ] 5 étoiles dorées bien alignées
- [ ] Carte "Prochain RDV" avec ombre légère
- [ ] Responsive testé sur mobile
- [ ] Espacements cohérents (20-32px entre éléments)
