### Créer un projet node-express, nommé ici testbdd
$ express testbdd --pug

$ cd testbdd

(éventuellement $ git init)


### Installer sequelize et sqlite
$ npm install --save sequelize

Installation de sqlite3 en global : 

$ sudo npm install --save -g sqlite3

-> saisissez votre mot de passe root à la demande

### Installer l'outil ligne de commande de sequelize
$ sudo npm install -g sequelize-cli


### Créer les dossiers propres à Sequelize (models, migrations, seeders et config)
$ sequelize init

Créer un dossier pour accueillir la base sqlite : 

$ mkdir db


### Créer les modèles de deux tables, **en anglais et au singulier**.
$ sequelize model:create --name User --attributes "firstname:string, lastname:string"

$ sequelize model:create --name Chatbot --attributes "name:string, description:string urlapi:string"

> Des fichiers User et Chatbot apparaissent dans le dossier models et migrations

### Changer la configuration des bdd
fichier 'config.json', dans le dossier config :

``` json
>   "test": {
>
>     "username": "root",
>
>     "password": "root",
>
>     "database": "database_development",
>
>     "host": "127.0.0.1",
>
>     "dialect": "mysql"
>
>   },
```

devient

> {
>
>   "development": {
>
> 	"dialect": "sqlite",
>
> 	"storage": "./db/dev.sqlite"
>
>   },


### Définir ses cardinalités ("associations" dans Sequelize) :
Dans le cas général (dans notre cas précis voir ci-dessous), préciser dans chaque modèle :

> (pour du 0,n) dans les deux sens
>
> ...
>
> 	associate: function(models) {
>
> 	  Chatbot.belongsToMany(models.User, {foreignKey:"chatbotId", through:"User_has_Chatbot"});
>
> 	}
>
> ...
>
> et
>
> ...
>
> 	associate: function(models) {
>
> 	  User.hasMany(models.Chatbot, {foreignKey:"userId", through:"User_has_Chatbot"});
>
> 	}
>
> ...


> (pour du 0,1)
>
> ...
>
> 	associate: function(models) {
>
> 	  Chatbot.belongsTo(models.User);
>
> 	}
>
> ...
>
> ...
>
> 	associate: function(models) {
>
> 	  User.hasOne(models.Chatbot);
>
> 	}
>
> ...

Dans notre cas, modifier models/user.js :
(changement après la première fermeture d'accolade } ligne 4)

>   var User = sequelize.define('User', {
>
>     firstname: DataTypes.STRING,
>
>     lastname: DataTypes.STRING
>
>   }, {
>
>     classMethods: {
>
>       associate: function(models) {
>
>        // associations can be defined here
>
>       }
>
>     }
>
>   });

à changer en :

'''   var User = sequelize.define('User', {

     firstname: DataTypes.STRING,

     lastname: DataTypes.STRING

   }**);**
 
   **User.associate = function(models) {**

     User.belongsToMany(models.Chatbot, {foreignKey:"userId", through:"User_has_Chatbot"});

   };
'''

Dans notre cas, modifier models/chatbot.js de la même manière:

>   }, {
>
>     classMethods: {
>
>       associate: function(models) {
>
>        // associations can be defined here
>
>       }
>
>     }
>
>   });

devient

>   }**);**

>   **Chatbot.associate = function(models) {**
>
>         Chatbot.belongsTo(models.User, {foreignKey:"chatbotId", through:"User_has_Chatbot"});
>
>       }




### Démarrer la création des tables basiques ("migration" dans Sequelize)

$ sequelize db:migrate


sortie :
> Sequelize CLI [Node: 8.9.0, CLI: 3.1.0, ORM: 4.23.1]

> WARNING: This version of Sequelize CLI is not fully compatible with Sequelize v4. https://github.com/sequelize/cli#sequelize-support

> Loaded configuration file "config/config.json".
>
> Using environment "development".
>
> sequelize deprecated String based operators are now deprecated. Please use Symbol based operators for better security, read more at http://docs.sequelizejs.com/manual/tutorial/querying.html#operators node_modules/sequelize/lib/sequelize.js:236:13
>
> == 20171128160626-create-user: migrating =======
>
> == 20171128160626-create-user: migrated (0.252s)
>
> == 20171128160934-create-chatbot: migrating =======
>
> == 20171128160934-create-chatbot: migrated (0.215s)



### Modifier bin/www :


> server.listen(port);


devient
(compléter la ligne)

> const models = require("../models");
>
> models.sequelize.sync().then(function () {
>
>   server.listen(port);
>
> });


Il faut lancer le serveur pour voir les Foreign Keys et tables de liaisons être créées.

> $ npm install

> $ node bin/www

# Optionnel :

### Pour vérifier quelles tables ont été générées par le module sequelize, en local dans le dossier db/ :
$ sqlite3 db/dev.sqlite

.schema
> puis 'Entrée'

résultat :
> CREATE TABLE `SequelizeMeta` (`name` VARCHAR(255) NOT NULL UNIQUE PRIMARY KEY, UNIQUE (`name`));
>
> CREATE TABLE `Users` (`id` INTEGER PRIMARY KEY AUTOINCREMENT, `firstname` VARCHAR(255), `lastname` VARCHAR(255), `createdAt` DATETIME NOT NULL, `updatedAt` DATETIME NOT NULL);
>
> CREATE TABLE `Chatbots` (`id` INTEGER PRIMARY KEY AUTOINCREMENT, `name` VARCHAR(255), `description` VARCHAR(255), `urlapi` VARCHAR(255), `createdAt` DATETIME NOT NULL, `updatedAt` DATETIME NOT NULL);
> CREATE TABLE `User_has_Chatbot` (`createdAt` DATETIME NOT NULL, `updatedAt` DATETIME NOT NULL, `userId` INTEGER NOT NULL REFERENCES `Users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE, `ChatbotId` INTEGER NOT NULL REFERENCES `Chatbots` (`id`) ON DELETE CASCADE ON UPDATE CASCADE, PRIMARY KEY (`userId`, `ChatbotId`));

.tables
> puis 'Entrée'

résultat :

> Chatbots    SequelizeMeta    Users



### On a rentré des données à partir du terminal pour voir :

> "> INSERT INTO Users VALUES (null, "Bob","Bob","2017-10-10 00:00:00", "2017-10-10 00:00:00");

> "> SELECT * FROM Users;

1|Bob|Bob|2017-10-10 00:00:00|2017-10-10 00:00:00


> INSERT INTO Chatbots VALUES (null, "Bot1","First bot", "http://localhost/", "2017-10-10 00:00:00", "2017-10-10 00:00:00");

> SELECT * FROM Chatbots;

1|Bot1|First bot|http://localhost/|2017-10-10 00:00:00|2017-10-10 00:00:00

.tables
> puis 'Entrée'

résultat :
Chatbots    SequelizeMeta    Users
