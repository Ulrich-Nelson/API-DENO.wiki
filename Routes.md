La liste complète des routes disponibles est consultable sur le code dans le dossier routes

firstname, lastname, email, password, date_naissance, sexe

La liste complète des routes disponibles est consultable sur le code dans le dossier **routes**

### Gestion de l'utilisateur

  * `/register` : Ajoute un utilisateur en lisant les informations suivantes : 
    * _firstname_*
    * _lastname_* 
    * _email_* 
    * _password_*
    * _date_naissance_*
    * _sexe_*
    * _role_ : détermine le rôle de l'utilisateur Admin, parent et enfant (par défaut)

  * `/login` : Connecte un utilisateur en lisant les informations fournis : 
    * _email_* : email de l'utilisateur
    * _password_** : mot de passe de l'utilisateur

 * `/login` : Connecte un utilisateur en lisant les informations fournis : 
    * _email_* : email de l'utilisateur
    * _password_** : mot de passe de l'utilisateur

  * `/subscription` :souscription d'un utilisateur parent pour donner la possibilité aux enfants d'accéder aux ressources: 
    

  * `/user` :Editer le profil d'un utilisateur
    

 * `/user/off` :Déconnecter un utilisateur 
    

### Gestion des fichiers de code editable

  * `/file/upload` : Ajoute un utilisateur en lisant les informations suivantes : 
    * _filepath_* : emplacement local du fichier
    * _filename_* : nom du fichier

  * `/file/edit` : Edite le fichier et enregistre la nouvel version dans la base de données : 
    * _fileID_* : identifiant du fichier à modifier

  * `/file/delete` : Supprime un fichier de la base de données : 
    * _fileID_* : identifiant du fichier à supprimer

  * `/file/list` : Recupere les fichiers accessibles par l'utilisateur du dropbox

### Gestion des fichiers en lecture seulement

  * `/image/upload` : Ajoute un utilisateur en lisant les informations suivantes : 
    * _filepath_* : emplacement local du fichier
    * _filename_* : nom du fichier

  * `/image/delete` : Supprime un fichier de la base de données : 
    * _fileID_* : identifiant du fichier à supprimer

  * `/image/list` : Recupere les fichiers accessibles par l'utilisateur du dropbox


_*information obligatoire_