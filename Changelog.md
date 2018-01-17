## Les PR sur la dev

[PR #17](https://github.com/WildCodeSchool/iaforall/pull/17) : (FD)
* Obtenir la météo exactement à la date visée

[PR #20](https://github.com/WildCodeSchool/iaforall/pull/20) :+1: 

* Sprint 2 complet et propre : MVC mis en place, Sequelize propre, Request au lieu de XMLhttpRequest, Seeds
 
[PR #21](https://github.com/WildCodeSchool/iaforall/pull/21) : 
* Spécification des données générées par faker (adresse, password ...) (BC)

[PR #23](https://github.com/WildCodeSchool/iaforall/pull/23) :
* Installation du validator sur le formulaire de login (connexion), soit deux fichiers concernés (login.pug et controllers/Indexes.js) + une mise à jour dans le fichier routes/index.js (CV 20171206)

[PR #24](https://github.com/WildCodeSchool/iaforall/pull/24) :
* Route en post du formulaire d'inscription (BC)

-> Avec [commit suivant](https://github.com/WildCodeSchool/iaforall/commit/1dc9756676aed0ce47e2410894eb522178a0ffe2)

[PR #26](https://github.com/WildCodeSchool/iaforall/pull/26) :
* Package json à jour, tâches automatiques après 'npm install' (CV)

[PR #27](https://github.com/WildCodeSchool/iaforall/pull/27) 
* Mises à jour sur les controllers (JD)

[PR #28](https://github.com/WildCodeSchool/iaforall/pull/28) 
* Création des routes en post pour ajouter les informations des formulaires dans la bdd (BC), rajout de la session connectée pour accéder à la page du chatbot

[PR #30](https://github.com/WildCodeSchool/iaforall/commit/ccbc07c2ebf6d9bc5dd239f859c5143cd32d8e1f)
* Bugfix #30: Lien "accueil-> login" réparé (FD)

[PR #34](https://github.com/WildCodeSchool/iaforall/pull/34)
* Maj des render avec la nouvelle structure de Views dans les Controllers (CV)
* Maj de la structure des Views, noms identiques aux Controllers et redistribution des fichiers en fonction des thèmes (CV)

[PR #36](https://github.com/WildCodeSchool/iaforall/pull/36)
* Suivant le [document du wiki](https://github.com/WildCodeSchool/iaforall/wiki/Mod%C3%A8le-MVC), déplacement des blocs de code + renommage des liens, routes, fichiers. (FD)


[PR #37](https://github.com/WildCodeSchool/iaforall/pull/37)
* CRUD Sentences ok, lecture des tags/keywords, marquer des mots comme keywords (FD).

[PR #38](https://github.com/WildCodeSchool/iaforall/pull/38)
* Branche avec le front en React et l'installation du Linter (CV)

[PR #40](https://github.com/WildCodeSchool/iaforall/pull/40)
* Enchaînement Questions-Réponses simple 1:1 (BC) (fix [PR #39](https://github.com/WildCodeSchool/iaforall/pull/39))

[PR #41](https://github.com/WildCodeSchool/iaforall/pull/41) (FD)
* Tagging des mots d'une phrase
* Ajout ponctuel de tags (ex. : 'time')
* Ajout ponctuel de keyword (ex. : 'demain' <=> 'time')
* Liste des keywords associés à un tag

[PR #42](https://github.com/WildCodeSchool/iaforall/pull/42) (FD)
* Corrections ESLint AirBnB appliquées

[PR #43](https://github.com/WildCodeSchool/iaforall/pull/43) (FD)
* champ uuid ajouté dans chaque table

[PR #45](https://github.com/WildCodeSchool/iaforall/pull/45) (FD)
* Login, requête sequelize est faite.

[PR #46](https://github.com/WildCodeSchool/iaforall/pull/46) (FD)
* Nouveaux chatbot & module - front (pug) & back 

[PR #47](https://github.com/WildCodeSchool/iaforall/pull/47) (FD)
* **Inscription par le formulaire** : vérification de l'existence de l'utilisateur, écriture dans la base ; message d'erreur en cas de champ vide ou d'utilisateur déjà existant.

[PR #49](https://github.com/WildCodeSchool/iaforall/pull/49) (FD)
* Tags composés de plusieurs mots ok. Ils sont détectés correctement par la fonction autotagSentence.

[PR #54](https://github.com/WildCodeSchool/iaforall/pull/54) (FD)
* Patterns ok. Enregistrement automatique des keywords d'après un pattern trouvé. *Adapter* version 0.1

[PR #55](https://github.com/WildCodeSchool/iaforall/pull/55) (BC)
* ajustement des tables dans les migrations et les modèles (afin que le npm install => création de la bdd marche bien). Création d'une page contact fonctionnelle.

[PR #56](https://github.com/WildCodeSchool/iaforall/pull/56) (BC)
* migration & seeders se génèrent bien. La connection au site avec un user ne plante plus

[PR #57](https://github.com/WildCodeSchool/iaforall/pull/57) (AD)
* Ajout de Webpack

[PR #59](https://github.com/WildCodeSchool/iaforall/pull/59) (CV)
* Le début de la déco, avec les logos, les favicons, les couleurs, la police et le premières mises à jour dans le footer

[PR #60](https://github.com/WildCodeSchool/iaforall/pull/60) (CV)
* La déco est quasi finie. Pour une raison mystérieuse le favicons ne s'affichent pas, je creuserai ça. Je suis passée sur les différentes pas et c'est plutôt pas mal. Je vais faire quelques vérifications.

[PR #61](https://github.com/WildCodeSchool/iaforall/pull/61) (CV)
* Une bricole dans la page index.pug

[PR #62](https://github.com/WildCodeSchool/iaforall/pull/62) (BC)
* J'ai remplacé les chiffres par des mots dans la phrase qui permet de faire l'appel d'api. Exemple: Au lieu d'avoir 'meteo paris 2 15', on a 'meteo paris demain 15'

[PR #63](https://github.com/WildCodeSchool/iaforall/pull/63) (BC)
* Petit débug pour faire marcher l'heure (qui ne marchait lorsqu'on appelait jours + heures) pour la PR précédente.

[PR 66](https://github.com/WildCodeSchool/iaforall/pull/66/) (CV)
* Beaucoup de déco, en particulier sur les pages intérieures et bcp de temps pour virer le css qui était en dur dans les pages pug 😡

[PR 68](https://github.com/WildCodeSchool/iaforall/pull/68/) (JD)
* Front React partiel 
* Webpack configuré

***

## Les PR sur la master

[PR #22](https://github.com/WildCodeSchool/iaforall/pull/22) :
* La première vraie PR sur la Master avec du code qui fonctionne 👍 (CV)

[PR #33](https://github.com/WildCodeSchool/iaforall/pull/33) :
* Fin de sprint 3, 8 décembre.