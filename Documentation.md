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

Le compte-rendu d'une maraude consiste en la description des différentes rencontres qui ont pris place dans cette maraude.
Le modèle `Rencontre` représente la rencontre avec une ou plusieurs personnes. Une rencontre est une collection
d'instances du modèle `Observation`. Elle peut contenir aucune, une ou plusieurs observation(s).

Champs : 
- `maraude`: instance de `Maraude` qui contient cette rencontre
- `lieu`: clé vers le `Lieu` de la rencontre
- `heure_debut`
- `duree`: en minutes

Méthodes : 
- `groupe_ou_individu()`: renvoie 'Aucun', 'Individu' ou 'Groupe' selon le nombre d'observations liées.
- `get_sujets()`: renvoie la liste des instances de `Sujet` liées au observation de cette rencontre.

#### modèle `Observation(Note)`

Une observation est une classe héritant de `Note` (voir module `notes` plus bas).

#### modèle `CompteRendu`
`CompteRendu` est une classe proxy dédiée à la gestion des notes liées à une instance de `Maraude`.

Elle permet d'itérer sur l'ensemble des rencontres liées à l'instance de `Maraude`

Elle offre également quelques méthodes supplémentaires : 
- `rencontre_count()`: renvoie le nombre de rencontres liées.
- `observation_count()`: renvoie le nombre total d'observations liées aux rencontres.
- `get_observations(order='heure_debut', reverse=False)`: renvoie la liste des observations, triées selon le champ donné en 'order' (par défaut, 'heure_debut'). La liste peut être inversée en passant le paramètre `reverse` à `True`
- `as_list(order='heure_debut', reverse=False)`: renvoie la liste des rencontres.
- `as_dict(key_field="lieu")` : renvoie un dictionnaire contenant les tuples (rencontre, observations), triées selon
la valeur du champ donné par `key_field` (ce doit être un champ valide du modèle `Rencontre`).

## Sujets

Le module `sujets` est très élémentaire. Il définit le modèle `Sujet` qui représente une personne rencontrée dans le cadre des maraudes.

Pour le moment, il contient également les champs de données qui seront utilisés pour faire des études statistiques. Ceux-ci sont destinés à être déplacés vers le module `statistiques` lorsqu'il sera prêt.

## Notes

Le module `notes` est plus intéressant. Il offre une généralisation du concept de `Note` qui est utilisé par plusieurs modules (`maraudes`, `suivi`).

### modèle `Note`

Une `Note` est un court texte concernant un `Sujet`. La classe de base contient les champs : 
- `sujet` : instance de `Sujet` liée à cette note.
- `text` : texte de la note.
- `created_by`, `created_date`, `created_time` : auteur, date et heure de création.

Trois méthodes permettent aux classes héritant de `Note` de personnaliser la valeur des trois champs de création.
Il suffit de surcharger l'une ou l'ensemble des méthodes `note_author()`, `note_date()`, `note_time()` dans la classe enfant.

Deux autres méthodes permettent de gérer l'affichage des notes (voir les template tags) : 
- `note_bg_colors(self)`: doit renvoyer un tuple de longueur 2 contenant le nom de la couleur d'arrière plan puis le nom de la couleur d'arrière-plan des labels. La couleur doit être un nom valide de Bootstrap.
- `note_labels(self)`: doit renvoyer une liste d'objets qui seront convertis en labels bootstrap pour l'affichage de la note. 
Ces méthodes sont utilisées pour définir la valeur des attributes `bg_colors` et `labels`.

### Les formulaires

### Le mixin `NoteFormMixin`

### Les template tags

## Suivi