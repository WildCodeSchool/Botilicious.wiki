# API

## Routes /admin/


***


### /
* **Get** :
  * redirection vers /admin/chatbotEdit

### /update
* **Get** :
  * render user/update

### /updateconfirmation
* **Get** :
  * render user/updateconfirmation


***


### /chatbotEdit
* **Get** : Obtenir la page "Editer un chatbot"
  * récupère les tags, keywords et phrases d'un chatbot dans la bdd
  * render chatbot/chatbotEdit

### /chatbot
* **Get** : Obtenir une liste de chatbots
  * récupère tous les chatbots dans la bdd
  * render chatbot/chatbot avec cette liste
* **Post** : Envoyer les données du formulaire "Nouveau chatbots"
  * prend le json posté : **req.body.name** type *string*
  * écrit dans la bdd
  * renvoie le json du chatbot créé :
  {
    chatbot: {...},
    error = false
  }
* **Delete** : Supprimer un chatbot
  * lit l'id dans **req.body.id**
  * supprime de la bdd le chatbot avec cet id
  * res.status(200).json({ servermessage: 'delete ok' })

### /chatbotList
* **Get** : Obtenir une liste de chatbots
  * lecture de **req.query.TagId**
  * récupère tous les chatbots dans la bdd ou seulement un si TagId est présent
  * render chatbot/chatbot avec cette liste

***


### /message
* **Get** : Reçevoir un ou des messages destinés à la fenêtre de chat
  * *temporairement* renvoie un json avec des fausses données
* **Post** : Poster un message de la fenêtre de chat et répondre
  * lecture du message dans **req.body.name** type *string*
  * cherche la phrase postée dans la bdd, regarde le champ *next*
  * cherche la phrase suivante dans la bdd à l'aide de ce champ
  * renvoie la phrase d'origine, cette phrase et un éventuel message d'erreur dans un json :
  {
    text: req.body.message,
    answer: `Error api: ${error.response.data.message}`,
    error: error.response.data,
  }


***


### /module
* **Get** : Obtenir une liste de modules
  * récupère tous les modules dans la bdd
  * renvoie un json { modules: [module0] }
* **Post** : Envoyer les données du formulaire "Nouveau module"
  * lecture de **req.body** : **name**, **description**, **apiurl**
  * findOrCreate avec ces données
  * renvoie un json { modules: [module0] }


* **Delete** : Supprimer un module
  * lecture de **req.body**
  * supprime de la bdd le module avec cet id
  * res.status(200).json({ servermessage: 'delete ok' })

### /moduleList
* **Get** : Obtenir une liste de modules
  * lecture de **req.query.TagId**
  * récupère tous les modules dans la bdd ou seulement un si TagId est présent
  * res.json({ modules: [module0, module1, ...] })



***


### /keyword
* **Get** : Obtenir une liste de keywords
  * viser seulement les keywords qui portent un TagId précis : lecture de **req.query.TagId**
  * récupère tous les keywords dans la bdd ou seulement ceux portant le TagId si TagId est précisé
  * renvoie un json { Keywords: [{keyword0}, {keyword1}, ...] }
* **Post** : Définir des nouveaux keywords : 'Paris' <=> <place>
  * lecture de **req.body** de la forme :
  {
    keywords :
    [
      {text:'test1', TagId:1},
      {text:'toto1', TagId:2}
    ]
  }
  * bulkCreateOrUpdate avec ces données (fonction créée à la main).
  * res
    .status(200)
    .json({ keywords: [{...}, {...}, ...], message: 'Bien écrit' })
* **Delete** : Supprimer un keyword
  * lecture de **req.body.id**
  * supprime de la bdd le keyword avec cet id
  * res.status(200).json({ servermessage: 'delete ok' })


***


### /tag
* **Get** : Obtenir une liste de tags
  * viser seulement le tag qui portent un id précis : lecture de **req.query.id**
  * récupère tous les tags dans la bdd ou seulement celui portant l'id (si id est précisé)
  * renvoie un json { tags: [{tag0}, {tag1}, ...] }
* **Post** : Définir un nouveau tag
  * lecture de la chaîne **req.body.text** :
  * findOrCreate avec cette donnée
  * res
    .status(200)
    .json({ tags: [{...}, {...}, ...] })
* **Delete** : Supprimer un tag
  * lecture de **req.body.id**
  * supprime de la bdd le tag avec cet id
  * res.status(200).json({ servermessage: 'delete ok' })


***


### /sentence
* **Get** : Obtenir une liste de phrases
  * récupère toutes les phrases dans la bdd
  * res.json({ Sentences: [{...}, {...}, ...] })
* **Post** : Définir une nouvele phrase
* lecture de **req.body** : **text**, **type** (type **INT**), **next** (type **INT**)
  * findOrCreate avec ces données
  * res.status(200).json({ sentence })

* **Delete** : Supprimer une phrase
* lecture de **req.body.id**
* supprime de la bdd la phrase avec cet id
* res.status(200).json({ servermessage: 'delete ok' })

### /sentenceAutotag
* **Post** : Envoyer une phrase et obtenir la liste des keywords dans celle-ci
  * lecture de la chaîne **req.body.sentence** :
  * renvoyer un json :
  ```
  {

    foundKeywords:

     [ { text: 'Paris', TagId: 2, tag: 'place' },

       { text: 'demain', TagId: 1, tag: 'time' } ],

    pattern:

     [ 'Quel temps fait-il demain à <place> ?',

       'Quel temps fait-il <time> à Paris ?' ],

    asAnArray:

     [ [ 'Quel', 'temps', 'fait-il', 'demain', 'à', 'Paris', '?' ],

       [ 'Quel', 'temps', 'fait-il', 'demain', 'à', 'Paris', '?' ] ],

    originalSentence: 'Quel temps fait-il demain à Paris ?'

  }
  ```

Cela fonctionne pour des keywords faits de plusieurs mots :
* Phrase 'Quel temps fait-il demain à San Fransisco ?'
* Dans la bdd, keywords ```'Fransisco' <=> name``` et ```San Fransisco <=> city```
Retour :

  ```
  {

    foundKeywords:

     [ { text: 'San Fransisco', TagId: 2, tag: 'city' },

       { text: 'Fransisco', TagId: 1, tag: 'name' } ],

    pattern:

     [ 'Quel temps fait-il demain à <place> ?',

       'Quel temps fait-il demain à San <name> ?' ],

    asAnArray:

     [ [ 'Quel', 'temps', 'fait-il', 'demain', 'à', 'San Fransisco', '?' ],

       [ 'Quel', 'temps', 'fait-il', 'demain', 'à', 'San', 'Fransisco', '?' ] ],

    originalSentence: 'Quel temps fait-il demain à San Fransisco ?'

  }
  ```
**-> Ce qui est important est qu'on obtient un découpage différent en fonction du keyword.**
