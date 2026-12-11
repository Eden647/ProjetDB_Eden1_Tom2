# ProjetDB_Eden1_Tom2
# Projet CTF - Bases de données

**Module :** XTI107 - Bases de données 1  
**Auteurs :** Tom BALI et Eden  
**Partie 1 :** Modèle conceptuel de données

## 1. Présentation du projet

L'objectif de ce projet est de concevoir une base de données permettant à une association étudiante de cybersécurité d'organiser des compétitions de type CTF (Capture The Flag).

Lors de ces compétitions, les joueurs participent en équipe à différents événements et doivent résoudre des épreuves de cybersécurité pour gagner des points. Ils peuvent également débloquer des indices pour les aider à résoudre les épreuves.

Nous avons utilisé le logiciel Looping .

## 2. Modèle conceptuel de données (MCD)

<img width="1340" height="836" alt="Notre MCD" src="https://github.com/user-attachments/assets/1915a6af-d86f-44ce-a673-57f9c6c41fa4" /> 

## 3. Justification des choix de modélisation

### Participants et joueurs

Nous avons choisi de séparer les participants des joueurs afin de distinguer les informations communes à tous les utilisateurs des actions spécifiques aux joueurs.

L'association "est un" permet de relier chaque joueur à un participant sans répéter ses informations personnelles.

L'attribut role permet de différencier les joueurs des organisateurs.

### Gestion des équipes

Nous avons utilisé deux associations distinctes, "appartient" et "dirige", afin de différencier les membres d'une équipe de son capitaine.

Une équipe est composée de 1 à 5 joueurs et un joueur peut appartenir au maximum à une équipe.

Nous avons placé l'attribut date_rejoint dans l'association "appartient", car cette date concerne la relation entre le joueur et son équipe et non directement le joueur.

### Inscription aux événements

Nous avons choisi d'utiliser une association avec attributs entre les équipes et les événements, car une équipe peut s'inscrire à plusieurs événements et un événement peut accueillir plusieurs équipes.

Cette association permet de conserver la date d'inscription ainsi que le motif d'une éventuelle disqualification.

Ce choix permet de gérer les inscriptions indépendamment pour chaque événement, sans devoir dupliquer les informations des équipes.

### Organisation des événements et des épreuves

Nous avons distingué les associations "organise" et "redige" afin de différencier l'organisation d'un événement de la rédaction d'une épreuve.

Un participant peut ainsi organiser plusieurs événements et rédiger plusieurs épreuves.

Chaque événement propose au minimum une épreuve et chaque épreuve appartient à un seul événement.

La restriction de ces actions aux organisateurs constitue une règle métier supplémentaire à respecter.

### Domaines

Nous avons choisi d'utiliser une entité Domaine plutôt qu'un simple attribut dans l'entité Epreuves.

Cela permet de centraliser les domaines de cybersécurité, de faciliter leur réutilisation et d'éviter les différences d'écriture.

Le nom du domaine a été choisi comme identifiant, car il permet de distinguer les différents domaines sans ajouter un identifiant numérique supplémentaire.

### Soumissions

Nous avons choisi d'utiliser une entité Soumission plutôt qu'une association avec attributs entre Joueur et Epreuves.

En effet, un même joueur peut effectuer plusieurs tentatives pour une même épreuve.

L'utilisation d'un identifiant propre à chaque soumission permet de distinguer les différentes tentatives et de conserver leur historique, qu'elles soient réussies ou non.

Chaque soumission est associée à un seul joueur et à une seule épreuve.

### Indices

Nous avons choisi de représenter les indices par une entité distincte plutôt que de les intégrer directement dans l'entité Epreuves.

Cela permet à une épreuve de comporter zéro, un ou plusieurs indices sans limiter leur nombre.

Chaque indice appartient à une seule épreuve et possède un coût en points.

L'association "debloque" permet de connaître les indices débloqués par chaque équipe ainsi que leur date de déblocage.

Nous avons placé l'attribut date_debloque dans cette association, car plusieurs équipes peuvent débloquer le même indice à des moments différents.

### Score et classement

Nous avons choisi de ne pas créer d'entité Score ou Classement, car ces informations peuvent être calculées à partir des données existantes.

Le score d'une équipe correspond aux points obtenus grâce aux épreuves validées, auxquels sont retirés les points dépensés pour débloquer des indices.

Ce choix permet d'éviter le stockage de données redondantes et de limiter les risques d'incohérence.

## 4. Justification de la troisième forme normale (3FN)

Notre modèle a été conçu dans l'objectif de respecter les trois premières formes normales afin de limiter les redondances et les incohérences dans la base de données.

### Première forme normale (1FN)

Chaque attribut contient une seule valeur et chaque entité possède un identifiant permettant de distinguer ses occurrences.

Par exemple, les joueurs d'une équipe ne sont pas stockés sous forme de liste dans un attribut. Ils sont reliés à leur équipe par l'association "appartient".

Les indices et les soumissions sont également représentés individuellement.

### Deuxième forme normale (2FN)

Les attributs non identifiants dépendent de la totalité de leur identifiant.

Par exemple, la date d'inscription à un événement dépend à la fois de l'équipe et de l'événement concerné.

De la même manière, la date de déblocage d'un indice dépend à la fois de l'équipe et de l'indice.

Ces informations sont donc placées dans les associations correspondantes.

### Troisième forme normale (3FN)

Les attributs non identifiants ne doivent pas dépendre indirectement de leur identifiant par l'intermédiaire d'un autre attribut non identifiant.

Pour limiter ces dépendances, nous avons séparé les informations dans différentes entités :

- Les informations personnelles sont stockées dans Participants et ne sont pas répétées dans Joueur.
- Les domaines sont représentés par une entité indépendante.
- Les informations des événements ne sont pas répétées dans les épreuves.
- Les informations des épreuves ne sont pas répétées dans les soumissions.
- Les informations des indices ne sont pas répétées pour chaque équipe.

Les scores et les classements ne sont pas directement stockés puisqu'ils peuvent être calculés.

Ces choix permettent de limiter les redondances ainsi que les anomalies d'insertion, de modification et de suppression.

La vérification des dépendances fonctionnelles repose sur les règles métier retenues, notamment pour le résultat des soumissions.

## 5. Limites du modèle actuel

Certaines règles métier nécessitent des contraintes supplémentaires, notamment l'unicité des pseudos, des adresses mail et des noms des équipes, ainsi que l'appartenance du capitaine à son équipe.

La date de disqualification n'est pas encore représentée dans notre modèle. La conservation de l'équipe associée à une ancienne soumission en cas de changement d'équipe constitue également une limite.

## 6. Outils utilisés

- Looping : création du modèle conceptuel de données.
- GitHub : partage et stockage du projet.

## 7. Conclusion

Cette première partie nous a permis d'analyser les règles métier du sujet CTF et de les représenter sous la forme d'un modèle conceptuel de données.

Notre MCD servira de base pour la suite du projet, notamment la création du modèle logique de données et la mise en place de la base de données en SQL.

## 8. Auteurs

- Tom BALI
- Eden

EFREI - Année universitaire 2026-2027
 ajoutes juste cette image : a l'endroit demande
