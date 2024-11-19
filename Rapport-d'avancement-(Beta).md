# Fonctionnalités implémentées

## Interface

* Page de bienvenue
* Page pour demander le nom de l'utilisateur
* Page de sélection du moyen de transport le plus fréquemment utilisé par l'utilisateur
* Page d'accueil
* Page d'ajout d'un trajet
* Page de l'emploi du temps
* Partie supérieure avec le logo et le nom de l'application à chaque page
* Partie inférieure avec une barre de navigation entre les différentes pages
* Page des paramètres (nom de l'utilisateur, lieu de travail ou d'études par défaut, ...)

## Navigation

* Naviguer entre les différentes pages à l'aide de la barre de navigation

## Backend

* Sauvegarder le nom de l'utilisateur entré au lancement
* Demander l'autorisation de localisation au moment de l'ouverture de la page "Ajouter un trajet"
* Auto-complétion avec Google API Places lors de l'entrée utilisateur d'une adresse dans les paramètres ou dans la page "Ajouter un trajet"
* Afficher le prochain trajet prévu dans la page d'accueil
* Implémenter un calendrier journalier dans la page Agenda 
* Afficher un trajet ajouté dans l'agenda
* Les informations pour chaque trajet (récupérées par une API) sont affichées dès l'ajout. Si cela consomme trop de requêtes, récupérer les informations de tous les trajets d'une semaine ou d'un mois par exemple
* Récupérer les informations sur un trajet selon le mode de transport entré
* Proposer plusieurs trajets possibles
* Afficher toutes les informations nécessaires sur les trajets visibles sur la page d'accueil
* Propositions de différents itinéraires au moment de la recherche
* Ajout de l'itinéraire sélectionné dans l'agenda et sur la page d'accueil

# Fonctionnalités à implémenter

* Demande d'autorisation aux notifications lors de l'ajout d'un trajet par exemple
* Dans la page Paramètres, redirection vers les paramètres système des autorisations de l'application
* Après avoir sélectionné une date sur l'agenda, faire apparaître un bouton + qui mène à la page d'ajout d'un trajet avec la date sauvegardée
* Mettre en valeur les jours de l'agenda où il y a des événements
* Pouvoir actualiser dans la barre supérieure de l'application (?)
* Recevoir une notification de l'application 30 minutes ou 1 heure avant l'heure de départ calculée par l'API
* Thème, couleurs et polices de l'application
* Gérer les fréquences du trajet ajouté à l'agenda (quotidien, hebdomadaire, mensuel)
* Pouvoir filtrer les itinéraires proposés par la durée, la distance, etc...

# Évolutions du projet depuis la présentation du concept

* Plusieurs choix d'itinéraires au moment de l'ajout d'un trajet
* Définition d'une adresse de destination par défaut
* Affichage de l'agenda sous forme de calendrier journalier

# Évolutions du projet depuis la version Alpha

* Plusieurs choix d'itinéraires au moment de l'ajout d'un trajet
* Affichage de l'agenda sous forme de calendrier journalier

# Scénario de test de notre application

1. Entrer son nom
2. Entrer son mode de transport
3. Aller sur la page d'ajout d'un trajet
4. Accepter les autorisations de localisation
5. Entrer les informations d'un trajet et l'ajouter
6. Aller voir dans l'agenda à la date entré avant
7. Aller voir dans la page d'accueil si il s'affiche et avec les informations associées
8. Aller modifier son nom d'utilisateur dans les paramètres 
9. Modifier l'adresse de destination "par défaut" comme l'UQAC par exemple
10. Retourner sur la page d'ajout d'un trajet
11. Ajouter un nouveau trajet avec un autre mode de transport par exemple
12. Aller voir dans l'agenda puis sur la page d'accueil pour voir si le trajet est bien ajouté

# Questions pour les testeurs de notre application

* L'application est-elle agréable à utiliser ?
* L'utilisation de l'application est-elle suffisamment intuitive ?
* Trouveriez-vous ça utile de pouvoir filtrer les itinéraires proposés ?
* Le format de l'agenda vous plaît-il ? et pourquoi ?
* Combien de temps avant le rendez-vous aimeriez-vous recevoir la notification de l'application ?