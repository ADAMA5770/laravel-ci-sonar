# CoursSN : partage de cours, avec analyse de code Jenkins et SonarQube

Plateforme où étudiants et professeurs partagent des cours, des TD et des examens. Le dépôt sert aussi d'exercice d'intégration continue : à chaque construction, Jenkins installe le projet, lance les tests et envoie le code à SonarQube.

Projet d'étude de Licence 3 Génie Logiciel (Groupe ISI, Dakar).

## Fonctions

- Inscription, connexion et profil avec photo
- Dépôt, recherche et filtre des documents par filière, type, niveau et année
- Téléchargement et note des documents
- Messagerie entre utilisateurs
- Notifications

## Technique

| Partie | Outils |
|---|---|
| `backend/` | PHP 8.2, Laravel 12, API REST, Sanctum, MySQL |
| `frontend/` | React 19, React Router, Axios, Vite |
| Intégration continue | `Jenkinsfile` (agent Windows), SonarQube |
| Déploiement | `Dockerfile`, `render.yaml` |

Le jeton SonarQube est dans les identifiants de Jenkins, pas dans le dépôt.

## Lancer

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Dans un autre terminal :

```bash
cd frontend
npm install
npm run dev
```

L'interface appelle `http://127.0.0.1:8000/api`. Pour une autre adresse, définir `VITE_API_URL`.
