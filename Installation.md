Installation
============

1. Créer un projet Django : `django-admin startproject project_name`

2. Renommer le fichier `project_name/settings.py` en `project_name/base_settings.py`. Vous pouvez choisir un autre nom, il faudra alors modifier la ligne d'import dans le fichier `settings.py` fourni dans les sources.

3. Copier les sources dans le dossier `project_name` nouvellement crée.

4. Déplacer les fichiers `settings.py` et `urls.py` à la racine des sources vers le dossier `project_name`. Écraser le fichier `urls.py` par défaut.

5. Créer un super-utilisateur : `python manage.py createsuperuser`

6. C'est parti, vous pouvez lancer l'application en local avec : `python manage.py runserver`