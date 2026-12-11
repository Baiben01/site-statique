# Klivio

Site statique de la plateforme de formations **Klivio** (accueil, formations populaires et récentes, avis, avantages, crée sa formation, à propos, contact), intégré en HTML et CSS à partir d'une maquette desktop.

## Aperçu

| Section | Contenu |
|---|---|
| Header | Logo, lien « Les formations », recherche, Connexion / Inscription (burger + sous 900px) |
| Hero | Titre, accroche, bouton « En savoir plus » |
| Formations populaires / récentes | 4 cartes chacune (prix, auteur, note en étoiles, description) |
| Avis clients | 2 avis avec photo et note |
| Avantages | Liste d'icônes + image |
| Créez vos formations | Liste d'icônes + image (fond vert) |
| À propos | Texte + logo |
| Nous contacter | Formulaire nom, email, message |
| Footer | Mentions légales, coordonnées, réseaux sociaux |

## Structure du projet

```
.
├── index.html
├── style.css
├── README.md
└── images/
    ├── logo.png
    ├── bg-header.png
    ├── img-course.png
    ├── juliette.png
    ├── camille.png
    ├── avantages.png
    └── become-author.png
```

## Lancer le site

Aucune installation : https://baiben01.github.io/site-statique/ dans un navigateur.

La police **Montserrat** est chargée depuis Google Fonts (balises `<link>` dans le `<head>`). Sans connexion, le texte s'affiche en Arial.

## Contraintes de développement

- HTML et CSS uniquement.
- **Flexbox uniquement**.`.
- Mise en page **fluide** : les marges latérales et les largeurs de colonnes sont en %.

## Organisation du CSS

Le fichier `style.css` suit l'ordre de la page :

1. Variables, reset, accessibilité (focus, lien d'évitement)
2. Boutons
3. Header, burger et tiroir
4. Hero
5. Formations (cartes)
6. Avis
7. Avantages, Créez vos formations
8. À propos
9. Contact
10. Footer
11. Responsive (du plus grand au plus petit écran)

### Variables

| Variable | Valeur | Usage |
|---|---|---|
| `--navy` | `#152237` | Texte, fonds sombres |
| `--green` | `#44DD8A` | Accent, survols, fond « auteurs » |
| `--white` | `#ffffff` | Texte sur fond sombre |
| `--neutral` | `#F5F5F5` | Fonds clairs, contour de focus sur fond sombre |
| `--side` | `6%` (24px sous 900px) | Marge latérale des sections |

### Points de rupture

| Largeur | Changements |
|---|---|
| ≤ 1300px | Textes des cartes sur plusieurs lignes, marges du header et du footer réduites, padding de « À propos » réduit |
| ≤ 1100px | Textes des cartes plus petits, boutons du header à 110px |
| ≤ 1000px | Marges du header réduites |
| ≤ 900px | Une seule colonne, header avec burger, `--side` à 24px, footer simplifié |

### Mise en page mobile de « Créez vos formations »

Sur desktop : image à gauche, texte à droite. Sous 900px, l'ordre devient titre, image, liste. Le `<div class="authors-content">` passe en `display: contents`, ce qui permet de ranger le titre, l'image et la liste avec `order` (1, 2, 3).

## Accessibilité

- Lien d'évitement « Aller au contenu principal » (visible au clavier uniquement), cible `<main id="main">`.
- Contour de focus visible (`:focus-visible`) : bleu nuit sur fond clair, clair sur fond sombre.
- Étoiles : `role="img"` et `aria-label="Note : X sur 5"`.
- Icônes décoratives : `aria-hidden="true"`. Images décoratives des cartes : `alt=""`.
- Champs du formulaire : `<label>` masqués visuellement, `placeholder` visible, `autocomplete`.
- Liens ouvrant un nouvel onglet : mention « (nouvel onglet) » dans l'`aria-label`.

## À faire

- Remplacer les liens provisoires (`#CGU`, `#CGV`, `#FAQ`, `href="#"`) par les vraies pages.
- Remplacer le lien Réseau (page de connexion) par la page officielle.
- Remplacer les images de remplacement (`img-course.png`) par les visuels réels et renseigner leurs `alt` si elles ne sont plus décoratives.
- Brancher l'action du formulaire de contact (`action="#"` pour l'instant).
