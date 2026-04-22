# Workshop 2 — Manipulation des Composants Angular

## 📋 Description
Projet Angular réalisé dans le cadre du Workshop 2.
Il démontre l'utilisation des composants, du data binding et des directives Angular.

## ✅ Concepts couverts
- **Interpolation** `{{ }}` — affichage des données
- **Property binding** `[class]` — liaison de propriétés
- **Event binding** `(click)` — gestion des événements
- **Two-way binding** `[(ngModel)]` — barre de recherche
- **\*ngFor** — boucle sur la liste de suggestions
- **\*ngIf** — affichage conditionnel des boutons

## 📁 Structure du projet
```
src/
└── app/
    ├── app.module.ts
    ├── app.component.ts / .html / .css
    ├── models/
    │   └── suggestion.ts          ← Interface Suggestion
    └── core/
        ├── header/                ← Composant Header
        ├── footer/                ← Composant Footer
        └── list-suggestion/       ← Composant principal
```

## 🚀 Lancer le projet

### 1. Installer les dépendances
```bash
npm install
```

### 2. Démarrer le serveur de développement
```bash
ng serve --open
# ou
npm start
```

L'application s'ouvre sur **http://localhost:4200**

## 🔧 Fonctionnalités
- 📋 Affichage de la liste des suggestions
- 👍 Bouton **Like** (incrémente le compteur)
- ⭐ Bouton **Ajouter aux favoris** (liste des favoris en bas)
- 🚫 Boutons masqués si le statut est `refusee` (via `*ngIf`)
- 🔍 Barre de recherche filtrante par **titre** et **catégorie**

## ⚠️ Note importante
`FormsModule` est importé dans `app.module.ts` — il est **obligatoire** pour utiliser `[(ngModel)]`.
