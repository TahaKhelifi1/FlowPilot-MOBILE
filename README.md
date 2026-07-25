# FlowPilot Mobile

Application mobile React Native / Expo pour FlowPilot, pensée pour piloter des projets, des sprints, des user stories, des tests et les rôles de l'équipe depuis une interface unique.

## Aperçu

FlowPilot Mobile fournit une expérience adaptée à plusieurs profils métier:

- Super Admin
- Développeur
- Testeur QA
- Product Owner
- Scrum Master

L'application gère l'authentification, la navigation par rôle, les tableaux de bord, les notifications, le profil utilisateur et les écrans de suivi projet.

## Captures d'écran

Les captures intégrées ci-dessous proviennent du lot de screenshots ajouté dans `assets/screenshots`.

### Super Admin

<img src="./assets/screenshots/WhatsApp%20Image%202026-05-13%20at%2013.53.57.jpeg" alt="Profil Super Admin" width="240" />

### Product Owner

<img src="./assets/screenshots/WhatsApp%20Image%202026-05-13%20at%2014.46.54.jpeg" alt="Tableau de bord Product Owner" width="240" />

### Utilisateurs

<img src="./assets/screenshots/WhatsApp%20Image%202026-05-13%20at%2013.53.58.jpeg" alt="Gestion des utilisateurs" width="240" />

### Développeur

<img src="./assets/screenshots/WhatsApp%20Image%202026-05-13%20at%2015.09.07.jpeg" alt="Tableau de bord Développeur" width="240" />

## Fonctionnalités

- Authentification complète avec login, inscription, mot de passe oublié et réinitialisation
- Sélection et routage par rôle
- Tableaux de bord dédiés selon le profil connecté
- Gestion du profil, thème, sécurité et notifications
- Suivi de projets, sprints, stories, tests, rapports et journaux
- Persistance locale de session et gestion d'état avec Zustand
- Intégration API via Axios et communication temps réel via Socket.IO quand nécessaire

## Stack technique

- Expo 54
- React Native 0.81
- React 19
- TypeScript
- Expo Router et React Navigation
- Zustand
- Axios
- NativeWind / Tailwind CSS
- AsyncStorage, Secure Store, Notifications, Auth Session

## Structure du projet

```text
FlowPilot-mobile/
├── App.tsx
├── app.json
├── assets/
│   ├── images/
│   └── screenshots/
├── src/
│   ├── components/
│   ├── config/
│   ├── constants/
│   ├── context/
│   ├── hooks/
│   ├── navigation/
│   ├── screens/
│   ├── services/
│   ├── types/
│   └── utils/
└── README.md
```

## Prérequis

- Node.js récent
- npm
- Expo CLI via `npx`
- Backend FlowPilot accessible depuis l'app mobile

## Installation

```bash
npm install
```

## Configuration

Créez ou adaptez votre fichier `.env` avec l'URL du backend:

```env
EXPO_PUBLIC_API_URL=http://127.0.0.1:8000
```

Si vous utilisez OAuth ou d'autres intégrations, ajoutez également les identifiants requis par votre environnement.

## Démarrage

```bash
npm start
```

Raccourcis utiles:

```bash
npm run android
npm run ios
npm run web
npm run lint
```

## Backend

L'application mobile attend un backend FlowPilot actif. En développement local, démarrez l'API avant de tester les écrans connectés.

Exemple Windows PowerShell:

```powershell
.venv\Scripts\activate
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

## Flux principaux

1. Connexion utilisateur et persistance de session
2. Navigation vers le tableau de bord correspondant au rôle
3. Consultation des projets, sprints, stories, tests et rapports
4. Gestion du profil, des notifications et de la sécurité

## Rôles pris en charge

| Rôle          | Usage                                      |
| ------------- | ------------------------------------------ |
| Super Admin   | Administration complète de la plateforme   |
| Développeur   | Suivi des tâches, sprints et notifications |
| Testeur QA    | Exécution et suivi des tests               |
| Product Owner | Pilotage produit, projets et user stories  |
| Scrum Master  | Coordination et suivi agile                |

## Scripts disponibles

| Script            | Description                     |
| ----------------- | ------------------------------- |
| `npm start`       | Lance Expo                      |
| `npm run android` | Ouvre l'application sur Android |
| `npm run ios`     | Ouvre l'application sur iOS     |
| `npm run web`     | Lance la version web            |
| `npm run lint`    | Vérifie la qualité du code      |

## Remarques

- Les écrans et la navigation sont organisés dans `src/navigation` et `src/screens`.
- Les appels API sont regroupés dans `src/services`.
- Les thèmes, rôles et constantes sont centralisés dans `src/constants` et `src/config`.
