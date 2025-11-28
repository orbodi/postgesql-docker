**Projet PostgreSQL (Docker)**

Ce dépôt contient une configuration Docker Compose pour lancer une instance PostgreSQL et pgAdmin pour administration.

**Prérequis**
- **Docker**: installé et en fonctionnement.
- **Docker Compose**: soit la commande `docker-compose`, soit le plugin `docker compose`.

**Fichiers importants**
- **`docker/docker-compose.yml`**: définition des services PostgreSQL (`db`) et pgAdmin (`pgadmin`).

**Démarrage**
- Ouvrir PowerShell et lancer les services depuis le dossier `docker`:

```powershell
cd docker
docker-compose up -d
# ou
docker compose up -d
```

- Le service PostgreSQL est exposé sur le port `5432` et pgAdmin sur `8080`.

**Se connecter à PostgreSQL**
- Utiliser `docker-compose exec` (depuis le dossier `docker`):

```powershell
docker-compose exec db psql -U postgres
```

- Ou exécuter `psql` directement dans le conteneur (nom du conteneur: `postgres-db`):

```powershell
docker exec -it postgres-db psql -U postgres
```

- Identifiants par défaut (définis dans le compose):
  - **Utilisateur**: `postgres`
  - **Mot de passe**: `postgres`
  - **Base**: `mydb`

**Accéder à pgAdmin**
- Ouvrir un navigateur à `http://localhost:8080`
- Compte par défaut dans `docker/docker-compose.yml`:
  - **Email**: `admin@admin.com`
  - **Mot de passe**: `admin`
- Ajouter un serveur dans pgAdmin en utilisant l'hôte `db` (ou `localhost` si vous mappez les ports), port `5432`, et les identifiants ci-dessus.

**Arrêter et supprimer**
- Arrêter les services:

```powershell
cd docker
docker-compose down
# Pour supprimer aussi les volumes:
docker-compose down -v
```

**Données persistantes**
- Les données PostgreSQL sont stockées dans le volume `pgdata` (défini dans `docker/docker-compose.yml`).

**Dépannage rapide**
- Vérifier les logs:

```powershell
docker-compose logs -f db
```

- Si vous avez changé les ports ou les noms de conteneurs, adaptez les commandes ci-dessus.

---

Si vous voulez, je peux:
- ajouter un fichier `env.example` pour centraliser les variables d'environnement;
- documenter comment se connecter depuis une application locale (exemple de chaîne de connexion);
- créer des scripts PowerShell dans `docker/` pour démarrer/arrêter plus facilement.

Indiquez-moi ce que vous préférez faire ensuite.