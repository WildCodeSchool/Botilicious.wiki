* Un lien avec un petit dessin : https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/routes
* Et un autre : https://developer.mozilla.org/en-US/Apps/Fundamentals/Modern_web_app_architecture/MVC_architecture

# models :

### index
- Fichier de base qui importe les autres models

### category
- Catégories de modules

### chatbot
- Chatbots créés

### keyword
- Tags appliqués aux mots dans les phrases

### module
- Une intention / un skill dans un bot. Une url d'api par module

### sentence
- Template de phrases. Tous bots et modules confondus

### user
- Utilisateurs inscrits. Nom, E-mail, Password, etc.



# views :
- layout
- footer
- header

### index
- error404

### category

### chatbot
- chatbot.pug (ex. configchat)

### keyword

### module

### sentence

### user
- index
- registered (ex. confirminscription)
- login
- forgottenpw (ex. oubli)
- update
- updateconfirmation
- deconnection (ex. deconnexion)



# controllers :
_GET_ sauf mention contraire


### Indexes
- **index** (homepage - formulaire d'inscription)
- **index** POST : formulaire d'inscription
- **error404**
- **email** POST


### Categories


### Chatbots
- **chatbot** : interface principale
-- ajout de phrase
-- tag sur mots
-- test du chatbot
- **message** : liste des messages d'une conversation
- **message** (POST) : message dans l'input du chatbot
- **chatbot** (POST) : ajout d'un nouveau chatbot


### Keywords
- **keyword** : liste des keywords
- **keyword** (POST) : créer un nouveau keyword

### Modules
- **module** : liste des modules
- **module** (POST) : créer un nouveau module


### Sentences
- **sentence** : liste des phrases
- **sentence** (POST) : ajout de template de phrase


### Users
- **registered**
- **login** GET+POST
- **forgotten password** (avec procédure d'envoi de mail et rappel du mot de passe)
- **update** : formulaire pour update le profil
- **update** POST : post pour prendre ce formulaire
- **deconnection**
