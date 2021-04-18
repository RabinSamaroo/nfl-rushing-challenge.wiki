# Framework Choice

### Front-End

Since there were no large requirements for the web page, I decided not to use a front-end framework. The minimum viable product of this application is 2 dropdowns, 1 text input, 2 buttons, and a table. I don't think these requirements need a front-end framework to be executed properly.

If I was to use a front-end framework, I would have used `vue`.

#### Tailwind CSS

Used an atomic CSS framework to make reduce the need to create custom css

### Back-End

#### Express.JS

`Express` is a lightweight server framework for javascript. I chose to use it because it makes getting a server running and handle routing incredibly easy.

#### mysql2

`mysql2` is used to communicate with the MySQL instance in the cloud.

#### Knex

SQL query builder with support for `mysql2` flavor. I initially planned to build each query using javascript strings but quickly realized the code looked much cleaner with using some kind of query builder