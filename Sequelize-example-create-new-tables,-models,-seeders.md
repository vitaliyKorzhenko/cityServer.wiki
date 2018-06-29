use this 
https://gist.github.com/JoeKarlsson/ebb1c714466ae3de88ae565fa9ba4779

# Create models and migrations 
`sequelize model:create --name User --attributes first_name:string,last_name:string,bio:text`

`sequelize model:create --name Task --attributes title:string`

# Example add new column to table

`sequelize migration:create --name add-email-to-user`

## Code migration

`'use strict';`
`module.exports = {`
  `up: function (queryInterface, Sequelize) {`
    `queryInterface.addColumn( 'Users', 'email', Sequelize.STRING );`
  `},`

  `down: function (queryInterface, Sequelize) {`
    `queryInterface.removeColumn( 'Users', 'email' );`
  `}`
`};`


# Seeding your database

`sequelize seed:create --name my-seed-file`

## Code Seeders 

'use strict';

`module.exports = {`
  `up: function (queryInterface, Sequelize) {`
    `/*`
      `Add altering commands here.`
      `Return a promise to correctly handle asynchronicity.`

      `Example:`
      `return queryInterface.bulkInsert('Person', [{`
        `name: 'John Doe',`
        `isBetaMember: false`
      `}], {});`
    `*/`
  `},`

  `down: function (queryInterface, Sequelize) {`
    `/*`
      `Add reverting commands here.`
      `Return a promise to correctly handle asynchronicity.`

      `Example:`
      `return queryInterface.bulkDelete('Person', null, {});`
    `*/`
  `}`
`};`
# go go all seeders! 
sequelize db:seed:all
