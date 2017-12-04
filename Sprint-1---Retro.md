* Pour générer des zip : https://kinolien.github.io/gitzip/
* Créer du seed pour remplir la BDD (utilisateurs) 
* Déplacer la partie Sequelize à la racine 
* Pour la config, pour la phase de développement, passer sur une sqlite 

```
{
  "development": {
    "dialect": "sqlite",
    "storage": "db/dev.sqlite"
  },
  "test": {
    "dialect": "sqlite",
    "storage": "db/test.sqlite"
  },
  "production": {
    "username": "root",
    "password": "root",
    "database": "bot_production",
    "host": "127.0.0.1",
    "dialect": "mysql"
  }
}

```

* Rajouter la database.sqlite dans le gitignore 
* Pour connecter sequelize, dans le bin/www 

```
const models = require('../server/models');
models.sequelize.sync().then(function() {
  server.listen(port);
  server.on('error', onError);
  server.on('listening', onListening);
});

```

* Retirer dans les routes l'utilisation de MySQL, tout passer _via_ des models Sequelize 
* Privilégier `Request` à `XMLHttpRequest`
* Les models doivent être au singulier 
* Utiliser mocha + chai pour créer un test qui vérifie à chaque fois si toutes les URL fonctionnent 
* Ne pas retirer l'affichage des erreurs sur la page d'erreur 
* Index.js : penser à test s'il y a une erreur avant de l'afficher 
* Créer une URL sur `site.tld/main`
* Dossier public : js + javascripts (1 seul dossier !)
* Pour le front les calls AJAX en (Fetch ou jQuery) 
* Pour renvoyer les informations suite à l'appel d'API côté serveur, il faut les renvoyer au format JSON et non déjà formatté en texte
* Retirer la durée de vie de la session 

* Pour la 404  

```
if connected
  a(href="/main/botilicious" class="btn orange") Retour à votre accueil
else 
  a(href="/" class="btn orange") Retour à l'accueil
```

