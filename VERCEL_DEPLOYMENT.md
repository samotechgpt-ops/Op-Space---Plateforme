# 🚀 Guide de Déploiement Vercel - Op Space Platform

## 📋 Ce qui est inclus

Cette version est **optimisée pour Vercel** avec :
- ✅ Next.js 14 (framework recommandé par Vercel)
- ✅ API Routes (Serverless Functions)
- ✅ Configuration Vercel prête
- ✅ PostgreSQL compatible (Vercel Postgres ou Supabase)
- ✅ Toutes les APIs configurées

---

## 🎯 DÉPLOIEMENT EN 5 ÉTAPES

### Étape 1 : Préparation GitHub

```bash
# 1. Créez un dépôt GitHub vide sur github.com

# 2. Sur votre ordinateur, extrayez le ZIP
unzip opspace-vercel.zip
cd opspace-vercel

# 3. Initialisez Git et poussez vers GitHub
git init
git add .
git commit -m "Initial commit - Op Space Platform"
git branch -M main
git remote add origin https://github.com/VOTRE-USERNAME/opspace-platform.git
git push -u origin main
```

### Étape 2 : Configuration Base de Données

**Option A : Vercel Postgres (Recommandé)**

1. Allez sur https://vercel.com/dashboard
2. Créez un nouveau projet "Storage"
3. Choisissez "Postgres"
4. Notez la `DATABASE_URL`

**Option B : Supabase (Gratuit)**

1. Allez sur https://supabase.com
2. Créez un nouveau projet
3. Allez dans Settings > Database
4. Copiez la "Connection string" (mode Session)

### Étape 3 : Déploiement sur Vercel

1. **Connectez GitHub à Vercel**
   - Allez sur https://vercel.com/new
   - Cliquez sur "Import Git Repository"
   - Sélectionnez votre dépôt `opspace-platform`

2. **Configurez les Variables d'Environnement**
   
   Cliquez sur "Environment Variables" et ajoutez :

   ```
   DATABASE_URL=votre_url_postgresql
   JWT_SECRET=votre_secret_aleatoire_32_caracteres
   
   SENDGRID_API_KEY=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
   SENDGRID_FROM_EMAIL=noreply@opspace.dz
   SENDGRID_FROM_NAME=Op Space Platform
   
   TWILIO_SID=SK3827c4c12b0231d9ed3a91844e0bf252
   TWILIO_API_SECRET=2Ro1bkgUjkK4uhrlrpOpx1mZLt2DQTxM
   
   NEXT_PUBLIC_FIREBASE_API_KEY=AIzaSyDX8vOp6nCNjynX_3uiC6CdNR7qfOwGYAw
   NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=opspacedz.firebaseapp.com
   NEXT_PUBLIC_FIREBASE_PROJECT_ID=opspacedz
   NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=opspacedz.firebasestorage.app
   NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=1089467363944
   NEXT_PUBLIC_FIREBASE_APP_ID=1:1089467363944:web:f2540af9e70d202de801dd
   NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=G-92YLM4Q6TY
   
   NEXT_PUBLIC_JITSI_DOMAIN=meet.jit.si
   NEXT_PUBLIC_FRONTEND_URL=https://votre-app.vercel.app
   
   SUPER_ADMIN_EMAIL=samotechgpt@gmail.com
   SUPER_ADMIN_PASSWORD=@sba-Trs40
   ```

3. **Cliquez sur "Deploy"**
   - Vercel va construire et déployer automatiquement
   - Cela prend 2-3 minutes

### Étape 4 : Initialisation de la Base de Données

Une fois déployé, vous devez initialiser les tables :

**Option 1 : Via Script SQL**

Connectez-vous à votre base de données et exécutez ce script :

```sql
-- Créer les tables
CREATE TABLE IF NOT EXISTS users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  role VARCHAR(50) NOT NULL CHECK (role IN ('super_admin', 'admin', 'instructor', 'participant')),
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS courses (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  image_url TEXT,
  created_by INTEGER REFERENCES users(id),
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS course_instructors (
  course_id INTEGER REFERENCES courses(id) ON DELETE CASCADE,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  PRIMARY KEY (course_id, user_id)
);

CREATE TABLE IF NOT EXISTS course_participants (
  course_id INTEGER REFERENCES courses(id) ON DELETE CASCADE,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  enrolled_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (course_id, user_id)
);

CREATE TABLE IF NOT EXISTS lessons (
  id SERIAL PRIMARY KEY,
  course_id INTEGER REFERENCES courses(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  order_index INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS live_streams (
  id SERIAL PRIMARY KEY,
  lesson_id INTEGER REFERENCES lessons(id) ON DELETE CASCADE,
  room_name VARCHAR(255) UNIQUE NOT NULL,
  scheduled_at TIMESTAMP,
  started_at TIMESTAMP,
  ended_at TIMESTAMP,
  recording_url TEXT,
  status VARCHAR(50) DEFAULT 'scheduled' CHECK (status IN ('scheduled', 'live', 'ended', 'recorded')),
  screen_sharing_enabled BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS stream_participants (
  id SERIAL PRIMARY KEY,
  stream_id INTEGER REFERENCES live_streams(id) ON DELETE CASCADE,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  left_at TIMESTAMP,
  UNIQUE(stream_id, user_id)
);

CREATE TABLE IF NOT EXISTS stream_recordings (
  id SERIAL PRIMARY KEY,
  stream_id INTEGER REFERENCES live_streams(id) ON DELETE CASCADE,
  segment_url TEXT NOT NULL,
  segment_order INTEGER NOT NULL,
  duration INTEGER,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS files (
  id SERIAL PRIMARY KEY,
  course_id INTEGER REFERENCES courses(id) ON DELETE CASCADE,
  lesson_id INTEGER REFERENCES lessons(id) ON DELETE SET NULL,
  file_name VARCHAR(255) NOT NULL,
  file_type VARCHAR(100),
  file_size BIGINT,
  file_url TEXT NOT NULL,
  uploaded_by INTEGER REFERENCES users(id),
  uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS quizzes (
  id SERIAL PRIMARY KEY,
  lesson_id INTEGER REFERENCES lessons(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS quiz_questions (
  id SERIAL PRIMARY KEY,
  quiz_id INTEGER REFERENCES quizzes(id) ON DELETE CASCADE,
  question_text TEXT NOT NULL,
  question_type VARCHAR(50) DEFAULT 'multiple_choice',
  points INTEGER DEFAULT 1,
  order_index INTEGER DEFAULT 0
);

CREATE TABLE IF NOT EXISTS quiz_options (
  id SERIAL PRIMARY KEY,
  question_id INTEGER REFERENCES quiz_questions(id) ON DELETE CASCADE,
  option_text TEXT NOT NULL,
  is_correct BOOLEAN DEFAULT false,
  order_index INTEGER DEFAULT 0
);

CREATE TABLE IF NOT EXISTS quiz_submissions (
  id SERIAL PRIMARY KEY,
  quiz_id INTEGER REFERENCES quizzes(id) ON DELETE CASCADE,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  score INTEGER,
  total_points INTEGER,
  submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS password_reset_tokens (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  token VARCHAR(255) UNIQUE NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  used BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Créer le Super Admin
-- IMPORTANT : Remplacez le hash par celui généré avec bcrypt
INSERT INTO users (email, password, first_name, last_name, role) 
VALUES (
  'samotechgpt@gmail.com',
  '$2a$10$YourBcryptHashHere',  -- Vous devez générer ce hash
  'Super',
  'Admin',
  'super_admin'
) ON CONFLICT (email) DO NOTHING;
```

**Option 2 : Via API d'initialisation**

Créez un endpoint temporaire `/api/init-db.js` pour initialiser :

```javascript
// pages/api/init-db.js
import { query } from '../../lib/db';
import { hashPassword } from '../../lib/auth';

export default async function handler(req, res) {
  // IMPORTANT : Supprimez ce fichier après utilisation !
  
  try {
    // Créez le Super Admin
    const hashedPassword = hashPassword(process.env.SUPER_ADMIN_PASSWORD);
    
    await query(`
      INSERT INTO users (email, password, first_name, last_name, role) 
      VALUES ($1, $2, $3, $4, $5)
      ON CONFLICT (email) DO NOTHING
    `, [
      process.env.SUPER_ADMIN_EMAIL,
      hashedPassword,
      'Super',
      'Admin',
      'super_admin'
    ]);
    
    res.json({ success: true, message: 'Base de données initialisée' });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
}
```

Appelez cette API une fois : `https://votre-app.vercel.app/api/init-db`

### Étape 5 : Configuration Domaine Personnalisé (Optionnel)

1. Dans Vercel Dashboard, allez dans votre projet
2. Cliquez sur "Settings" > "Domains"
3. Ajoutez votre domaine : `opspace.dz`
4. Configurez les DNS selon les instructions Vercel
5. Mettez à jour `NEXT_PUBLIC_FRONTEND_URL` avec votre nouveau domaine

---

## ✅ Vérifications Post-Déploiement

1. **Testez la connexion**
   - Allez sur `https://votre-app.vercel.app/login`
   - Connectez-vous avec :
     - Email : samotechgpt@gmail.com
     - Mot de passe : @sba-Trs40

2. **Changez le mot de passe** immédiatement

3. **Testez les fonctionnalités**
   - Créer un utilisateur
   - Créer un cours
   - Upload un fichier
   - Créer un streaming

---

## 🔄 Mise à Jour de la Plateforme

Pour mettre à jour :

```bash
# 1. Faites vos modifications
git add .
git commit -m "Description des changements"
git push

# 2. Vercel déploie automatiquement !
```

---

## 📊 Monitoring & Logs

- **Logs en temps réel** : Dashboard Vercel > Votre projet > Logs
- **Analytics** : Dashboard Vercel > Analytics
- **Erreurs** : Dashboard Vercel > Logs > Filter: Errors

---

## 🆘 Résolution de Problèmes

### Build Failed
- Vérifiez les logs dans Vercel Dashboard
- Assurez-vous que toutes les dépendances sont dans `package.json`

### Database Connection Error
- Vérifiez que `DATABASE_URL` est correct
- Testez la connexion depuis votre ordinateur

### API Not Working
- Vérifiez les variables d'environnement
- Regardez les logs Vercel

### Emails Not Sent
- Vérifiez `SENDGRID_API_KEY`
- Vérifiez que votre email d'expéditeur est vérifié dans SendGrid

---

## 💡 Conseils

1. **Toujours tester localement d'abord**
   ```bash
   npm install
   npm run dev
   # Ouvrez http://localhost:3000
   ```

2. **Utilisez les Preview Deployments**
   - Chaque Push sur une branche crée un preview
   - Testez avant de merger vers main

3. **Configurez des Alertes**
   - Dashboard Vercel > Settings > Notifications

4. **Sauvegardez votre base de données régulièrement**

---

## 📞 Support

- Documentation Vercel : https://vercel.com/docs
- Support Vercel : https://vercel.com/support
- Documentation Next.js : https://nextjs.org/docs

---

**🎉 Votre plateforme Op Space est maintenant déployée sur Vercel !**
