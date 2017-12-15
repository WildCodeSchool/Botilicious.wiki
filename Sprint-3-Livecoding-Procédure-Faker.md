Comment déployer le module faker avec sa base de données : 
* se déplacer dans le dossier seeders, et créer un fichier JS 

`sequelize seed:create --name my-seed-file`


* introduire le module via la variable
 
`const faker = require('faker');`

***

* logique pour transformer dans le nouvel état : c'est à dire que c'est ici que les données à insérer dans la bdd seront transmises

`module.exports = {up : function (queryInterface, Sequelize) {`

***

* Dans le bout de code suivant, on indique quelle table de la bdd sera utilisée pour y inséré les données :
 
`return queryInterface.bulkInsert('users', [{`
      `firstname: faker.name.firstName(),`
      `name: faker.name.lastName(),`

Il s'agit ici de la table 'users' dans laquelle on va ajouté des données dans le champs 'firstname' et 'name'. C'est donc à ce moment qu'on utilise faker pour générer des données aléatoires selon le type de donnée que l'on souhaite (ici 'firstName()' et 'lastName()'). Pour la doc de faker, et avoir accès à toutes les différentes données possibles : [faker](https://www.npmjs.com/package/faker)

***

* On n'oublie pas de fermer la première fonction 'function (queryInterface, Sequelize)', ainsi que la deuxième avec son tableau 'queryInterface.bulkInsert('users', [{' : 

` }], {});`
`},`

***

* logique pour annuler les modifications : on peut si l'on souhaite enlever des ajouts en bdd ou même détruire la table ciblée. On n'oublie pas de fermer l'accolade du 'module.export'

`down: (queryInterface, Sequelize) => {`
    `return queryInterface.bulkDelete('Users', null, {});`
  `}`
`};`

***

* générer les données du fichiers avec la ligne de commande dans le terminal : 

`sequelize db:seed:all`
