# Portfolio — Adam

## À propos de moi

Développeur web fullstack basé à Paris, passionné par la création de chose bizarre 👽 
Autodidacte, j'aime comprendre par moi-même et construire des outils qui simplifient le quotidien...

- 🌐 [adamisa.dev](https://adamisa.dev)
- 💼 [LinkedIn](https://www.linkedin.com/in/adam-ammar-aa2271207/)

---

> Mon portfolio : un site construit avec **Nuxt 3** et piloté par un CMS **Sanity v3**, pour que je puisse publier et modifier mes projets sans toucher au code.

🔗 **Site en ligne : [adamisa.dev](https://adamisa.dev)**

---

## Aperçu

Le portfolio présente mon parcours, mon expérience et mes projets. Tout le contenu (projets, textes, coordonnées, paramètres SEO) est géré depuis Sanity Studio : j'ajoute un projet dans le CMS et il apparaît sur le site.

| Page | Route | Contenu |
|---|---|---|
| **Accueil** | `/` | Présentation, expériences, formation, projets mis en avant |
| **Projets** | `/projets` | Liste de tous les projets avec filtres par catégorie |
| **Détail d'un projet** | `/projets/[slug]` | Page dédiée à chaque projet (images, description, catégories) |
| **Contact** | `/contact` | Coordonnées et formulaire de contact |

> Le projet inclut aussi une page « À propos » (bio, compétences, expériences) gérée depuis le CMS.

---

## Points forts

- 🧩 **Contenu 100 % éditable** depuis Sanity Studio, sans redéploiement du code
- ⚡ **Génération statique ou SSR** au choix, déployable sur Vercel ou Netlify
- 🎨 **Design personnalisable** via des variables CSS (couleurs, typographie Inter)
- 🗂️ **Projets filtrables** par catégorie : UX Design, UI Design, Product Design, Branding, Mobile, Web, Design System
- 🖼️ **Images servies par le CDN de Sanity**, redimensionnées à la demande
- 🔎 **Paramètres SEO** (nom du site, description, logo) modifiables depuis le CMS

---

## Stack technique

| Domaine | Choix |
|---|---|
| Frontend | [Nuxt 3](https://nuxt.com) (Vue 3) |
| CMS | [Sanity v3](https://www.sanity.io) (headless) |
| Intégration CMS | Module [@nuxtjs/sanity](https://sanity.nuxtjs.org/) |
| Styles | CSS global avec variables personnalisables |
| Hébergement | Vercel / Netlify (frontend), Sanity (Studio) |
| Prérequis | Node.js 18+ |

---

## Architecture

Un monorepo avec deux applications indépendantes :

```
portfolio/
├── frontend/          # Application Nuxt 3
│   ├── assets/        # CSS global
│   ├── components/    # Composants Vue
│   ├── composables/   # Logique réutilisable
│   ├── layouts/       # Layouts de l'application
│   ├── pages/         # Pages et routes
│   ├── plugins/       # Plugins Nuxt
│   └── public/        # Assets statiques
│
└── studio/            # Sanity Studio (CMS)
    └── schemas/
        ├── documents/ # Types de documents
        └── objects/   # Types d'objets
```

### Modèle de contenu (Sanity)

| Document | Rôle |
|---|---|
| **Projet** | Projets avec images, description et catégories |
| **Page d'accueil** | Contenu du hero et projets mis en avant |
| **Page À propos** | Bio, compétences et expériences |
| **Contact** | Email, téléphone, réseaux sociaux |
| **Paramètres** | Nom du site, SEO, logo |

---

## Ressources

- [Documentation Nuxt 3](https://nuxt.com/docs)
- [Documentation Sanity](https://www.sanity.io/docs)
- [Module Nuxt Sanity](https://sanity.nuxtjs.org/)
