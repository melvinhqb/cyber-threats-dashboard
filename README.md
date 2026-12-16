# Cyber Threats Dashboard

Dashboard de surveillance des menaces cybernétiques avec interface React et API Node.js.

## 🎓 Contexte

Projet réalisé en dernière année à **CY Tech** (spécialité cybersécurité), dans le cours
**IA et cybersécurité**. Le cours était organisé comme une entreprise : des tâches successives,
et des étudiants répartis sur des rôles spécialisés.

L'équipe disposait d'une VM sur laquelle elle a monté une petite chaîne de surveillance :

| Brique | Outil | Rôle |
|---|---|---|
| Détection | [Wazuh](https://wazuh.com/) | Surveillance du réseau et des hôtes |
| Automatisation | [n8n](https://n8n.io/) | Workflows de traitement et de réponse (ex. blocage d'IP avec `ufw`) |
| Visualisation | **ce dépôt** | Liste des menaces enregistrées, déclenchement du blocage d'une IP |

J'ai pris en charge la création de ce dashboard, développé avec l'aide d'un assistant IA.

## 🚀 Installation et Configuration

### Prérequis

- Docker et Docker Compose

### Configuration des variables d'environnement

1. **Créer le fichier `.env`** à la racine du projet :
   ```bash
   cp .env.example .env
   ```

2. **Remplir les variables d'environnement** dans le fichier `.env` :

| Variable | Description |
|----------|-------------|
| `DB_HOST` | Adresse IP du serveur MySQL |
| `DB_USER` | Nom d'utilisateur MySQL |
| `DB_PASSWORD` | Mot de passe MySQL |
| `DB_NAME` | Nom de la base de données |
| `PORT` | Port du serveur backend |
| `N8N_WEBHOOK_URL` | URL du webhook n8n pour bloquer les IPs |

### Configuration de la base de données

Le projet nécessite un serveur MySQL/MariaDB avec une base de données et une table `cyber_threats`.

**Script SQL pour créer la table :**

```sql
-- Créer la base de données (adaptez le nom selon votre configuration)
CREATE DATABASE IF NOT EXISTS votre_base_de_donnees;
USE votre_base_de_donnees;

-- Créer la table cyber_threats
CREATE TABLE IF NOT EXISTS cyber_threats (
    id INT(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
    attacker_ip VARCHAR(50) NOT NULL,
    target_ip VARCHAR(50) DEFAULT 'unknown',
    attack_type VARCHAR(255) NOT NULL,
    tech_analysis TEXT,
    exec_summary TEXT,
    remediation TEXT,
    occurrences INT(11) DEFAULT 1,
    first_seen TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_seen TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_attacker_ip (attacker_ip),
    INDEX idx_attack_type (attack_type)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Description des colonnes :**
- `id` : Identifiant unique auto-incrémenté
- `attacker_ip` : Adresse IP de l'attaquant
- `target_ip` : Adresse IP cible (défaut: 'unknown')
- `attack_type` : Type d'attaque
- `tech_analysis` : Analyse technique (optionnel)
- `exec_summary` : Résumé exécutif (optionnel)
- `remediation` : Actions de remédiation (optionnel)
- `occurrences` : Nombre d'occurrences (défaut: 1)
- `first_seen` : Première apparition (timestamp automatique)
- `last_seen` : Dernière apparition (mise à jour automatique)

### Configuration n8n pour le blocage d'IP

Le dashboard inclut une fonctionnalité de blocage automatique d'IP via n8n. Pour l'activer :

1. **Installer et démarrer n8n** :
   ```bash
   npm install -g n8n
   n8n start
   ```

2. **Créer un workflow** avec un webhook déclencheur qui :
   - Reçoit les données POST avec `ip`, `threatId`, et `action`
   - Exécute la commande ufw pour bloquer l'IP :
     ```bash
     sudo ufw deny from <ip> to any
     ```

3. **Configurer l'URL du webhook** dans le fichier `.env` :
   ```env
   N8N_WEBHOOK_URL=http://localhost:5678/webhook/votre-webhook-id
   ```

4. **Exemple de workflow n8n** :
   - Webhook Trigger → Function Node (pour traiter les données) → Execute Command (ufw deny)

⚠️ **Sécurité** : Assurez-vous que n8n est sécurisé et que seules les IPs autorisées peuvent déclencher le blocage.

## 🏃‍♂️ Lancement du projet

### Avec les images publiées (recommandé)

Les images sont publiées sur GitHub Container Registry à chaque tag `X.Y.Z` :

- `ghcr.io/melvinhqb/cyber-threats-dashboard-backend`
- `ghcr.io/melvinhqb/cyber-threats-dashboard-frontend`

```bash
docker compose pull
docker compose up -d

# Une version précise plutôt que latest
TAG=0.1.0 docker compose up -d
```

### En construisant les images localement

```bash
docker compose up -d --build
```

### Accès aux services

- **Frontend** : http://localhost:8080 (Nginx, qui relaie `/api` vers le backend)
- **Backend API** : http://localhost:3001

### Arrêter les services

```bash
docker compose down
```

## 📁 Structure du projet

```
├── .github/workflows/
│   └── images.yml     # Build des images (PR, main) et publication sur ghcr.io (tags)
├── backend/           # API Node.js
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── frontend/          # Interface React/Vite
│   ├── Dockerfile     # Build Vite, puis service par Nginx (non root)
│   ├── nginx.conf
│   ├── package.json
│   ├── src/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── index.html
├── docker-compose.yml # Configuration Docker
├── .env              # Variables d'environnement (non commité)
└── .gitignore        # Fichiers ignorés par Git
```

## 🔧 Développement

### Backend uniquement

```bash
cd backend
npm install
npm start
```

### Frontend uniquement

```bash
cd frontend
npm install
npm run dev -- --host
```

## 🐳 Services Docker

- **backend** : API Node.js sur le port 3001 (utilisateur non root)
- **frontend** : application React compilée, servie par Nginx sur le port 8080 (utilisateur non root)

## 🔖 Versions

Créer un tag `X.Y.Z` (sans `v`) publie les images correspondantes :

```bash
git tag 0.1.0 && git push origin 0.1.0
```

## 📊 Fonctionnalités

- Dashboard des menaces cybernétiques
- Affichage des attaques par IP source/cible
- Comptage des occurrences
- Historique des apparitions
- **🛡️ Blocage automatique d'IP** : Bouton "Bloquer" qui déclenche un workflow n8n pour bloquer l'IP avec ufw