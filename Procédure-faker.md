Faker est un module npm qui permet de générer des données aléatoires (fausses données qui ne serviront pas directement pour un projet). 
***

Le but de ce module est de générer des données qui permettront à la fois de tester certaines features d'un projet (par exemple: généré des données aléatoires pour une page d'inscription), faker permet également de push ces 'fausses données' sur github afin de pouvoir utiliser la base de données sans compromettre la sécurité des informations en base de donnée.
Exemple du code permettant de générer de fausses données avec faker : 
```'use strict';
var faker = require('faker');

module.exports = {
  up : function (queryInterface, Sequelize) {
    return queryInterface.bulkInsert('users', [{
      firstname: faker.name.firstName(),
      name: faker.name.lastName(),
      email: faker.internet.email(),
      password: faker.lorem.sentence(),
      dateofbirth: faker.date.recent(),
      address: faker.lorem.sentence(),
      zipcode: faker.lorem.sentence(),
      city: faker.lorem.sentence(),
      phone: faker.lorem.sentence(),
      CreatedAt: faker.date.recent(),
      UpdatedAt: faker.date.recent()
    }], {});
},

down: (queryInterface, Sequelize) => {
    return queryInterface.bulkDelete('Users', null, {});
  }
};
