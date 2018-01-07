* Welcome to the PictureMe wiki!
# Picture Me
## Description

Picture Me est une application de partage de photo.
Notre application permet d'échanger des images entre amis.

## Téléchargement

Notre application peut être télécharger via notre page GitHub du projet.
Lien de téléchargement : https://github.com/thithy19/PictureMe

## Documentation API REST

### Adresse : "/"
- Verbe HTTP : GET
- Ressource entrante:
  - Header HTTP:
    - email: Email    
    - password: String
- Ressource sortante: HTML

### Adresse : "/connexion"
- Verbe HTTP : POST
- Ressource entrante:
  - Header HTTP:
    - email: Email
    - password: String
- Ressource sortante: HTML

### Adresse : "/accueil"
- Verbe HTTP : POST
- Ressource entrante:
- Ressource sortante: HTML

### Adresse : "/mesamis"
- Verbe HTTP : GET
- Ressource entrante:
- Ressource sortante: HTML

### Adresse : "/mesinformations"
- Verbe HTTP : GET
- Ressource entrante:
- Ressource sortante: HTML

### Adresse : "/inscription"
- Verbe HTTP : GET
- Ressource entrante:
- Ressource sortante: HTML

### Adresse:"/inscription"
- Verbe HTTP : POST
- Ressource entrante:
    - name: String (nom de l'utilisateur à enregistrer)
    - email: Email (email de l'utilisateur à enregistrer)
    - pseudo: String (pseudo de l'utilisateur à enregistrer)
    - password: String (mot de passe de l'utilisateur à enregistrer)
-Ressource sortante: HTML

### Adresse : "/upload"
- Verbe HTTP : GET
- Ressource entrante:
- Ressource sortante: HTML

### Adresse : "/upload"
- Verbe HTTP : POST
- Ressource entrante:
    - title: String
    - image: String
- Ressource sortante: HTML