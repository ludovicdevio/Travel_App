# 🌍 Travel App - Application de Gestion de Voyages

Une application mobile moderne et complète pour planifier, organiser et suivre vos voyages. Construite avec React Native et Expo, elle offre une expérience utilisateur fluide avec support hors ligne, notifications intelligentes et authentification sécurisée.

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![Expo](https://img.shields.io/badge/Expo-~54.0-000020.svg)
![React Native](https://img.shields.io/badge/React%20Native-0.81.5-61DAFB.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9.2-3178C6.svg)

## 📋 Table des matières

- [Fonctionnalités](#-fonctionnalités)
- [Installation rapide](#-installation-rapide)
- [Architecture](#-architecture)
- [Structure du projet](#-structure-du-projet)
- [Technologies](#-technologies)
- [API Backend](#-api-backend)
- [Guide d'utilisation](#-guide-dutilisation)
- [Contribution](#-contribution)

## ✨ Fonctionnalités

### 🔐 Authentification

- Inscription et connexion sécurisées avec JWT
- Stockage sécurisé des tokens (Expo SecureStore)
- Gestion automatique du rafraîchissement des tokens
- Protection des routes authentifiées
- Validation des formulaires en temps réel

### 🗺️ Gestion des voyages

- **Création de voyages** : Ajoutez des voyages avec titre, destination, dates, description et photos
- **Organisation** : Filtrez par catégories (Tous, À venir, Passés, Favoris)
- **Recherche** : Recherche instantanée par titre ou destination
- **Galerie photos** : Support multi-photos avec sélection depuis la galerie ou appareil photo
- **Édition** : Modification et suppression de voyages

### 📱 Notifications

- Notifications push locales et distantes
- Rappels de voyage programmés
- Gestion des préférences de notifications
- Badge de compteur de notifications non lues
- Notifications interactives

### 🌐 Mode hors ligne

- **File d'attente intelligente** : Les actions sont mises en file quand hors ligne
- **Synchronisation automatique** : Sync dès la reconnexion
- **Cache local** : Données disponibles hors ligne
- **Indicateurs visuels** : Bannières de statut réseau
- **Sync manuel** : Option de synchronisation forcée

### 🎨 Interface utilisateur

- Design moderne avec thème clair/sombre automatique
- Animations fluides avec Reanimated
- Navigation par onglets intuitive
- Composants réutilisables et thématiques
- Retour haptique pour une meilleure UX

## 🚀 Installation rapide

### Prérequis

- Node.js 18+ et npm
- Expo Go app sur votre téléphone ([iOS](https://apps.apple.com/app/expo-go/id982107779) / [Android](https://play.google.com/store/apps/details?id=host.exp.exponent))

### Étapes d'installation

```bash
# 1. Cloner le projet
git clone <repository-url>
cd travelapp

# 2. Installer les dépendances
npm install

# 3. Configurer le backend
# Modifiez utils/env.ts avec l'URL de votre backend
export const config = {
  mockBackendUrl: 'http://VOTRE-IP:3000'
};

# 4. Lancer l'application
npx expo start

# 5. Scanner le QR code avec Expo Go
```

**Trouver votre IP locale** :

- Windows : `ipconfig`
- Mac/Linux : `ifconfig | grep "inet "`

### Scripts disponibles

```bash
npm start          # Démarrer le serveur de développement
npm run android    # Lancer sur Android
npm run ios        # Lancer sur iOS
npm run web        # Lancer sur Web
npm run lint       # Vérifier le code
```

## 🏗️ Architecture

### Structure applicative

```
┌─────────────────────────────────────┐
│         App Layout (_layout.tsx)     │
│  ┌───────────────────────────────┐  │
│  │   Auth Provider (Context)     │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │  Navigation Stack       │  │  │
│  │  │  - Login                │  │  │
│  │  │  - Tabs (Protected)     │  │  │
│  │  │  - Modals               │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

### Flux de données

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│   UI Layer   │ ───> │  API Service │ ───> │   Backend    │
│  (Components)│      │  (api.ts)    │      │   (REST)     │
└──────────────┘      └──────────────┘      └──────────────┘
       │                      │                      │
       v                      v                      v
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│   Contexts   │      │Offline Queue │      │  Responses   │
│  (Auth, etc) │      │(AsyncStorage)│      │    (JSON)    │
└──────────────┘      └──────────────┘      └──────────────┘
```

### Gestion de l'état

- **Contextes React** : AuthContext pour l'authentification globale
- **Hooks personnalisés** : useNotifications, useOffline, useColorScheme
- **AsyncStorage** : Persistance locale (queue offline, cache)
- **SecureStore** : Stockage sécurisé (tokens, credentials)

### Patterns utilisés

- **Context + Hooks** : État global centralisé
- **Repository Pattern** : Services pour l'accès aux données
- **Queue Pattern** : Gestion des actions offline
- **Guard Pattern** : Protection des routes authentifiées

## 📁 Structure du projet

```
travelapp/
├── app/                          # Écrans et navigation
│   ├── (tabs)/                   # Écrans avec navigation par onglets
│   │   ├── index.tsx            # Écran d'accueil
│   │   ├── trips.tsx            # Liste des voyages
│   │   ├── notification.tsx     # Centre de notifications
│   │   └── profile.tsx          # Profil utilisateur
│   ├── modal/                    # Modales
│   │   └── add-trip.tsx         # Formulaire d'ajout de voyage
│   ├── _layout.tsx              # Layout principal + Auth Guard
│   └── login.tsx                # Authentification
│
├── components/                   # Composants réutilisables
│   ├── ui/                      # Composants UI de base
│   ├── themed-text.tsx          # Texte thématisé
│   └── themed-view.tsx          # Conteneur thématisé
│
├── contexts/                     # Contexts React
│   └── auth-context.tsx         # Context d'authentification
│
├── hooks/                        # Hooks personnalisés
│   ├── use-notifications.ts     # Gestion des notifications
│   ├── use-offline.ts           # Gestion du mode hors ligne
│   └── use-color-scheme.ts      # Gestion du thème
│
├── services/                     # Services et logique métier
│   ├── api.ts                   # Client API REST
│   ├── notification.ts          # Service de notifications
│   └── offline.ts               # Queue et sync offline
│
├── utils/                        # Utilitaires
│   ├── auth.ts                  # Helpers d'authentification
│   └── env.ts                   # Configuration environnement
│
├── constants/                    # Constantes
│   └── theme.ts                 # Thème de l'application
│
├── assets/                       # Ressources statiques
│   └── images/                  # Images et icônes
│
├── app.json                      # Configuration Expo
├── package.json                  # Dépendances
└── tsconfig.json                 # Configuration TypeScript
```

## ️ Technologies

### Cœur

- **React Native** 0.81.5 - Framework mobile
- **Expo** ~54.0 - Plateforme de développement
- **TypeScript** 5.9.2 - Typage statique
- **Expo Router** ~6.0 - Navigation basée sur les fichiers

### UI & UX

- **React Navigation** 7.x - Navigation avancée
- **Expo Linear Gradient** - Dégradés
- **Expo Haptics** - Retour haptique
- **Expo Symbols** - Icônes natives iOS
- **Reanimated** 4.1 - Animations performantes

### Storage & Persistence

- **AsyncStorage** - Cache local
- **Expo SecureStore** - Stockage sécurisé
- **Expo FileSystem** - Système de fichiers

### Réseau & API

- **Axios** 1.13.2 - Client HTTP
- **NetInfo** - Détection réseau
- **JSON Web Token** - Authentification

### Médias

- **Expo Image** - Optimisation d'images
- **Expo Image Picker** - Sélection photos
- **Expo Location** - Géolocalisation

### Notifications & Monitoring

- **Expo Notifications** - Push & local notifications
- **Sentry React Native** - Monitoring d'erreurs

## 🔌 API Backend

### Endpoints requis

L'application nécessite un backend REST avec JWT authentication :

**Authentification**

```
POST /auth/register  - Inscription (name, email, password)
POST /auth/login     - Connexion (email, password)
POST /auth/refresh   - Rafraîchir le token
```

**Voyages**

```
GET    /trips        - Liste des voyages
GET    /trips/:id    - Détail d'un voyage
POST   /trips        - Créer un voyage
PUT    /trips/:id    - Modifier un voyage
DELETE /trips/:id    - Supprimer un voyage
```

**Upload**

```
POST /uploads        - Upload d'image (multipart/form-data)
```

### Format des données

```typescript
// Trip
interface Trip {
  id: string;
  title: string;
  destination: string;
  startDate: string; // ISO 8601
  endDate: string; // ISO 8601
  description?: string;
  image?: string; // URL
  photos?: string[]; // URLs
}

// Auth Response
interface AuthResponse {
  user: { id: string; email: string; name: string };
  tokens: { access: string; refresh: string };
}
```

## 📖 Guide d'utilisation

### Créer un compte

1. Lancez l'app et cliquez sur **"S'inscrire"**
2. Remplissez : Nom, Email, Mot de passe (min 8 caractères, 1 majuscule, 1 chiffre)
3. Cliquez sur **"Créer un compte"**

### Créer un voyage

1. Onglet **Trips** → Bouton **+**
2. Remplissez le formulaire :
   - Titre, Destination, Dates (YYYY-MM-DD)
   - Description (optionnel)
   - Photo de couverture et galerie
3. Cliquez sur **"Créer le voyage"**

### Tester le mode hors ligne

1. Créez un voyage normalement
2. Activez le **mode avion**
3. Créez un nouveau voyage → Il sera mis en queue
4. Désactivez le mode avion
5. Cliquez sur la bannière pour **synchroniser**

### Activer les notifications

1. Onglet **Notifications** → **"Activer les notifications"**
2. Acceptez les permissions
3. Programmez des rappels pour vos voyages

## 🐛 Résolution de problèmes

**"Unable to resolve module..."**

```bash
npx expo start -c  # Clear cache
rm -rf node_modules package-lock.json && npm install
```

**Erreur de connexion backend**

- Vérifiez l'URL dans `utils/env.ts`
- Assurez-vous que téléphone et PC sont sur le même WiFi
- Testez l'URL dans un navigateur

**L'app ne se charge pas**

- Vérifiez le réseau WiFi
- Désactivez VPN/pare-feu
- Essayez `npx expo start --tunnel`

## 🤝 Contribution

Toute contribution est la bienvenue !

### Comment contribuer

1. **Forkez** le projet
2. **Créez une branche** : `git checkout -b feature/ma-feature`
3. **Committez** vos changements : `git commit -m 'feat: ajout de ma feature'`
4. **Pushez** : `git push origin feature/ma-feature`
5. **Ouvrez une Pull Request**

### Standards

- ✅ Code en **TypeScript**
- ✅ Suivre **ESLint** (`npm run lint`)
- ✅ Commits format **Conventional Commits** (`feat:`, `fix:`, `docs:`)
- ✅ Tester localement avant de push

### Types de commits

```
feat(scope): nouvelle fonctionnalité
fix(scope): correction de bug
docs: mise à jour documentation
refactor: refactoring code
style: formatage
test: ajout de tests
```

## 📝 Licence

Ce projet est sous licence MIT.

## 👥 Auteur

**Ludovic MOYO** - Développeur principal

## 🔗 Liens utiles

- [Documentation Expo](https://docs.expo.dev/)
- [React Native](https://reactnative.dev/)
- [TypeScript](https://www.typescriptlang.org/)

---

Fait avec ❤️ par Ludovic MOYO
