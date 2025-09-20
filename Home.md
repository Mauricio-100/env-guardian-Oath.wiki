[Chaine](https://whatsapp.com/channel/0029VbBaQAfFcowCJIwta42y)
# **Env-Guardian-Dragon Wiki**

<img width="1024" height="1024" alt="ChatGPT Image 20 sept  2025 à 12_33_20" src="https://github.com/user-attachments/assets/f474c69b-fd62-46fe-9dc5-6006f32a54e7" />

## 🏠 Accueil (Home)

**Bienvenue dans le wiki de env-guardian-dragon 🐉**

`env-guardian-dragon` est une **suite de sécurité pour vos variables d'environnement**, offrant :

* Chiffrement AES-256-GCM de fichiers `.env`
* Authentification GitHub OAuth2 pour contrôle d’accès
* CI/CD ready avec GitHub Actions
* CLI intuitive et API programmatique pour Node.js

📌 **Liens rapides** :

* [Documentation README](https://github.com/Mauricio-100/env-guardian-Oath/blob/main/README.md)
* [CHANGELOG](https://github.com/Mauricio-100/env-guardian-Oath/blob/main/CHANGELOG.md)
* [FAQ](https://github.com/Mauricio-100/env-guardian-Oath/blob/main/FAQ.md)

---

## 🚀 Installation

### Prérequis

* Node.js v16.x ou supérieure
* Compte GitHub

### Globale (recommandé)

```bash
npm install -g env-guardian-dragon
```

### Locale

```bash
npm install --save-dev env-guardian-dragon
```

---

## 🔑 Configuration GitHub OAuth

1. Crée une application OAuth sur GitHub :

   * Homepage URL : `https://github.com/mauriciotukss2/env-guardian`
   * Callback URL : `http://localhost:9999/callback`
2. Récupère le **Client ID** et **Client Secret**.
3. Initialisation dans CLI :

```bash
guardian init
```

> Entrer Client ID et Client Secret lorsque demandé.

---

## 🛠️ Utilisation

### Commandes principales

```bash
guardian init          # Authentification GitHub
guardian encrypt .env  # Chiffrement
guardian decrypt .env.gdn  # Déchiffrement
guardian sync          # Synchronisation d'équipe (bientôt)
```

### Workflow équipe

* Admin : initialise, ajoute secrets, chiffre `.env`
* Développeur : clone, installe, déchiffre `.env.gdn`

---

## ⚙️ CI/CD avec GitHub Actions

Exemple de workflow :

* Installer Node.js et env-guardian
* Déchiffrement `.env.gdn` via secret `GUARDIAN_MASTER_KEY`
* Lancer tests et build
* (Optionnel) Publication npm

---

## 🛡️ Sécurité

* **Chiffrement AES-256-GCM**
* **OAuth2 GitHub** pour accès sécurisé
* **Clés éphémères et tokens révoquables**
* **Audit log** (à venir)

---

## 📊 Comparaison

| Feature                | env-guardian 🚀 | dotenv | dotenv-vault | GitHub Secrets |
| ---------------------- | --------------- | ------ | ------------ | -------------- |
| Chiffrement End-to-End | ✅ AES-256-GCM   | ❌      | ✅            | ✅ (transit)    |
| Gestion Accès Équipe   | ✅ GitHub OAuth  | ❌      | ✅ Vault      | ✅              |
| Validation de Schéma   | ✅               | ❌      | ❌            | ❌              |
| API Programmatique     | ✅               | ✅      | ✅            | ✅              |

---

## 🤝 Contributing

* Fork → Clone → Branche → Modifs → Commit → Push → PR

---

## 📜 License

Licence MIT par Dragon 🐉.
Voir le fichier `LICENSE` pour plus de détails.
