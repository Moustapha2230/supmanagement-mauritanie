# Sup'Management Mauritanie — Site de l'université

**Site institutionnel bilingue français / arabe** de l'Université Sup'Management, première université privée de Mauritanie. Objectif principal : générer des candidatures en ligne. Les équipes de l'université gèrent tout le contenu depuis un espace d'administration.

**Site en ligne :** https://supmanagement-mauritanie.com

![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.5-777BB4?logo=php&logoColor=white)
![Filament](https://img.shields.io/badge/Filament-5-FDAE4B)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-8BC0D0?logo=alpinedotjs&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

![Accueil sur ordinateur](captures/desktop.jpg)

| Version arabe (RTL) | Mobile |
|---|---|
| ![Version arabe](captures/ar.jpg) | ![Mobile](captures/mobile.jpg) |

## Fonctionnalités

**Site public**
- Pages université, 21 formations, admission, vie étudiante, international, actualités et événements, FAQ, contact
- Version arabe complète en RTL, URL dédiées (`/ar/...`)
- **Candidature en ligne** et formulaire de contact : validation, protection anti-spam, enregistrement en base, e-mail à l'administration et accusé de réception bilingue

**Administration (CMS Filament)**
- Gestion des actualités, événements, formations, partenaires et FAQ, avec onglets FR / AR
- Réglages du site : coordonnées, réseaux sociaux, WhatsApp, chiffres clés, mot du président
- Images converties automatiquement en WebP

## Points techniques

- **SEO :** hreflang, URL canoniques, Open Graph, données structurées JSON-LD (EducationalOrganization, BreadcrumbList), sitemap regénéré chaque nuit, robots.txt dynamique
- **Performance :** rendu côté serveur, pages entièrement indexables, images optimisées
- **Traductions :** contenus dynamiques traduits (spatie/laravel-translatable), textes statiques dans `lang/fr` et `lang/ar`
- **E-mails en file d'attente** (queue Laravel) et suivi des candidatures avec Google Analytics 4
- **Tests** automatisés des pages publiques

## Code source

Projet réalisé pour un client : le code source est privé. Ce dépôt présente le projet ; une démonstration détaillée est possible sur demande.

## Auteur

**Mohamed El Moustapha Mohamed El Maouloud** — Full Stack Developer
[Portfolio](https://moustapha2230.github.io) · [LinkedIn](https://www.linkedin.com/in/mohamed-el-moustapha-mohamed-el-maouloud)
