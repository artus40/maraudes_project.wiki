Installation
============

1. Créer un projet Django : `django-admin startproject project_name`

2. Renommer le fichier `project_name/settings.py` en `project_name/base_settings.py`

3. Copier les sources dans le dossier `project_name` nouvellement crée.

4. Copier les fichiers `settings.py` et `urls.py` du dossier `install` dans le dossier `project_name`

5. Créer un super-utilisateur : `python manage.py createsuperuser`

6. C'est parti, vous pouvez lancer l'application en local avec : `python manage.py runserver`