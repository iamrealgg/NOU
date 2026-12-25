# NOU — Naissance d'Ordre Universel (version 0.1, phase 1)

## En place
Inscription, vérification e-mail, code NOU, connexion, 2FA, réinitialisation, appareils et journal,
profil avec photo, tableau de bord (objectifs, revenus déclarés, notifications), liste admin, export des données.

## Pas encore développé
IA, Academy, Business, E-commerce, Boost, Capital, Circulation, Community, paiements et abonnements,
WhatsApp, application Flutter, vérification par SMS. Aucun paiement n'est encaissé.
Aussi à faire : file de tâches, WebSockets, suppression de compte, stockage externe, monitoring.

## Avant ouverture au public
SMTP réel, déploiement testé, textes juridiques validés, audit de sécurité, restauration de sauvegarde testée.

## Lancer en local (PostgreSQL requis)
```bash
cd backend
pip install -r requirements.txt
export DATABASE_URL=postgresql+psycopg://USER:PASS@localhost:5432/nou
export SECRET_KEY=$(openssl rand -hex 32)
flask --app wsgi db upgrade && flask --app wsgi seed && flask --app wsgi run
# autre terminal
cd frontend && npm ci && npm run dev    # http://localhost:5173
```
Sans SMTP (développement), le code de vérification s'affiche dans le terminal de l'API.

## Tests
`TEST_DATABASE_URL=postgresql+psycopg://USER:PASS@localhost:5432/nou_test pytest` (base effacée à chaque test).
