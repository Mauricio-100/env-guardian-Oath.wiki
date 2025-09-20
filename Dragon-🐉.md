
# 🐉 ENV-GUARDIAN-DRAGON Wiki

## **Accueil**

Bienvenue sur le wiki officiel de **`env-guardian-dragon`**, la suite ultime pour sécuriser vos variables d’environnement.
Ce wiki couvre : installation, utilisation, API, architecture et bonnes pratiques.

---

## **Pages principales du Wiki**

### 1️⃣ Introduction

**Description :**
`env-guardian-dragon` permet de sécuriser vos fichiers `.env` via AES-256-GCM, GitHub OAuth2 et une CLI simple. Il inclut aussi une API Node.js et un serveur externe pour la gestion des utilisateurs et tokens.

**Fonctionnalités :**

* Chiffrement et déchiffrement AES-256-GCM
* Authentification GitHub OAuth2
* Validation de schéma `.env`
* CLI et API Node.js
* CI/CD ready, cloud & on-premise compatible

---

### 2️⃣ Installation

**Globale (CLI) :**

```bash
npm install -g env-guardian-dragon
```

**Initialisation d’un projet :**

```bash
env-guardian init
```

**Prérequis :**

* Node.js >= 16
* NPM

---

### 3️⃣ Utilisation CLI

**Commandes principales :**

| Commande                        | Description                                                         |
| ------------------------------- | ------------------------------------------------------------------- |
| `env-guardian init`             | Initialise le projet et authentifie l’utilisateur via GitHub OAuth2 |
| `env-guardian encrypt .env`     | Chiffre le fichier `.env` en `.env.gdn`                             |
| `env-guardian decrypt .env.gdn` | Déchiffre le fichier `.env.gdn` en `.env`                           |
| `env-guardian push`             | Push les secrets vers GitHub                                        |
| `env-guardian pull`             | Pull et déchiffre les secrets                                       |

---

### 4️⃣ Utilisation API Node.js

**Exemple de base :**

```javascript
const { encryptEnv, decryptEnv } = require('env-guardian-dragon');

encryptEnv('.env', 'my-secret-key')
  .then(() => console.log('Fichier chiffré !'))
  .catch(console.error);

decryptEnv('.env.gdn', 'my-secret-key')
  .then(() => console.log('Fichier déchiffré !'))
  .catch(console.error);
```

---

### 5️⃣ Serveur externe

**Chemin :** `/Server/index.js`

**Fonctions :**

* Gestion utilisateurs et tokens JWT
* Connexion MySQL avec tables créées automatiquement
* Redirection automatique depuis CLI pour GitHub OAuth2

**Démarrage serveur avec PM2 :**

```bash
pm2 start ./Server/index.js --name env-guardian-server
pm2 save
```

---

### 6️⃣ Structure du projet

```
/env-guardian-Oath
├── /Server               # Serveur Node.js
│   └── index.js
├── /bin
│   └── env-guardian.js   # CLI principale
├── /lib
│   ├── auth.js
│   ├── crypto.js
│   ├── cli.js
│   └── config.js
├── /src
│   └── commands          # Commandes CLI
├── .gitignore
├── .npmignore
├── package.json
└── README.md
```

---

### 7️⃣ Dépendances

* **CLI & Core :** `axios`, `bcrypt`, `commander`, `inquirer`, `libsodium-wrappers`, `node-machine-id`, `open`
* **Serveur :** `mysql2`, `dotenv`, `jsonwebtoken`

---

### 8️⃣ Bonnes pratiques

* Ne jamais versionner `.env` ou `/Server`
* Toujours valider vos `.env` avec `schema-forge`
* Mettre à jour régulièrement `env-guardian-dragon` pour bénéficier des derniers correctifs de sécurité

---

### 9️⃣ FAQ

**Q : Est-ce compatible iPhone / iSH ?**
R : Oui, Node.js >=16 et PM2 permettent de faire tourner le serveur 24/7.

**Q : Puis-je synchroniser plusieurs développeurs ?**
R : Oui, via `push` et `pull` sur GitHub Secrets.

---

### 10️⃣ Contributions

* Forkez le dépôt GitHub
* Créez une branche `feature/ma-fonctionnalité`
* Soumettez une Pull Request




### plus d’infos 


[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mauricio%20Tukss-blue?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mauricio-tukss)
