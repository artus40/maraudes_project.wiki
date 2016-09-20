# Modules
## Utilisateurs

## Maraudes
Le module `maraudes` permet de gérer les maraudes. 
### Planification des maraudes
#### modèle `Maraude`

Par souci de clarté, la classe `Maraude` est plutôt destinée à la gestion de l'organisation des maraudes.

Les champs de données sont : 
- `date` : date de la maraude (requis)
- `heure_debut` : heure de début (requis)
- `heure_fin` : heure de fin. Peut être nul, lorsque ce champ est renseigné, cela veut dire que la maraude est terminée (et normalement le compte-rendu est rédigé)
- `referent` : personne qui est le fil conducteur, présente par défaut à toute maraude. Il est cependant possible de choisir un autre professionnel. (requis)
- `binome` : second professionnel pour cette maraude. Il ne peut jamais être le référent. (requis)

Enfin, deux méthodes sont importantes : 
- `est_terminee` : renvoie `True` si la maraude est terminée, c'est à dire si l'heure de fin est renseignée. *L'heure de fin est en effet automatiquement enregistrée lors de la finalisation du compte-rendu.*
- `est_passee` : indique si la maraude est passée. Si elle est passée mais n'est pas terminée, alors c'est que le compte-rendu n'est pas rédigé et que l'on est donc *en retard*

#### modèle `Planning`
La classe `Planning` permet de faciliter la plannification des maraudes. Chaque instance de la classe `Planning` représente un jour (`week_day`) et un `horaire` auxquels sont régulièrement programmées les maraudes.

La méthode de classe `get_planning` renvoie simplement l'ensemble des instances enregistrées de `Planning`. 
La méthode de classe `get_maraudes_days_for_month` renvoie les couples jour/horaire de chaque maraude pour le **mois et l'année** donnés.

### Rédaction des compte-rendus
L'intérêt du logiciel est de pouvoir rédiger les compte-rendus de maraude, c'est-à-dire l'ensemble des rencontres qui ont été réalisées dans le cadre d'une maraude. 
#### modèle `Rencontre`

#### modèle `CompteRendu`
`CompteRendu` est une classe proxy dédiée à la gestion des notes liées à une instance de `Maraude`.

## Sujets

## Notes

## Suivi