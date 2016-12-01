Voici la liste des fonctionnalités prévues. Dans l'idéal, la version 1.0 devrait être atteinte avant l'été 2017.

Le développement est fortement dépendant des besoins de mon travail, le module `statistiques` par exemple **devra impérativement** être prêt pour le printemps 2017 afin de nous aider dans la réalisation du bilan annuel.

##version 0.1b
* ajout des modules `maraudes`, `sujets`, `notes`, `suivi`, `utilisateurs`, `website`

##version 0.2
* doit être utilisable au quotidien, les versions suivantes, jusqu'à la 1.0, ne devront pas casser la base de données

##version 0.4
* ajout du module `statistiques`

##version 0.6
* revoir l'organisation des modules:
    * isoler 'compte_rendu' à l'intérieur des maraudes
* Vigilance : aide-mémoire pour se rester attentif aux sujets qui nécessite une vigilance particulière. 
     * mettre/enlever un sujet de la liste vigilance
     * consultation facile (voire "passive") de la liste en début de maraude



##version 1.0
* écrire les tests (si possible, ne pas commencer au dernier moment...)

# Pour le futur

##version 2.0
* séparer les bases de données
    * crypter les données cliniques (see: https://django-cryptography.readthedocs.io/en/latest/)
    * faciliter la suppression de données particulières en cas de demande