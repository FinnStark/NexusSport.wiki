# EndPoints
## Common
### /common/report - POST signaler

### /common/notifications- GET notifications

## Activitées [Home]
### /activities/getOpenedActivities - GET de la liste des activités ouvertes répondant aux filtres

### /activities/createActivity - POST création d'une proposition d'activité

### /activities/editActivity - POST Modification d'une activité

### /activities/deleteActivity - POST suppression d'une activité

### /activities/joinActivity - POST S'ajouter a une activité

### /activities/leaveActivity - POST Quitter une activitée

### /activities/addParticipant- POST Ajouter un participant qui n'est pas soi meme 

### /activities/removeParticipant- POST retirer un participant qui n'est pas soi meme 

### /activities/getActivity - GET une activité (son détail + ses mps)

### /activities/sendCommentary - POST Ajouter un commentaire à une activitée



## Filtre activités

### /activitiesFilters/getListClubs - GET Une liste des clubs auxquels le user adhère

### /activitiesFilters/getListExistingActivities - GET Une liste des activitées proposées par le club

### /activitiesFilters/getLevels - GET Une liste des niveaux pour l'activité / le club



## filtres par defaut

### /dafaultFilters/getListDefaultFilters - GET Une liste des filtres que j'ai créé par defaut

### /dafaultFilters/createDefaultFilters - POST créer un filtre par defaut

### /dafaultFilters/editDefaultFilters - POST modifier un filtre par defaut

### /dafaultFilters/deleteDefaultFilters - POST supprimer un filtre par defaut



## Messages privés

### /privateMessages/getListConversation - GET Une liste des converstaions des MP & des Groupes

### /privateMessages/getListMessages - GET Une liste Messages

### /privateMessages/sendMessages - POST Un Message



## Clubs

### /club/createClub - POST Créer un club

### /club/deleteClub - POST supprimer un club

### /club/editClub - POST modifier un club

### /club/editMember - POST modifier un membre

### /club/removeMember - POST supprimer un membre

### /club/invitMember - POST inviter un membre

### /club/addMember - POST ajouter un membre

### /club/applyToClub - POST postuler à un club.

### /club/cancelApplyToClub - POST annuler postuler à un club.

### /club/leaveClub - POST quitter un club.

### /club/extendMembership - GET permet de récupérer un QR code(Ou lien, ou autre) sur demande des admins permet aux utilisateurs de prolonger leur adhésion



## Utilisateur

### /user/getPublicUserInformations - GET récupérer les informations publique d'un utilisateur

### /user/getPrivateUserInformations - GET récupérer les informations privées d'un utilisateur

### /user/createUser - POST création d'un utilisateur

### /user/deleteUser - POST suppression d'un utilisateur

### /user/editUser - POST modification d'un utilisateur

### /user/editPasword - POST modification du mot de passe de l'utilisateur

### /user/editMail - POST modification du email de l'utilisateur

### /user/setPremium - POST L'utilisateur devient Premium (ou pas?)

### /user/getSavedData - GET les données utilisateurs enregistrées

### /user/singIn- POST connexion (POST car token)

### /user/singOut- POST déconnexion (POST car token)

### /user/forgotPassword - POST mot de passe oublié



## Paramètres divers 

### /miscellaneousSettings/editNotifications- POST modification des nodification

### /miscellaneousSettings/reportBug- POST Signaler un bug

### /miscellaneousSettings/suggestImprovement - POST proposer une évolution






