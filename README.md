Think :

# Component driven design 
- Constuction modulaire
- Assemblage dans le layout
- Reutilisation
- Composants indépendants ( permettant de fait la reutilisation)
Proche de la philosophie atomic design de Brad Frost : organisme, molecule, atomes

# Build :
BEM
block__element--modifier

# Architect - Architecture SCSS – 7-1 Pattern

## Dossiers

### 1. abstracts/
- Contient les outils globaux, sans générer de CSS direct.
- Exemples de fichiers :
  - `_variables.scss` → variables de couleurs, tailles, espacements.
  - `_mixins.scss` → mixins pour les media queries, animations, etc.
  - `_functions.scss` → fonctions Sass personnalisées.
  - `_placeholders.scss` → `%placeholders` pour `@extend`.

---

### 2. base/
- Styles de base et reset du navigateur.
- Exemples de fichiers :
  - `_reset.scss` ou `_normalize.scss` → réinitialisation navigateur.
  - `_typography.scss` → polices, tailles, interlignes.
  - `_base.scss` → styles généraux sur `body`, `a`, `img`, etc.

---

### 3. components/
- Composants UI réutilisables et indépendants.
- Exemples de fichiers :
  - `_buttons.scss` → boutons.
  - `_forms.scss` → formulaires, champs, labels.
  - `_cards.scss` → cartes de contenu.
  - `_carousel.scss` → slider/carrousel.
  - `_modals.scss` → fenêtres modales.

---

### 4. layout/
- Organisation structurelle de la page.
- Exemples de fichiers :
  - `_header.scss` → en-tête.
  - `_footer.scss` → pied de page.
  - `_navigation.scss` → navigation principale.
  - `_grid.scss` → système de grille/flex.
  - `_sidebar.scss` → barres latérales.

---

### 5. pages/
- Styles spécifiques à certaines pages.
- Exemples de fichiers :
  - `_home.scss` → page d’accueil.
  - `_about.scss` → page "À propos".
  - `_contact.scss` → page de contact.
  - `_dashboard.scss` → page tableau de bord.

---

### 6. themes/
- Gestion des variantes graphiques ou de marques.
- Exemples de fichiers :
  - `_theme-default.scss`
  - `_theme-dark.scss`
  - `_theme-light.scss`
  - `_brand-acme.scss`

---

### 7. vendors/
- Intègre les styles externes ou librairies CSS.
- Exemples de fichiers :
  - `_bootstrap.scss`
  - `_swiper.scss`
  - `_animate.scss`

---

## Dossier principal

Un fichier `main.scss` (ou équivalent) regroupe tous les imports dans le bon ordre :

```scss
// 1. Abstracts (aucun CSS généré directement)
@import "abstracts/variables";
@import "abstracts/functions";
@import "abstracts/mixins";
@import "abstracts/placeholders";

// 2. Vendors
@import "vendors/bootstrap";
@import "vendors/swiper";

// 3. Base
@import "base/reset";
@import "base/typography";
@import "base/base";

// 4. Layout
@import "layout/header";
@import "layout/footer";
@import "layout/navigation";
@import "layout/grid";
@import "layout/sidebar";

// 5. Components
@import "components/buttons";
@import "components/forms";
@import "components/cards";
@import "components/carousel";
@import "components/modals";

// 6. Pages
@import "pages/home";
@import "pages/about";
@import "pages/contact";
@import "pages/dashboard";

// 7. Themes
@import "themes/theme-default";
@import "themes/theme-dark";
@import "themes/theme-light";

```
