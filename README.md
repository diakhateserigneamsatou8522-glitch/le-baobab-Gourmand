# Le Baobab Gourmand

Site vitrine d'un restaurant de cuisine africaine moderne situé à Touba, Sénégal.
Projet réalisé dans le cadre du module Développement Web Front-End.
Il vise à offrir une expérience utilisateur fluide avec une interface élégante et entièrement responsive.

---

## 📸 Aperçu du site

<img width="492" height="1065" alt="iPhone 17 Pro" src="https://github.com/user-attachments/assets/83893627-db53-43b6-bf9c-b3ff610c6d76" />
<img width="1800" height="1125" alt="MacBook Pro" src="https://github.com/user-attachments/assets/c0f3e1a3-de19-4337-8697-6f151c753061" />
<img width="960" height="6235" alt="iPad" src="https://github.com/user-attachments/assets/78c8a4a7-fce1-461f-8c72-9d89a1e05e13" />
<img width="1800" height="1125" alt="MacBook Pro" src="https://github.com/user-attachments/assets/d17704d2-1bcd-48e4-bc08-ec4c14eaf0de" />
<img width="1800" height="5102" alt="MacBook Pro" src="https://github.com/user-attachments/assets/411e1d58-16ee-4869-861f-bbbcdf4b2a45" />
<img width="1800" height="1125" alt="MacBook Pro" src="https://github.com/user-attachments/assets/955f926b-598e-4c6a-82c0-5791022edbe2" />
<img width="450" height="5005" alt="Galaxy S21" src="https://github.com/user-attachments/assets/82031ae3-249c-4bc7-98a1-d25be4d6fc6f" />
<img width="1800" height="1125" alt="MacBook Pro" src="https://github.com/user-attachments/assets/fd20f430-a707-4b83-8700-d3ff5e292b01" />

---

## Sujet choisi

**Sujet A** — Site vitrine de restaurant « Le Baobab Gourmand »

## Site en ligne

[Voir le site en ligne](https://diakhateserigneamsatou8522-glitch.github.io/le-baobab-Gourmand/)

## Lancer le site en local

```bash
git clone https://github.com/diakhateserigneamsatou8522-glitch/le-baobab-Gourmand.git
cd le-baobab-Gourmand
python -m http.server 8000
```

Ouvrir ensuite http://localhost:8000 dans un navigateur. On peut aussi ouvrir directement `index.html`.

---

## Technologies utilisées

- HTML5 (structure sémantique)
- CSS3 (styles personnalisés, animations, responsive)
- Bootstrap 5 (grille responsive, composants)
- JavaScript vanilla (interactivité, validation, filtres)
- Bootstrap Icons (icônes)
- Google Fonts (Playfair Display, Lato)

---

## Pages du site

| Page | Fichier | Description |
|------|---------|-------------|
| Accueil | index.html | Bannière hero, carousel 4 slides, cartes coups de cœur (5 plats), témoignages clients (4 avis) |
| Menu | menu.html | Carte complète avec filtre dynamique par catégorie (Tous, Entrées, Plats, Desserts, Boissons), bouton Commander sur chaque carte |
| À propos | about.html | Histoire du restaurant, équipe, valeurs, distinctions, galerie photos |
| Contact | contact.html | Formulaire de contact validé en JS, formulaire de commande avec calcul du total en FCFA, carte Google Maps, coordonnées |

---

## Fonctionnalités JavaScript

- Validation en temps réel du formulaire de contact (champs obligatoires, email regex)
- Filtre dynamique du menu par catégorie (Tous / Entrées / Plats / Desserts / Boissons)
- Carousel Bootstrap des plats signature (4 slides, animation fade)
- Bouton retour en haut apparaissant au scroll (sur toutes les pages)
- Animation en cascade des témoignages (délai de 500ms)
- Animation des étoiles des témoignages (apparition une par une)
- Calcul automatique du total de la commande en FCFA
- Envoi du message de contact et de la commande par WhatsApp (message prérempli vers le numéro du restaurant, défini par `WHATSAPP_NUMERO` dans `js/script.js`)
- Navbar qui change de couleur au scroll
- Effet hover sur les cartes plats (zoom image + ombre)
- Bouton Commander qui redirige vers le formulaire de commande
  

---

## Structure des fichiers

```
le-baobab-Gourmand/
├── index.html          # Accueil
├── menu.html           # Menu
├── manu.html           # Redirection vers menu.html (ancienne adresse)
├── about.html          # À propos
├── contact.html        # Contact & commande
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/             # 45 images (JPEG, WebP, AVIF)
└── README.md
```

> **Note :** le rapport de conception (`rapport-conception.pdf`) n'est pas encore présent dans le dépôt.

<details>
<summary>Liste des 45 images</summary>

```
images/ambiance.webp
images/ban.jpg
images/baobab.jpg
images/bissape.jpg
images/boisson.avif
images/boud.jpg
images/boudd.webp
images/bouy.webp
images/chicken.jpg
images/choco.jpg
images/conv.webp
images/cuisine.webp
images/deser.jpg
images/dessert.jpg
images/domo.jpg
images/equipe.webp
images/firire.jpg
images/gateau.jpg
images/ikong.jpg
images/jen.jpg
images/jen4.jpg
images/mang.jpg
images/manth.jpg
images/mbaxal.jpg
images/mbaxale.jpg
images/nems.jpg
images/poulet.jpg
images/prep.webp
images/ragou.jpg
images/res.jpg
images/sal.webp
images/salad.jpg
images/sall.jpg
images/screenshot-about-2.jpg
images/screenshot-about.jpg
images/screenshot-accueil.jpg
images/screenshot-contact-2.jpg
images/screenshot-contact.jpg
images/screenshot-manu.jpg
images/soupe.jpg
images/terrasse.jpg
images/via.jpg
images/vian.jpg
images/yaasa.jpg
images/yassa.jpg
```

</details>

---

## Polices

- **Playfair Display** — Titres h1 à h6 (serif, élégante, aspect gastronomique)
- **Lato** — Texte courant, boutons, navigation (sans-serif, moderne, lisible)

Chargées via Google Fonts (CDN).

---

## Composants Bootstrap utilisés

- Navbar responsive avec menu hamburger (vertical sur mobile)
- Carousel avec indicateurs, contrôles et animation fade
- Cards (plats, témoignages, valeurs, commande)
- Grille responsive (container, row, col-md-6, col-lg-4)
- Formulaires (form-control, form-select, form-check)
- Badges colorés par catégorie (Entrée vert, Plat jaune, Dessert bleu, Boisson rouge)
- Alertes de succès (formulaire et commande)
- Boutons (btn-brand, btn-outline-brand, btn-outline-light)

---

## Responsive

Le site est adapté à tous les écrans :

| Appareil | Largeur | Adaptations |
|----------|---------|-------------|
| Desktop | > 1200px | Affichage complet, navbar horizontale |
| Tablette | 768px | Grille 2 colonnes, carousel réduit |
| Mobile | < 576px | Grille 1 colonne, navbar hamburger verticale, tailles réduites |

---

## Équipe — Les Lions de la Tech

- Serigne Amsatou DIAKHATE
- Halimatou KOUROUMA
- Sokhena Maye DIONE
- Lotha DIOP

## Encadrant

- Dr LY

---

## Remerciements

Projet réalisé dans le cadre du module Développement Web Front-End.
Université Cheikh Ahmadoul Khadim — UFR des Métiers et Technologie — Département IT.
Année universitaire 2025-2026.
