Ce projet est un clone de l'interface et des fonctionnalités de base de X (anciennement Twitter), construit avec du HTML, CSS et JavaScript pur pour le frontend, et une API REST simulée avec Node.js et Express pour le backend.

## Fonctionnalités

-   ✅ Authentification des utilisateurs (Inscription & Connexion)
-   ✅ Fil d'actualité avec les tweets de tous les utilisateurs
-   ✅ Création de nouveaux tweets
-   ✅ Suppression de ses propres tweets
-   ✅ Liker et unliker des tweets
-   ✅ Affichage des profils utilisateurs avec leurs tweets
-   💾 Persistance des données via un fichier `db.json`


## Technologies Utilisées

-   **Frontend:** HTML5, CSS3, JavaScript
-   **Backend:** Node.js, Express.js
-   **Base de Données (Simulation):** Fichier JSON plat (`db.json`)


## 🚀 Guide d'Installation et de Démarrage

Ce projet est divisé en deux parties : le **frontend** (les fichiers à la racine) et le **backend** (dans le dossier `/backend`). Vous aurez besoin d'avoir [Node.js](https://nodejs.org/) (version 16 ou supérieure) installé sur votre machine.

1. Cloner le Dépôt
Ouvrez votre terminal et clonez ce dépôt sur votre machine locale :
```bash
git clone https://github.com/dieudonnedipa/clone-x
cd clone-x

2. Configurer le Backend
Le backend est le cerveau de l'application. Il doit être lancé en premier.
code

Bash
# Allez dans le dossier du backend
cd backend

# Installez toutes les dépendances (Express, Cors, etc.)
npm install

# Une fois l'installation terminée, démarrez le serveur backend
node server.js
✨ Le terminal devrait afficher Serveur démarré sur http://localhost:4000. Laissez ce terminal ouvert !

3. Lancer le Frontend
Le frontend est un simple site web statique. Vous pouvez l'ouvrir directement dans votre navigateur.
Ouvrez un nouveau terminal (ne fermez pas celui du backend).
Naviguez jusqu'à la racine de votre projet.
La meilleure façon de le lancer est d'utiliser une extension comme Live Server dans VS Code. Faites un clic droit sur le fichier index.html et choisissez "Open with Live Server".
Sinon, vous pouvez simplement ouvrir le fichier index.html directement dans votre navigateur web.
🎉 Et voilà ! L'application devrait être fonctionnelle. Vous pouvez créer un compte ou utiliser un des comptes existants dans backend/db.json (mot de passe par défaut : password123).


### Structure du Projet
<pre>
.
├── backend/
│ ├── node_modules/ (ignoré par Git)
│ ├── db.json (la base de données)
│ ├── package.json (dépendances du backend)
│ └── server.js (le serveur Express)
├── css/
│ ├── accueil.css
│ ├── profile.css
│ └── style.css
├── js/
│ ├── accueil.js
│ ├── auth.js
│ └── profile.js
├── index.html (page de connexion/inscription)
├── accueil-x.html (fil d'actualité)
├── profile-user-x.html (page de profil)
└── README.md (ce fichier)
</pre>

Auteur
Dieudonné Dipa Mulamba