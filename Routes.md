La liste complète des routes disponibles est consultable sur le code dans le dossier routes

firstname, lastname, email, password, date_naissance, sexe

La liste complète des routes disponibles est consultable sur le code dans le dossier **routes**

## Gestion des utilisateurs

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

 * `user/child` :Création d'un utilisateur enfant par le parent
    * _firstname_*
    * _lastname_* 
    * _email_* 
    * _password_*
    * _date_naissance_*
    * _sexe_*
    * _role_ : Rôle enfant par défaut

 * `/user/child` :Récupérer tous les enfants associés à un parent   


 * `/user/child` :Supprimer un enfant de la liste  à partir de son identifiant

* `/user/cart` :Ajouter une carte bancaire du parent pour avoir accès aux ressources payantes  

* `/user` :Supprimer parent et ses enfants associés.  
    

## Gestion des songs

  * `/songs/` : Route de création d'un song
 
 * `/songs/` : récupérer tous les songs 

 * `/songs/play/:fileName` : Jouer un song    /:id

 * `/songs/:id` : Récupération d'un song à partir de son identifiant

   
## Gestion des factures  

 * post(`/bills/`) : Création d'un facture

 * get(`/bills/`) : Récupérer toutes les factures d'un utilisateur
 
 


_*information obligatoire_