# SalesForceManager — Guide de déploiement
## Projet Firebase : gen-lang-client-0303597572

---

## ✅ ÉTAPE 1 — Récupérer les 3 clés manquantes

1. Aller sur https://console.firebase.google.com
2. Ouvrir le projet **gen-lang-client-0303597572**
3. ⚙️ **Paramètres du projet** (roue dentée en haut à gauche)
4. Onglet **"Vos applications"** → section **SDK Firebase**
5. Copier `apiKey`, `messagingSenderId`, et `appId`

Puis dans `index.html`, remplacer les 3 lignes marquées `← à compléter`.

---

## ✅ ÉTAPE 2 — Activer Email/Password

**Sur ta capture, Email/Password est désactivé. Il faut l'activer :**

1. Firebase Console → **Authentication** → **Sign-in method**
2. Cliquer sur **"Email/Password"**
3. **Activer** (premier toggle)
4. Sauvegarder

> Google est déjà activé ✅

---

## ✅ ÉTAPE 3 — Règles Firestore

Firebase Console → **Firestore** → **Règles** → Remplacer par :

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /clients/{docId} {
      allow read, write: if request.auth != null &&
        resource.data.uid == request.auth.uid;
      allow create: if request.auth != null &&
        request.resource.data.uid == request.auth.uid;
    }
    match /produits/{docId} {
      allow read, write: if request.auth != null &&
        resource.data.uid == request.auth.uid;
      allow create: if request.auth != null &&
        request.resource.data.uid == request.auth.uid;
    }
    match /ventes/{docId} {
      allow read, write: if request.auth != null &&
        resource.data.uid == request.auth.uid;
      allow create: if request.auth != null &&
        request.resource.data.uid == request.auth.uid;
    }
    match /appros/{docId} {
      allow read, write: if request.auth != null &&
        resource.data.uid == request.auth.uid;
      allow create: if request.auth != null &&
        request.resource.data.uid == request.auth.uid;
    }
    match /clotures/{docId} {
      allow read, write: if request.auth != null &&
        resource.data.uid == request.auth.uid;
      allow create: if request.auth != null &&
        request.resource.data.uid == request.auth.uid;
    }
  }
}
```

---

## ✅ ÉTAPE 4 — Index Firestore

Firebase Console → Firestore → **Index** → Créer ces index composites :

| Collection | Champ 1 | Champ 2 | Ordre 2 |
|-----------|---------|---------|---------|
| ventes    | uid (ASC) | date (DESC) | — |
| clients   | uid (ASC) | nom (ASC) | — |
| produits  | uid (ASC) | nom (ASC) | — |
| appros    | uid (ASC) | date (DESC) | — |
| clotures  | uid (ASC) | date (DESC) | — |

---

## ✅ ÉTAPE 5 — Déployer sur Firebase Hosting

```bash
# Installer Firebase CLI
npm install -g firebase-tools

# Se connecter
firebase login

# Dans le dossier SalesForceManager
cd SalesForceManager
firebase use gen-lang-client-0303597572

# Déployer
firebase deploy --only hosting
```

**URL finale :** https://gen-lang-client-0303597572.web.app

---

## 🔑 Résumé des 3 valeurs à trouver

Ouvrir ce fichier sur votre PC, chercher les lignes avec `← à compléter` :

```javascript
apiKey: "REMPLACER_ICI",
messagingSenderId: "REMPLACER_ICI",
appId: "REMPLACER_ICI"
```

Ces valeurs se trouvent dans :
**Firebase Console → ⚙️ Paramètres → Vos applications → Configuration**

---

## 📱 Installation PWA sur Android

Après déploiement :
1. Ouvrir l'URL dans Chrome
2. Menu Chrome → "Ajouter à l'écran d'accueil"
3. L'app s'installe avec le logo café
