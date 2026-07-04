# 📝 Article de Blog Structuré - Mon Parcours Tech

## 📌 Description

Ce projet est une page web statique représentant un article de blog complet et structuré. Il a été réalisé dans le cadre d'un exercice académique visant à maîtriser la sémantique HTML5. La page présente un article intitulé "Mon Parcours Tech : Du Débutant au Développeur", incluant du contenu riche, des médias, un tableau de données, une section commentaires avec formulaire, et une barre latérale. L'objectif est de démontrer une utilisation correcte et professionnelle des balises HTML5 sémantiques pour créer une page web accessible et bien organisée.

## 🎯 Objectifs du projet

- Maîtriser la structure sémantique HTML5 (`<article>`, `<aside>`, `<nav>`, `<section>`)
- Créer un tableau de données accessible avec `<thead>`, `<tbody>`, et attributs `scope`
- Intégrer des médias avec légendes (`<figure>` et `<figcaption>`)
- Construire un formulaire de commentaire complet avec validation HTML5
- Assurer l'accessibilité de base (textes alternatifs, labels, attributs ARIA)
- Organiser le contenu avec des citations et des listes
- Préparer un projet pour publication sur GitHub

## 🛠️ Technologies utilisées

- **HTML5** - Structure et sémantique de la page
- **Git** - Gestion de version locale
- **GitHub** - Hébergement du code source
- **Visual Studio Code** - Éditeur de code
- **Images Unsplash** - Image d'illustration intégrée via URL

## ✨ Fonctionnalités

- **Menu de navigation principal** avec liens internes
- **Article complet** avec :
  - En-tête (titre, auteur, date, catégorie)
  - Paragraphes structurés avec sous-titres
  - Citation inspirante (`<blockquote>`)
  - Image avec légende (`<figure>` et `<figcaption>`)
  - Tableau de données récapitulatif (technologies, difficulté, temps d'apprentissage)
- **Section commentaires** avec :
  - 3 commentaires d'exemple
  - Formulaire complet (nom, email, site web, note, commentaire)
  - Validation HTML5 native (champs requis, types email/url)
  - Case à cocher "se souvenir de moi"
- **Sidebar** contenant :
  - Articles récents
  - Catégories avec compteurs
  - Tags populaires
- **Accessibilité** : attributs `alt`, `aria-label`, `aria-labelledby`, `for`/`id`, `scope`

## 📂 Structure du projet

```
projet-article-blog/
├── article.html          # Page principale de l'article de blog
└── README.md             # Documentation du projet
```

Le projet utilise une image externe hébergée sur Unsplash, aucun dossier `images/` local n'est nécessaire.

## ⚙️ Installation et utilisation

### 1. Cloner le repository

```bash
git clone https://github.com/thomas-issoko/projet-article-blog.git
```

### 2. Ouvrir le projet

```bash
cd projet-article-blog
code .
```

### 3. Lancer le projet

Ouvrir le fichier `article.html` dans un navigateur web (double-clic depuis l'explorateur de fichiers). Aucune dépendance, serveur ou installation n'est requise. Le projet est 100% statique.

##  Commandes utiles

Commandes Git utilisées pour la gestion de version et la publication :

```bash
git init
git add .
git commit -m "Premier commit : article de blog structuré"
git remote add origin https://github.com/thomas-issoko/projet-article-blog.git
git push -u origin main
```

## 👀 Aperçu

La page s'ouvre sur un menu de navigation avec le logo du blog et 5 liens. L'article principal occupe la partie centrale avec un bandeau de catégorie, le titre principal, les informations d'auteur et date, le contenu textuel structuré en sections, une citation de Steve Jobs, une image de bureau de développeur avec légende, et un tableau à 4 colonnes et 5 lignes. Sous l'article, la section commentaires affiche 3 avis de lecteurs et un formulaire complet avec 6 champs. La barre latérale propose des articles récents, des catégories et des tags. Le design est brut (HTML sans CSS), fonctionnel et sémantiquement correct.

## 🔧 Améliorations possibles

- Ajouter une feuille de style CSS pour améliorer le design visuel (mise en page responsive, couleurs, typographie)
- Rendre les liens du menu et de la sidebar fonctionnels vers d'autres pages
- Implémenter un backend pour traiter les soumissions du formulaire commentaires
- Ajouter un système de pagination ou de chargement dynamique des commentaires
- Intégrer des meta tags pour le SEO et le partage sur les réseaux sociaux (Open Graph)
- Ajouter un favicon personnalisé
- Utiliser des images locales plutôt qu'une URL externe pour garantir la disponibilité

## 👨‍💻 Auteur

Projet réalisé dans le cadre de la formation **Akieni Academy (Full Stack)** par **ISSOKO Thomas**.