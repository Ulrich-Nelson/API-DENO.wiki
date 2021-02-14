La liste complète des routes disponibles est consultable sur le code dans le dossier routes

firstname, lastname, email, password, date_naissance, sexe

La liste complète des routes disponibles est consultable sur le code dans le dossier **routes**

## Gestion des utilisateurs

  * post(`/register`) : Ajoute un utilisateur en lisant les informations suivantes : 
    * _firstname_*
    * _lastname_* 
    * _email_* 
    * _password_*
    * _date_naissance_*
    * _sexe_*
    * _role_ : détermine le rôle de l'utilisateur Admin, parent et enfant (parent par défaut)

  * post(`/login`) : Connecte un utilisateur en lisant les informations fournis : 
    * _email_* : email de l'utilisateur
    * _password_** : mot de passe de l'utilisateur


  * post(`/subscription`) :souscription d'un utilisateur parent pour donner la possibilité aux enfants d'accéder aux ressources: 
    

  * put(`/user`) :Editer le profil d'un utilisateur
    

 * delete(`/user/off`) :Déconnecter un utilisateur   

 * post(`user/child`) :Création d'un utilisateur enfant par le parent
    * _firstname_*
    * _lastname_* 
    * _email_* 
    * _password_*
    * _date_naissance_*
    * _sexe_*
    * _role_ : Rôle enfant par défaut

 * get(`/user/child`) :Récupérer tous les enfants associés à un parent   


 * delete(`/user/child`) :Supprimer un enfant de la liste  à partir de son identifiant

* put(`/user/cart`) :Ajouter une carte bancaire du parent pour avoir accès aux ressources payantes  

* delete(`/user`) :Supprimer parent et ses enfants associés.  
    

## Gestion des songs

  * post(`/songs/`) : Créer un song
 
 * get(`/songs/`) : récupérer tous les songs 

 * get(`/songs/play/:fileName`) : Jouer un song    /:id

 *get(`/songs/:id`) : Récupération d'un song à partir de son identifiant

   
## Gestion des factures  

 * post(`/bills/`) : Création d'un facture

 * get(`/bills/`) : Récupérer toutes les factures d'un utilisateur
 
 


_*information obligatoire_