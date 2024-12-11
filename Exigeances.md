# Introduction
L'idée de l'application est venu du fait qu'il manquait de moyens pour regrouper facilement des sportifs pour une séance. 
bien sur il n'est pas nécessaire d'avoir de téléphone ni d’application pour regrouper des gens.
Le sport étant l'une des activités les plus saines. Les vertus du sport sont nombreuses. Le fairplay, de dépassement de soi, la compétition, le bien être, les sensations fortes et bien d'autres encore...
Même si un sport est solitaire, certains peuvent préférer pratiquer ce sport à plusieurs pour des questions de sécurité, de plaisir, etc.

Puis l'idée a évoluée vers une idée où ça ne s'orienterait pas uniquement vers le sport mais aussi toutes sortes d'activités.

L'application sert à réunir des potentiels participants d’activités efficacement pour faire de pratiquer au sein d'un club et/ou autour d'une activité.
Il ne s'agit pas d'une application pour rencontrer des gens. 

# Fonctionnalités principales
## La recherche de joueurs 
L'utilisateur devra pouvoir poster des recherche de participants sur une page principale.
Une liste des activités sera accessible sur la page principale. Les activités seront d'abord liées à un club. 
Plus tard, il sera intéressant qu'une activité soit proposée aussi par lieux géographique.
Pour chaque recherche, l'utilisateur devra renseigner les informations suivantes : 
1. Une description
2. Un horaire de début
3. Une durée
4. Le nombre de joueurs recherchés.
5. Le niveau

### Une description
L'utilisateur pourra saisir une description. Ce ne sera pas une obligation.

### Horaire de début & durée
L'utilisateur aura pour obligation de renseigner un horaire et une durée d'activité.

### Le nombre de joueurs recherchés
L'utilisateur aura pour obligation de renseigner le nombre de joueurs recherchés pour l'activité.

### Le niveau
L'application proposera des niveaux par défaut pour les sports (pour aider les clubs)
Les clubs pourront définir des niveaux par défaut qui viendront écraser ceux par défaut dans l'application.
Les joueurs devront choisir plusieurs niveau parmi tous les niveaux proposés par le club.

### Historisation des recherches de joueurs
Les recherches de joueurs seront historisées si elles sont terminées. 
Par terminée, il est entendu qu'elles rentrent dans l'un des cas suivants : 
- L'horaire de la session + la durée de la session à dépassée l'heure actuelle.
- A définir ...

### Les filtres
L'utilisateur doit pouvoir filtrer par club, par niveau etc...

## Les notifications dans l'application
Les utilisateurs auront des notifications qu'ils pourront consulter dans l'application (et paramétrables) pour cas cas suivants par exemple : 
* Leur session de recherche est pleine. 
* Pour leur session pleine, un joueur a annuler.
* ...

## Les paramètres utilisateurs
Il y aura toute une liste de menus qui seront détaillés dans les fonctionnalités secondaires.
En voici une liste : 
1. [Les informations personnelles](#Les-informations-personnelles)
2. [Les sports](#Les-sports)
3. [Les clubs de l'utilisateur](#Les-clubs-de-l'utilisateur)
4. [Historique des activités](#Historique-des-activités)
4. [Les réglages](#Les-réglages)
5. [Premium](#Premium)
6. [Faire un don](#Faire-un-don)
7. [Signaler un bug](#Signaler-un-bug)
8. [Signaler un utilisateur](#Signaler-un-utilisateur)
9. [Proposer une fonctionnalité](#Proposer-une-fonctionnalité)
10. [Les CGU (Conditions Générales d'Utilisation)](#Les-Conditions-Générales-d'Utilisation)
11. [Consulter mes données enregistrées](#Consulter-mes-données-enregistrées)
12. [Déconnexion](#Déconnexion)
13. [Supprimer son compte](#Supprimer-son-compte)

## La connexion
Les utilisateurs pourront utiliser des sites tiers [Facebook, Google, etc] pour s'inscrire/se connecter.

## La gestion des clubs
### Création d'un club
N'importe quel utilisateur pourra créer un club. Seulement, afin qu'un club puisse être actif, il faudra payer une somme par mois ou par an.

### Données liées à un club.
Un club se défini par un nom, une description, des sports, un lieu (position GPS?).

### Politique du club
Les gestionnaires de club pourront décider de créer un club public, semi privé ou privé. Un paramètre pourra être modifié et sera prit en compte instantanément.

### Gestion des administrateurs
Le créateur du club pourra rajouter des administrateurs s'il le souhaite. Et autant qu'il le souhaite.

### Gestion des sports
Les administrateurs pourront ajouter plusieurs sport au club.

### Gestion des niveaux
Les niveaux pour chaque sport auront une définition par défaut dans l'application. Les administrateurs pourront alors utiliser cette définition ou en redéfinir une nouvelle.

### Message en avant/News
IL y aura pour chaque club un écran des "news".
Les gestionnaires de club pourront envoyer un message à destination de leurs adhérents qui s'affichera sur le fil de recherche des joueurs.
Ce message pourrait être épinglé pour une durée en haut de la recherche de joueurs pour ce club. 
Il restera visible visible dans un écran des "news" du club éventuellement.
Les adhérents pourront "aimer" les news, et le commenter.

### Purge des joueurs
Les gestionnaires de club doivent avoir un moyen de purger leurs joueurs afin que si d'une année sur l'autre les joueurs ne ré-adhèrent pas, ils puisse les purger sans faire du cas par cas. (Éventuellement proposer d'ajouter une date de fin d'adhésion qui serait un paramètre par défaut).
ça peut être un QR-code proposé au club afin que lors de la ré adhésion, le joueur scan juste le code et sont adhésion dans l'application est prolongée.

### Suppression d'un club
La suppression d'un club sera définitive. Mais la demande ne sera pas instantanée. Dans un premier temps, les utilisateurs seront notifiés que le club auquel ils ont adhéré sera supprimé. Les joueurs ne pourront plus poster de nouvelle recherche de joueurs. Et au bout d'un certain laps de temps, le club sera définitivement supprimé.
Tout comme une demande de suppression de compte, la suppression d'un club supprimera toutes les données liées à ce club.

## Les messages privés
Afin que les joueurs puissent échanger s'ils le souhaitent sur des détails en privé. Il faudra un système de messagerie. La messagerie devra être chiffrée afin de respecter la vie privée des utilisateurs. 
**Dans un premier temps, la messagerie ne permettra pas d'envoyer des images, des gifs ou d'autres types de média.**

# Fonctionnalités secondaires
## Les informations personnelles
Dans les informations personnelles, l'utilisateur aura accès aux information qui le concerne et pourra modifier certaines d'entre elles.
Les informations personnelles sensibles ne seront pas accessibles par les autres utilisateurs. 
Les gestionnaires des clubs pourront par contre avoir accès a certaines informations concernant leurs adhérant.

### Les pseudo
Le pseudo est unique et obligatoire. Il sera non modifiable pour un certain temps. Peut être à long terme il sera modifiable après un laps de temps a définir.

### L'adresse mail
Une adresse mail ne pourra être associée qu'a un seul compte. Mais elle pourra être modifiée par l'utilisateur.

### Le nom et le prénom
Ce sera des informations obligatoires. Certains sites de réservations de créneaux de sport demandent un nom complet. L'utilisateur qui recherche des joueurs devra alors pouvoir avoir accès aux noms des joueurs pour réserver un créneau/terrain.

### La date de naissance
La date de naissance ne sera pas obligatoire. 

## Les sports
Il faudra lister le plus de sports possible. ça ne sera pas évident.
Si un club ou des utilisateurs ne trouvent pas le sport qu'ils souhaitent, alors ils auront, dans la liste des sport, une choix "Proposer un sport". Ils devront alors ajouter le titre du sport, une description, et proposer des niveaux par défaut si possible.
Les joueurs qui [adhèrent à un club](#Les-clubs-de-l'utilisateur) auront le sport de ce club automatiquement ajouté.
Si l'utilisateur ajoute un sport sans passer par un club, il devra définir son niveau selon les niveaux standard.

## Les clubs de l'utilisateur
Un utilisateur pourra créer un [club](#La-gestion-des-clubs). 
Un Utilisateur pourra adhérer à un club et le quitter.
La recherche des clubs se fera par nom, ou sur une carte éventuellement.
L'utilisateur devra saisir ses niveaux en fonction des niveaux proposés par club si elles existent, le cas échéant, en fonction des niveaux proposés par l'application.
L'utilisateur pourra, s'il le désire, enregistrer des paramètres par défaut pour une recherche de joueur dans ce club. Ainsi il aura juste a modifier la date et potentiellement la durée.

## Historique des activités

## Les réglages
Le menu réglages concerne tout ce qui touche aux paramètres de l'application. C'est a dire, les notifications etc.

## Premium
Le modèle Freemium est la solution la plus envisagée pour financer l'application. Voir [Modèle-Freemium](#Modèle-Freemium)

## Faire un don
L'utilisateur aura la possibilité de faire un don. Voir [Dons](#Dons)

## Signaler un bug
Il sera possible pour l'utilisateur de remonter un bug rencontré.

## Signaler un utilisateur
Il sera possible de signaler un utilisateur. Ce signalement peut être par rapport à son pseudo, le choix de ses mots etc...

## Proposer une fonctionnalité
L'utilisateur pourra proposer une fonctionnalités aux devs.

## Les Conditions Générales d'Utilisation
Les seront et doivent toujours être disponibles pour l'utilisateur.

## Consulter mes données enregistrées
L'utilisateur doit avoir accès aux données qui ont été collectées.

## Déconnexion
Déconnexion de l'utilisateur.

## Supprimer son compte
L'utilisateur doit pouvoir supprimer son compte. Cette action est irréversible et entraine une suppression de toutes ses données (messages, adhésions aux clubs, messageries privées avec d'autres joueurs, etc...)

# Financement de l'application
La réflexion sur le financement de l’application est primordiale afin de payer au moins les frais d'hébergement. l'idée n'est pas, dans un premier temps, de dégager des bénéfices.
Les axes de réflexion afin de financer l'application sont listés ci dessous

## 1. Dons
Une page de don sera créé dans les paramètres utilisateurs.

## 2. La création d'un club
La création d'un club pourrait couter un certain prix (à définir). On parle pour l'instant d'un prix de 5€ au mois. A voir si ça serai viable.

## 3. Modèle Freemium
Un modèle freemium est la solution la plus intéressante pour l'application. Y proposer des fonctionnalités "non-bloquantes" en gratuit et proposer des fonctionnalités payantes qui permettraient plus de libertés aux utilisateurs.

### La messagerie privée
Les utilisateurs pourraient avoir accès a un messagerie privée si ils sont en premium. Insérer une messagerie privée dans une base de donnée ajoute beaucoup de données et donc un certain prix pour l'espace en base. 

### Ajouter plusieurs joueurs à une partie.
On peut imaginer que dans l'utilisation gratuite de l'application, l'utilisateur ne pourrait ajouter que sa personne dans une recherche de joueurs. mais en version payante il pourrait ajouter plusieurs personnes dans la partie.

### La recherche de joueur 
Les utilisateurs ne pourraient poster qu'un certain nombre de recherche de joueur par club simultanément tant que celles ci sont ouvertes.

## 4. Pubs
La pub est un moyen que nous n’envisageons pas. C'est une pollution sonore et/ou visuelle qui n'a pas sa place dans une application fonctionnelle.
Cependant il est envisager de permettre à l'utilisateur de regarder un certain nombre de pubs afin d'avoir un accès freemium pour une durée déterminée.

## 5.Application Payante
Rendre un application totalement payante limiterai le nombre d'utilisateurs. Il existe des alternatives (certes moins pratiques) mais qui sont gratuites. 


# Axes de réflexion 
## Les bots
Il faut éviter le plus possible les bots. Pour se faire il faut se renseigner pour savoir comment éviter les bots.
   => Les captcha


# Évolutions possibles futures
## Club - Gestion des adhérents
Dans certains cas, il pourrait être intéressant de donner un "rôle" aux personnes ayant adhéré au club sur l'application. Comme faire une différence entre internes et externes. Et si dans des périodes où les terrains sont surbookés, les administrateurs auront la possibilité de restreindre certains rôles sur la réservation voire la désactiver.

## Activités par lieu géographique
Il pourrait être intéressant pour ceux qui pratiquent le sport hors club d'avoir une possibilité de trouver d'autres pratiquants. Par exemple pour de la course a pied, ou un match de beach volley, etc...
Il faudra trouver un moyen afin que les clubs ne ferment pas pour ouvrir de façon géographique. Car la fonctionnalité "Activités par lieu géographique" sera probablement gratuite.

## Compte pour parents
Il pourrait être intéressant de réfléchir à un compte pour les parents. Ainsi, les enfants n'auraient pas besoin d'avoir de compte.

## API avec des sites sportifs (Ten'up etc...)
Il pourrait être intéressant que les clubs puissent lier leurs créneaux à l'application, ainsi, l'application proposerait des créneaux disponible au lieu que l'utilisateur ait vérifier sur des sites tiers..

## A2F
L'authentification à deux facteurs peut être proposée afin que les utilisateurs puisse garder leurs compte en sécurité, qu'il n'y ait pas usurpation d'identité entre autre.


# Les informations utilisateurs
Il est primordial que les utilisateurs aient confiance en l'application. Quel que soit l'aspect, la sureté, la sécurités des informations, le fonctionnement, l'ergonomie, etc.
Les informations utilisateurs récupérées uniquement celles nécessaires et pas plus. Les utilisateurs pourront, si nécessaire ajouter d'autres informations comme leur N° de téléphone et adresse.