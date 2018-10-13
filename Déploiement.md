
# Déploiement
Mettre en place sur le serveur de "production" un dépôt Git permettant de simplifier le déploiement de l'application à l'aide d'une *hook* Git.

## Mise en place

```bash
poweruser@menufinder $ cp ~/www/app/index.php ~/www/index.php.bak # On sait jamais...
```

### Installation PostGIS
:bangbang: **TODO** :bangbang: <br>
Demander s'il est possible de modifier le container Postgres et compiler PostGIS dans les instructions du Dockerfile comme [ici](https://github.com/appropriate/docker-postgis/blob/f6d28e4a1871b1f72e1c893ff103f10b6d7cb6e1/10-2.4/alpine/Dockerfile).<br>
Si non, installer Postgres et PostGIS dans le container du serveur web (alors vérifier s'il est possible de désactiver le mapping avec le container Postgres sur le port 5432 ou alors utiliser un autre port pour le serveur Postgres "local").

### Dépôt de déploiement
Créer un [dépôt "nu" (*bare*)](http://www.saintsjd.com/2011/01/what-is-a-bare-git-repository/) sur le container :
```bash
poweruser@menufinder $ git init --bare ~/menufinder.git
poweruser@menufinder $ touch ~/menufinder.git/hooks/post_receive
poweruser@menufinder $ chmod 775 ~/menufinder.git/hooks/post-receive
```
Puis copier le contenu de [ce fichier](https://gist.github.com/JoeCrescoll/c1930cbeecc8811b4c8ba34e6f127b8b) dans ``~/menufinder.git/hooks/post-receive``

### Ajouter le dépôt de déploiement en local
```
user@host $ git remote add production ssh://poweruser@srvz-webapp.he-arc.ch:2256/home/poweruser/menufinder.git`
user@host $ git push -u production master
```

### Premier push
Il peut être nécessaire d'ajuster quelques "trucs" lors du premier push sur le dépôt de déploiement (DocumentRoot Nginx, ``.env``, permissions, générer la clé d'application Laravel, etc). Voir [ici](https://github.com/HE-Arc/webapp-server/blob/master/files/laravel/README.md).

- DocumentRoot Nginx : ``/home/poweruser/www/app/public``
- Voir [variables d'environnement](#variables-denvironnement) pour la configuration du ``.env``

### Solution de secours
Il est aussi possible de cloner le projet directement depuis le serveur, mais il faut dans ce cas ajouter une clé de déploiement sur le dépôt GitHub

Générer la paire de clés publique/privée avec :
```bash
poweruser@menufinder $ ssh-keygen -o
```
Puis copier la clé publique généré (par défaut ``~/.ssh/id_rsa.pub``) sur le dépôt GitHub (Settings -> Deploy keys).
Ensuite cloner depuis le serveur :
```bash
poweruser@menufinder $ git clone git@github.com:HE-Arc/menu-finder.git
```

## Petits trucs
Pour se connecter facilement en SSH au container, ajoutez ceci au fichier ``~/.ssh/config`` :
```
host menufinder-webapp
    hostname srvz-webapp.he-arc.ch
    user poweruser
    port 2256
```
Puis se connecter avec :
```bash
user@host $ ssh menufinder-webapp
```

### Variables d'environnement
```bash
poweruser@menufinder $ echo $GROUPNAME # DB name, DB user
poweruser@menufinder $ echo $POSTGRES_HOST
poweruser@menufinder $ echo $POSTGRES_PASS
```

### Schémas PostgreSQL
Nom des schémas : 
* menufinder
* production
* test

### Connexion au client PostgreSQL
```sql
poweruser@menufinder $ psql -U $GROUPNAME -h $POSTGRES_HOST $GROUPNAME
menufinder=> SET search_path TO production; -- Ou menufinder ou test
menufinder=> \dt -- SHOW TABLES en MySQL
menufinder=> SELECT * FROM users;
```
