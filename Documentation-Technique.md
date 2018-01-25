# Sommaire
- [Langages et outils de développement](https://github.com/inst4nt/Instant/wiki/Documentation-Technique#1)
- [Hébergement](https://github.com/inst4nt/Instant/wiki/Documentation-Technique#2)
- [Rôles et permissions](https://github.com/inst4nt/Instant/wiki/Documentation-Technique#3)
- [Nom de domaine et marque](https://github.com/inst4nt/Instant/wiki/Documentation-Technique#4)
- [Plan de l'application](https://github.com/inst4nt/Instant/wiki/Documentation-Technique#6)
- [Routes API](https://github.com/inst4nt/Instant/wiki/Documentation-Technique#6)
  - [GET](https://github.com/inst4nt/Instant/wiki/Documentation-Technique#6get)
  - [POST](https://github.com/inst4nt/Instant/wiki/Documentation-Technique#6post)
  - [DELETE](https://github.com/inst4nt/Instant/wiki/Documentation-Technique#6delete)
  - [PATCH](https://github.com/inst4nt/Instant/wiki/Documentation-Technique#6patch)

## <a name="1"></a>Langages et outils de développement
- API : NodeJS avec ExpressJS et PassportJS
- Front : React Native
- Solutions Google Cloud Platform :
  - [API Cloud Vision](https://cloud.google.com/vision/?hl=fr)
- Trello pour la gestion de projet
- Git (Github, migration vers GitLab à planifier)
## <a name="2"></a>Hébergement
- Instances de développement hébergées sur [easyname.fr](https://www.easyname.fr/fr)
## <a name="3"></a>Rôles et permissions
<dl>
  <dt>Administrateur</dt>
  <dd>
    Peut administrer la plateforme<br>
    Peut valider les thèmes d'Instant
  </dd>

  <dt>Partenaire (modérateur)</dt>
  <dd>
    Peut modérer les photos<br>
    Peut modérer les membres<br>
    Peut proposer un thème d'Instant
  </dd>

  <dt>Membre</dt>
  <dd>
    Peut soumettre une photo<br>
    Peut visualiser les photos<br>
    Peut s'abonner aux autres membres
  </dd>
</dl>

## <a name="4"></a>Nom de domaine et marque
- DEV : http://dev.instant-app.net/
- PPD : http://ppd.instant-app.net/
- PROD : http://www.instant-app.net/

## <a name="5"></a>Plan de l'application
![Schéma](https://i.imgur.com/foXQwk5.png)

## <a name="6"></a>Routes API
Toutes les routes API ci dessous sont à considérer comme préfixées par l'URL du serveur d'API. 
L'appel à ces routes retournera systématiquement du JSON, et la page aura systématiquement le header `Content-Type: application/json`
### <a name="6get">GET
`/img/{id}` Retourne les informations liées à l'image ayant pour id `{id}`

`/user/{id}` Retourne les informations publiques liées à l'utilisateur ayant pour id `{id}`

`/me` Retourne les informations liées à l'utilisateur soumettant la requête. L'utilisateur qui soumet la requête est identifié par la présence dans le Header de la valeur liée à `X-AUTH-TOKEN`.
### <a name="6post">POST

Toutes les méthodes ci dessous requièrent l'utilisation dans le Header de `X-AUTH-TOKEN`.

`/newImg` Soumet une image dont les informations et paramètres sont passés dans la méthode POST

`/me` Édite le profil de l'utilisateur avec les informations et paramètres passés dans la méthode POST

`/comment/{id}` Soumet un commentaire lié à l'image dont l'id est `{id}`, et dont les informations et paramètres sont passés dans la méthode POST


### <a name="6delete">DELETE
### <a name="6patch">PATCH


