# Features en back nécessaires

## Ajout de phrases d'exemple
**✓** CRUD complet

## Marquer certains mots comme 'keyword'
**✓** Mots comme 'demain' marqué comme catégorie 'time'.

'demain' en table keyword, 'time' en table *Categories*.

**✓** Liaison par des foreign keys.

## Créer un enchaînement de phrases : parcours utilisateur
**✓** Version 1 : Une phrase, une seule réponse. Relation 1:1.

## Comparer des phrases
**✓** version 1 : Parcourir tous les mots de la phrase, retourner les mots qui sont des 'keywords'.
-> "Quel temps fait-il demain à Lisbonne" retourne un objet ou tableau du type

```[{mot : 'demain', keyword : 'time'}, {mot : 'Lisbonne', keyword : 'place'}]```

PUIS DEUX CHOIX :

-> On trouve la phrase "Quel temps fait-il <time> à <place> ?" dans les phrases. Cette phrase indique quelle est la suivante.

OU BIEN

-> On trouve le pattern 'time' 'place' dans la table pattern, qui indique quelle est l'id de la phrase à suivre.

# Bonus 1

## Appel d'API
-> On fait appel à des informations issues de serveurs extérieurs.

**✓** Version 1 réalisée : météo

**✓** Version 1.1, réalisée :  Permettre d'ajouter un module (avec une url d'appel d'API)

- Permettre de passer d'un module à un autre grâce à un pattern

# Bonus 2

## Une phrase a plusieurs réponses possibles, plusieurs phrases peuvent amener à une même réponse (relation m:n plutôt que 1:1)
-> Une table de liaison attachée à la table Sentences est nécessaire. Comme la réservation de salles du checkpoint 2.