# 🚀 DÉMARRAGE RAPIDE - 5 MINUTES

## Étape 1 : GitHub (2 min)

```bash
# Extrayez le ZIP
unzip opspace-vercel.zip
cd opspace-vercel

# Initialisez Git
git init
git add .
git commit -m "Initial commit - Op Space Platform"

# Créez un repo sur GitHub puis:
git remote add origin https://github.com/VOTRE-USERNAME/opspace-platform.git
git push -u origin main
```

## Étape 2 : Base de Données (1 min)

**Option A : Vercel Postgres**
1. Dashboard Vercel → Storage → Create Database → Postgres
2. Copiez `DATABASE_URL`

**Option B : Supabase (Gratuit)**
1. https://supabase.com → New Project
2. Settings → Database → Connection string

## Étape 3 : Vercel Deploy (1 min)

1. https://vercel.com/new
2. Import votre repo GitHub
3. Ajoutez les variables d'environnement (copiez depuis `.env.example`)
4. Deploy!

## Étape 4 : Init DB (30 sec)

1. **Exécutez** `database/init.sql` dans votre DB
2. **Visitez** https://votre-app.vercel.app/api/init-db
3. **Supprimez** pages/api/init-db.js après

## Étape 5 : Connexion (30 sec)

https://votre-app.vercel.app/login

- Email: samotechgpt@gmail.com
- Password: @sba-Trs40

**⚠️ CHANGEZ CE MOT DE PASSE IMMÉDIATEMENT !**

---

## ✅ C'EST PRÊT !

**Documentation complète:** [VERCEL_DEPLOYMENT.md](VERCEL_DEPLOYMENT.md)
