# Stack

## Front

* Pug -> HTML
* JS + jQuery
* React (partiel)


***


## BDD

* dev : SQLite
* prod : MySQL


***


## Back / Middle

* Node + Express
* modules React sur serveur Node
* Webpack, Babel pour lier les deux


***

## Modules (entre autres) :
* sequelize, express-sessions, nodemailer, validator
* Utilitaires :
  * eslint
  * brcrypt (installé, implémentation à venir)
  * lodash, faker
  * axios, request

# Design patterns

## (Pseudo-)Adaptateur / *Adapter*, uniquement pour des API renvoyant du JSON
Une base est fonctionnelle :
* Liste de parametres pour la requete
* Liste de parametre pour la reponse
* Une fonction qui parse cette dernière liste pour extraire des données du JSON reçu
A décelopper : accepter toute API

## Front Controller
Version basique : faire passer tous les appel d'API par une unique fonction 

# Fonctions

## fonction nGrams
Pour une phrase donnée, renvoie tous les paquets de mots possibles, de 1 mot, 2 mots, 3 mots :
* "Bonjour comment ça va ?"
* retour :

['Bonjour  comment  ça  va  ?']

['Bonjour',  'comment',  'ça',  'va',  '?']

['Bonjour  comment',  'ça',  'va',  '?']

['Bonjour',  'comment  ça',  'va',  '?']
...

['Bonjour  comment  ça',  'va',  '?']

['Bonjour',  'comment',  'ça  va  ?']
...

['Bonjour  comment  ça  va',  '?']
...

##  fonction findPattern
Pour une phrase donnée, renvoie un tableau de promesses.Chaque promesse est une requête correspondant à un pattern possible.


# Difficultés et solutions

## Requêtes Sequelize équivalentes à JOIN, pour obtenir les tables liées
`models.Sentence.findOne({`
`where: { text: req.body.message },`
`include: { model: models.Module },`

## Utiliser des colonnes de type JSON dans la bdd
### type JSON ne fonctionnait pas
### JSON.stringify(myjson) dans colonne type String



