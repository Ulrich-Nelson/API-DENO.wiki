La liste complète des routes disponibles est consultable sur le code dans le dossier routes

firstname, lastname, email, password, date_naissance, sexe

La liste complète des routes disponibles est consultable sur le code dans le dossier **routes**

### Gestion de l'utilisateur

  * `/register` : Ajoute un utilisateur en lisant les informations suivantes : 
    * _username_* : nom d'utilisateur du nouveau compte
    * _email_* : email du nouvel utilisateur (voir [syntaxe](https://github.com/Flones/DropBox/wiki/Syntaxe))
    * _password_* : mot de passe de l'utilisateur (doit respecter certains critères de [syntaxe](https://github.com/Flones/DropBox/wiki/Syntaxe) et sera crypté avant d'être stocké)
    * _role_ : détermine le rôle de l'utilisateur Admin ou User(par défaut)

  * `/user/connexion` : Connecte un utilisateur en lisant les informations fournis : 
    * _email_* : email de l'utilisateur
    * _password_** : mot de passe de l'utilisateur

  * `/user/forgot` : Envoie un email à l'utilisateur qui a oublié son mot de passe, ce lien permet la réinitialisation du mot de passe : 
    * _email_* : email du compte dont le mot de passe est perdu

  * `/user/reset` : Modifie le mot de passe d'un utilisateur
    * _password_* : nouveau mot de passe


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