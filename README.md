# 🎓 Op Space Platform - Version Vercel

![Op Space Logo](public/logo.jpg)

## 📖 Description

Plateforme de formation en ligne complète optimisée pour **déploiement Vercel**.

## 🚀 Déploiement Rapide

### 1. GitHub
```bash
# Extrayez le ZIP
unzip opspace-vercel.zip
cd opspace-vercel

# Poussez vers GitHub
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/VOTRE-USERNAME/opspace-platform.git
git push -u origin main
```

### 2. Vercel
1. Allez sur https://vercel.com/new
2. Importez votre dépôt GitHub
3. Ajoutez les variables d'environnement (voir `.env.example`)
4. Cliquez sur "Deploy"

### 3. Base de Données
- **Option A:** Utilisez Vercel Postgres (dans votre dashboard Vercel)
- **Option B:** Utilisez Supabase gratuit

Exécutez le script `database/init.sql` dans votre base de données.

### 4. Initialisation
Visitez `https://votre-app.vercel.app/api/init-db` une seule fois pour créer le Super Admin.

## 🔐 Connexion Initiale

- **Email:** samotechgpt@gmail.com
- **Mot de passe:** @sba-Trs40

⚠️ Changez ce mot de passe immédiatement !

## 📚 Documentation Complète

Voir **[VERCEL_DEPLOYMENT.md](VERCEL_DEPLOYMENT.md)** pour le guide complet étape par étape.

## ✨ Fonctionnalités

- ✅ Gestion utilisateurs (Super Admin, Admin, Formateur, Participant)
- ✅ Gestion cours et leçons
- ✅ Streaming live Jitsi
- ✅ Upload fichiers Firebase
- ✅ Quiz et évaluations
- ✅ Emails automatiques SendGrid

## 🛠️ Technologies

- **Framework:** Next.js 14
- **Hébergement:** Vercel (Serverless)
- **Base de données:** PostgreSQL (Vercel Postgres ou Supabase)
- **Stockage:** Firebase Storage
- **Emails:** SendGrid
- **Visio:** Jitsi Meet

## 📦 Structure

```
opspace-vercel/
├── pages/
│   ├── api/          # API Routes (Serverless Functions)
│   ├── _app.js       # Application wrapper
│   └── index.js      # Page d'accueil
├── lib/
│   ├── db.js         # Database utilities
│   ├── auth.js       # Authentication utilities
│   ├── email.js      # Email utilities
│   └── firebase.js   # Firebase config
├── public/
│   └── logo.jpg      # Logo Op Space
├── database/
│   └── init.sql      # Script d'initialisation DB
├── .env.example      # Variables d'environnement exemple
├── vercel.json       # Configuration Vercel
└── package.json
```

## 🔧 Développement Local

```bash
npm install
npm run dev
# Ouvrez http://localhost:3000
```

## 📞 Support

- Guide complet: [VERCEL_DEPLOYMENT.md](VERCEL_DEPLOYMENT.md)
- Vercel Docs: https://vercel.com/docs
- Next.js Docs: https://nextjs.org/docs

---

**Développé avec ❤️ pour Op Space | © 2024**
