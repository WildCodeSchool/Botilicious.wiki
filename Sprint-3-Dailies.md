Lundi 11 décembre 2017

* Finir de mettre le MVC aux bonnes pratiques (+ recherche sur Google pour cerner l'objectif à atteindre), voir infos CV dans le Chat
* Comment Express et React fonctionnent ensemble (il faut un 2e Node qui tourne pour les pages en React), voir les ressources partagées par Fabrice dans le Chat
* Fabrice : les routes en Get et en Post en Sequelize fonctionnent (1ers tests concluants sur une branche dédiée)
* Jérémy : recherches pour faire le chatbot en React (éléments dans le partage de techno) + un CodePen intéressant à partager dans le Chat

Lundi 11 décembre 2017 - Réunion avec Alexis concernant le MVC

* Les Views doivent avoir la même structure et les mêmes noms que les Controllers (Fait CV)
* Dans Controllers, Indexes est le dossier fourre-tout dans lequel on met ce qui ne va pas naturellement ailleurs
* Supprimer le dossier Views/HTML (Fait CV)
* En attente : le modèle MVC a un impact sur les Routes, dont la structure doit suivre ou bien celle des Models ou bien celle des Controllers. On a une petite réflexion et une décision à prendre sur ce sujet
* Dans chaque Controllers, la bonne pratique est de créer tout de suite les 4 routes du CRUD même si on n'en n'a pas besoin tout de suite. C'est gagné pour plus tard.
* Dans Controllers, regrouper les 2 routes index en GET et en POST
* La mise à jour de la structure des Controllers et des Models
* Le renommage des Views en fonction des indications dans la page Wiki - Modèle MVC
