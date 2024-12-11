# Documentation Technique
## API
### EndPoints par lots.
#### **Lot 1**
##### <ins>Common</ins>
###### <ins>/common/report - POST signaler</ins>

###### <ins>/common/notifications- GET notifications</ins>
Les différentes notifications.

##### <ins>Activitées [Home]</ins>
###### <ins>/activities/getOpenedActivities - GET de la liste des activités ouvertes répondant aux filtres</ins>

###### <ins>/activities/createActivity - POST création d'une proposition d'activité</ins>

###### <ins>/activities/editActivity - POST Modification d'une activité</ins>

###### <ins>/activities/deleteActivity - POST suppression d'une activité</ins>

###### <ins>/activities/joinActivity - POST S'ajouter a une activité</ins>

###### <ins>/activities/leaveActivity - POST Quitter une activitée</ins>

###### <ins>/activities/addParticipant- POST Ajouter un participant qui n'est pas soi meme </ins>

###### <ins>/activities/removeParticipant- POST retirer un participant qui n'est pas soi meme </ins>

###### <ins>/activities/getActivity - GET une activité (son détail + ses mps)</ins>

###### <ins>/activities/sendCommentary - POST Ajouter un commentaire à une activitée</ins>



##### <ins>Filtre activités</ins>

###### <ins>/activitiesFilters/getListClubs - GET Une liste des clubs auxquels le user adhère</ins>

###### <ins>/activitiesFilters/getListExistingActivities - GET Une liste des activitées proposées par le club</ins>

###### <ins>/activitiesFilters/getLevels - GET Une liste des niveaux pour l'activité / le club</ins>



##### <ins>filtres par defaut</ins>

###### <ins>/dafaultFilters/getListDefaultFilters - GET Une liste des filtres que j'ai créé par defaut</ins>

###### <ins>/dafaultFilters/createDefaultFilters - POST créer un filtre par defaut</ins>

###### <ins>/dafaultFilters/editDefaultFilters - POST modifier un filtre par defaut</ins>

###### <ins>/dafaultFilters/deleteDefaultFilters - POST supprimer un filtre par defaut</ins>



##### <ins>Messages privés</ins>

###### <ins>/privateMessages/getListConversation - GET Une liste des converstaions des MP & des Groupes</ins>

###### <ins>/privateMessages/getListMessages - GET Une liste Messages</ins>

###### <ins>/privateMessages/sendMessages - POST Un Message</ins>



##### <ins>Clubs</ins>

###### <ins>/club/createClub - POST Créer un club</ins>

###### <ins>/club/deleteClub - POST supprimer un club</ins>

###### <ins>/club/editClub - POST modifier un club</ins>

###### <ins>/club/editMember - POST modifier un membre</ins>

###### <ins>/club/removeMember - POST supprimer un membre</ins>

###### <ins>/club/invitMember - POST inviter un membre</ins>

###### <ins>/club/addMember - POST ajouter un membre</ins>

###### <ins>/club/applyToClub - POST postuler à un club.</ins>

###### <ins>/club/cancelApplyToClub - POST annuler postuler à un club.</ins>

###### <ins>/club/leaveClub - POST quitter un club.</ins>

###### <ins>/club/extendMembership - GET permet de récupérer un QR code(Ou lien, ou autre) sur demande des admins permet aux utilisateurs de prolonger leur adhésion</ins>



##### <ins>Utilisateur</ins>

###### <ins>/user/getPublicUserInformations - GET récupérer les informations publique d'un utilisateur</ins>

###### <ins>/user/getPrivateUserInformations - GET récupérer les informations privées d'un utilisateur</ins>

###### <ins>/user/createUser - POST création d'un utilisateur</ins>

###### <ins>/user/deleteUser - POST suppression d'un utilisateur</ins>

###### <ins>/user/editUser - POST modification d'un utilisateur</ins>

###### <ins>/user/editPasword - POST modification du mot de passe de l'utilisateur</ins>

###### <ins>/user/editMail - POST modification du email de l'utilisateur</ins>

###### <ins>/user/setPremium - POST L'utilisateur devient Premium (ou pas?)</ins>

###### <ins>/user/getSavedData - GET les données utilisateurs enregistrées</ins>

###### <ins>/user/singIn- POST connexion (POST car token)</ins>

###### <ins>/user/singOut- POST déconnexion (POST car token)</ins>

###### <ins>/user/forgotPassword - POST mot de passe oublié</ins>



##### <ins>Paramètres divers </ins>

###### <ins>/miscellaneousSettings/editNotifications- POST modification des nodification</ins>

###### <ins>/miscellaneousSettings/reportBug- POST Signaler un bug</ins>

###### <ins>/miscellaneousSettings/suggestImprovement - POST proposer une évolution</ins>






