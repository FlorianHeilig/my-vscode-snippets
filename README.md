# 🚀 My VS Code Snippets

Ma bibliothèque personnelle de snippets pour Visual Studio Code, destinée à accélérer le développement et éviter de réécrire constamment du code.

Les snippets sont regroupés par langage et framework afin de pouvoir les réutiliser facilement sur différents projets et machines.

## 📁 Structure du repository

```text
my-vscode-snippets/
│
├── README.md
│
├── vue.json
├── javascript.json
├── typescript.json
├── html.json
└── css.json
```

## 🟩 Vue.js 3

Snippets compatibles avec **Vue 3** et la **Composition API** (`<script setup>`).

### Installation

1. Ouvrir Visual Studio Code.
2. Faire `Ctrl + Shift + P`.
3. Rechercher `Configure User Snippets`.
4. Sélectionner `vue.json`.
5. Copier le contenu du fichier `vue.json` dans le fichier de snippets.

### Snippets disponibles

| Préfixe      | Description                              |
| ------------ | ---------------------------------------- |
| `vbase`      | Structure complète d'un composant Vue 3  |
| `vref`       | Créer une variable réactive avec `ref()` |
| `vreactive`  | Créer un objet réactif avec `reactive()` |
| `vcomputed`  | Créer une propriété calculée             |
| `vwatch`     | Surveiller une variable avec `watch()`   |
| `vonmounted` | Hook `onMounted()`                       |
| `vprops`     | Déclarer les props d'un composant        |
| `vemit`      | Déclarer et envoyer un événement         |
| `vimport`    | Importer depuis Vue                      |
| `vif`        | Condition `v-if`                         |
| `vfor`       | Boucle `v-for`                           |
| `vmodel`     | Liaison `v-model`                        |
| `vclick`     | Événement `@click`                       |
| `vbind`      | Liaison dynamique `:`                    |

## 🔧 Technologies

- Visual Studio Code
- Vue.js 3
- JavaScript
- Composition API

## 📌 Objectif

Faire évoluer cette bibliothèque au fil du temps en ajoutant de nouveaux snippets pour différents langages, frameworks et outils de développement.
