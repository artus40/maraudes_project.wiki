Créer un projet Django
----------------------

Voici la marche à suivre pour installer l'application. Si vous ne connaissez pas encore Django, la section [Création d'un projet](https://docs.djangoproject.com/fr/1.10/intro/tutorial01/#creating-a-project) de la documentation officielle Django pourra vous être utile.

1. Créer un nouveau projet grâce à Django 
> django-admin startproject project_name

2. Copier les sources à la racine du dossier `project_name` nouvellement créé.

3. Renommer le fichier `settings.py` créé par `django-admin` en `base_settings.py`. Vous pouvez choisir un autre nom, il faudra alors modifier la ligne d'import dans le fichier `settings.py` fourni dans les sources.

4. Déplacer les fichiers `settings.py` et `urls.py` à la racine des sources vers le dossier de configuration `project_name`. Écraser le fichier `urls.py` par défaut.  
__NB : Ces fichiers ne sont pas encore inclus dans la version beta, il faut les télécharger depuis le dépôt Github.__

Votre projet devrait maintenant ressembler à ceci :

```
project_name/  
    project_name/  
         base_settings.py  
         settings.py  
         urls.py
         ...
    maraudes/
    notes/
    suivi/
    sujets/
    utilisateurs/
    website/
    manage.py
    ...
```

Préparer la base de donnée
--------------------------

4. Préparer la migration
> python manage.py makemigrations maraudes suivi sujets notes utilisateurs website

5. Appliquer la migration
> python manage.py migrate

Créer un administrateur
-----------------------

5. Créer un super-utilisateur
> python manage.py createsuperuser

6. C'est parti, vous pouvez lancer l'application en local.
> python manage.py runserver

