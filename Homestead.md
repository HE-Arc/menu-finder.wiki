Afin d'avoir un environnement de développement uniforme, nous avons décidé d'utiliser [Homestead](https://laravel.com/docs/5.7/homestead) qui est la box [Vagrant](https://www.vagrantup.com/intro/index.html) officiel de Laravel.

## Mise en place d'Homestead
Testé sur Windows et Linux, avec la version 7.18.0 d'Homestead et en utilisant VirtualBox comme provider Vagrant.<br>
**NB: Sur Windows, les commandes ci-dessous ont été testées sur [Git Bash](https://gitforwindows.org/)**

1. [Téléchargez](https://www.vagrantup.com/downloads.html) et installez Vagrant.
2. Installez un [provider](https://www.vagrantup.com/docs/providers/) Vagrant tel que [VirtualBox](https://www.virtualbox.org/wiki/Downloads).
3. Installez la box Vagrant ```laravel/homestead```
    ```bash
    $ vagrant box add laravel/homestead
    ```
4. Installez Homestead en "global" en clonant le projet
    ```bash
    $ git clone https://github.com/laravel/homestead.git ~/Homestead
    $ cd ~/Homestead
    $ git checkout v7.18.0 # Pensez à vérifier si un tag plus récent est disponible sur GitHub
    $ bash init.sh         # Génère les fichiers de configuration d'Homestead
    ```
5. Éditez le contenu du fichier ```Homestead.yaml``` selon votre configuration désirée, notamment les champs ```folders```, ```sites``` et ```databases```.<br>
**Attention, au format des chemins du host sur Windows (```c:/path/to/project```, et PAS ```C:\path\to\project```)**. [Exemple avec format chemin host sur Windows](https://gist.github.com/JoeCrescoll/cdde0cea827c6f5c566230a7b62dbb92).
7. Modifiez votre fichier ```/etc/hosts```(ou ```C:\Windows\System32\drivers\etc\hosts``` sur Windows) et ajoutez-y les associations ```{IP de la box Homestead}  {nom de domaine}```. Par exemple:
   ```
   192.168.10.10                menu-finder.test
   192.168.10.10                foobar.test
   ```
   L'adresse IP de la box Homestead peut se trouver dans le fichier ```Homestead.yaml```.

**Note:** Si vous utilisez un TLD ``.localhost``, [Chrome refusera](https://github.com/laravel/homestead/issues/695) de se connecter à la box Vagrant à moins de spécifier le port 8000 dans l'adresse (par exemple ``http://menu-finder.localhost`` retournera une erreur ``ERR_CONNECTION_REFUSED``, mais ``http://menu-finder.localhost:8000`` fonctionnera).

## Commandes Vagrant
Toutes les commandes suivantes doivent être exécutées depuis le répertoire d'Homestead (```~/Homestead```).
* Démarrer la box
```vagrant up```
* Suspendre la box
```vagrant suspend```
* Arrêter la box
```vagrant halt```
* Statut de la box
```vagrant status```
* Accès shell (bash) sur la box:
 ```vagrant ssh```
 * Recharger le fichier de configuration ```Homestead.yaml```
 ```vagrant provision```
* Détruire la box
```vagrant destroy```

Pour exécuter des commandes Vagrant sur la box Homestead sans se soucier du répertoire de travail, [voir ici](https://laravel.com/docs/5.7/homestead#daily-usage).

### Installation de PostGIS pendant le provisioning de la box
Ajouter le contenu de [ce gist](https://gist.github.com/JoeCrescoll/d6e0628baa24c6fb8ffd258df90f0a6e) au fichier ```~/Homestead/after.sh``` (modifiez si nécessaire les variables ```db_name```, ```db_user``` et ```db_pass``` du script) et *reprovisionnez* la box. Voir [#7](../issues/7).

## Sources
* [Documentation Homestead](https://laravel.com/docs/5.7/homestead)
* [Laravel Homestead with Windows 10 Step by Step setup procedure with explanation](https://medium.com/@eaimanshoshi/i-am-going-to-write-down-step-by-step-procedure-to-setup-homestead-for-laravel-5-2-17491a423aa) par [Eaiman Shoshi](https://medium.com/@eaimanshoshi)