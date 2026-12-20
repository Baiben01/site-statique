# Klivio, version HTML/CSS

Intégration de la maquette Klivio en HTML5 et CSS3, sans framework.

## Version en ligne

- Version HTML/CSS : https://baiben01.github.io/site-statique/

## Technologies

- HTML5 sémantique
- CSS3 (`style.css`)
- Police Montserrat (Google Fonts)
- Icônes Font Awesome, version gratuite (CDN)

## Fichiers

```
html-css/
├── index.html
├── style.css
└── images/
```

## Organisation du CSS

Le fichier `style.css` suit l'ordre de la page :

1. Variables (`:root`) : les couleurs `--navy`, `--green`, `--white`, `--neutral` et la marge latérale `--side`.
2. Base : reset léger, images, listes, liens, texte réservé aux lecteurs d'écran (`.sr-only`).
3. Accessibilité : contour de focus au clavier (navy par défaut, gris clair sur les fonds sombres) et lien d'évitement.
4. Boutons (`.btn` et ses variantes).
5. Une section par partie de la page : header, menu burger, hero, formations, avis, avantages, créateurs (`.makeForm`), à propos, contact, footer.
6. Responsive, à la fin du fichier.

## Responsive

Le CSS part du desktop et réduit avec des `@media (max-width: …)` :

| Largeur max | Ce qui change |
| --- | --- |
| 1300px | marges du header réduites, textes des cartes sur plusieurs lignes |
| 1100px | boutons du header et textes des cartes plus petits |
| 1024px | marges du header réduites, image « avantages » centrée en hauteur |
| 900px | version mobile : menu burger, sections en colonne, footer simplifié |

## Choix techniques

- **Menu burger sans JavaScript** : une case à cocher cachée (`.menu-toggle`) et des `<label>`. Quand elle est cochée, le sélecteur `.menu-toggle:checked ~ .mobile-drawer` fait glisser le menu.
- **Icônes Font Awesome** (`<i class="fa-solid …">`) à la place de SVG écrits à la main, comme dans la version Tailwind.
- **Étoiles de notation** : cinq `<i>` dans un `<span role="img" aria-label="Note : X sur 5">`. L'étoile grisée porte la classe `.star-off`.
- **Trait sous « Nous contacter »** : un `<hr class="contact-line">`.
- **Texte pour lecteurs d'écran** : la classe `.sr-only` cache visuellement les labels du formulaire et les textes du menu, sans les retirer de la page.
- **Pas de CSS inline** : tout est dans `style.css`.

## Accessibilité et validation

- `lang="fr"`, `<title>` et `meta description`.
- Navigation au clavier : lien d'évitement et contours de focus visibles.
- Les images décoratives provisoire des cartes ont un `alt` vide.
- HTML et CSS validés avec le validateur W3C, sans erreur.

## Auteur

Benjamin, W@C_1
