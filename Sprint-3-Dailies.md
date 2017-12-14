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

Jeudi 14 décembre 2017 

**Token d'authentifications**
* Les token d'authentifications seront appliqués dans le cadre du processus d’invitations  

**À voir** : Est ce qu’on conserve les tokens pour remplacer les sessions ?   


Catherine : 
* Conception d’un schéma récapitulatif du processus d'authentification et de session côté client et côté serveur. Celui-ci doit permettre d’avoir une meilleure compréhension et une vu d’ensemble des différentes étapes. 
* Poursuite de la modification des controllers pour améliorer l’architecture  MVC du projet (travail sur la branche MAJ views) 

Balthazar : 
* Avance sur la mise en place des pattern de phrases 

Fabrice ; 
* À réalisé l’ensemble des routes du CRUD concernant la communication entre la configuration du chatbot et la BDD
**A faire**  : Présenter ce travail à alexis pour confirmation 


**Live coding**

Organisation d’un Live Coding demain à 14h 

Sujets : 
* Module Faker,
* CRUD réalisées par Fabrice

