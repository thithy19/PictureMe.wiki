* Welcome to the PictureMe wiki!
# Picture Me
## Description

Picture Me est une application de partage de photo.
Notre application permet d'échanger des images entre amis.

## Téléchargement

Notre application peut être télécharger via notre page GitHub du projet.
Lien de téléchargement : https://github.com/thithy19/PictureMe

## Documentation API REST

**Adresse : _"/"_**
- Verbe HTTP : GET
- Ressource entrante:
  - Header HTTP:
    - email: Email    
    - password: String
- Ressource sortante: 
  - Response 200 + HTML

**Adresse : _"/connexion"_**
- Verbe HTTP : GET
- Ressource entrante:
- Ressource sortante: 
  - Response 200 + HTML si variable de session détruite
  - Response 404 si erreur de destruction de la variable de session

**Adresse : _"/connexion"_**
- Verbe HTTP : POST
- Ressource entrante:
  - Header HTTP:
    - email: Email
    - password: String
- Ressource sortante: 
  - Response 201 + HTML si user bien authentifié
  - Response 401 + HTML si user non authentifié

**Adresse : _"/accueil"_**
- Verbe HTTP : GET
- Ressource entrante:
- Ressource sortante:
  - Response 200 + HTML si les photos sont récupérées de la base de données
  - Response 404 + HTML si les photos ne sont pas récupérées de la base de données

**Adresse : _"/mesamis"_**
- Verbe HTTP : GET
- Ressource entrante:
- Ressource sortante:
  - Response 200 + HTML si les amis sont récupérées de la base de données
  - Response 404 + HTML si les amis ne sont pas récupérées de la base de données

**Adresse : _"/mesinformations"_**
- Verbe HTTP : GET
- Ressource entrante:
- Ressource sortante:
  - Response 200 + HTML si les informations sont récupérées de la base de données
  - Response 404 + HTML si les informations ne sont pas récupérées de la base de données

**Adresse : _"/inscription"_**
- Verbe HTTP : GET
- Ressource entrante:
- Ressource sortante:
  - Response 200 + HTML 

**Adresse:_"/inscription"_**
- Verbe HTTP : POST
- Ressource entrante:
    - name: String (nom de l'utilisateur à enregistrer)
    - email: Email (email de l'utilisateur à enregistrer)
    - pseudo: String (pseudo de l'utilisateur à enregistrer)
    - password: String (mot de passe de l'utilisateur à enregistrer)
-Ressource sortante:
  - Response 400 + HTML si une ou plusieurs ressources entrantes sont manquantes
  - Response 404 + HTML si l'user n'est pas crée pour diverses raisons (existe déjà, mot de passe de confirmation différente...)
  - Response 200 + HTML si l'user est correctement crée

**Adresse : _"/upload"_**
- Verbe HTTP : GET
- Ressource entrante:
- Ressource sortante:
  - Response 200 + HTML 

**Adresse : _"/upload"_**
- Verbe HTTP : POST
- Ressource entrante:
    - title: String
    - image: String
- Ressource sortante:
  - Response 404 + HTML si erreur lors de l'upload de la photo pour diverses raisons (aucune photo sélectionnée, photo non insérée dans la base de données, ...)
  - Response 200 + HTML si la photo est bien enregistrée

**Adresse : _"/photo/delete/:id"_**
- Verbe HTTP : DELETE
- Ressource entrante:
    - id: String
- Ressource sortante:
  - Response 404 + HTML si erreur lors de la suppression
  - Response 200 + HTML si la photo est bien supprimé

**Adresse : _"/photo/edit/:id"_**
- Verbe HTTP : PUT
- Ressource entrante:
    - id: String
- Ressource sortante:
  - Response 404 + HTML si erreur lors de la modification
  - Response 200 + HTML si la photo est bien modifié
