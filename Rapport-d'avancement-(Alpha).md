# Fonctionnalités implémentées

## Interface

* Page de bienvenue
* Page pour demander le nom de l'utilisateur
* Page de sélection du moyen de transport le plus fréquemment utilisé par l'utilisateur
* Page de demande d'activation de la localisation (mettre ailleurs)
* Page d'accueil
* Page d'ajout d'un trajet
* Page de l'emploi du temps
* Partie supérieure avec le logo et le nom de l'application à chaque page
* Partie inférieure avec une barre de navigation entre les différentes pages

## Navigation

* Naviguer entre les différentes pages à l'aide de la barre de navigation
* Boutons "Voir les trajets" et "Ajouter" qui mènent à d'autres pages

# Fonctionnalités à implémenter

* Demande d'autorisation des notifications au moment où l'application en aura besoin, et non au lancement
* Modifications des autorisations dans les paramètres, redirection vers les paramètres système de l'application
* Implémenter directement un calendrier dans la page Agenda et possible de sélectionner une date
* Après avoir sélectionné une date, faire apparaître un bouton + qui mène à la page d'ajout d'un trajet avec la date sauvegardée
* Mettre en valeur les jours de l'agenda où il y a des événements
* Pouvoir actualiser dans la barre supérieure de l'application
* Voir les trajets proposés après avoir complété la page d'ajout d'un trajet
* Ajouter un trajet choisi (possible de demander les autorisations à ce moment là)
* Fréquence des trajets
* Recevoir une notification de l'application 30 minutes ou 1 heure avant l'heure de départ calculée par l'API
* Afficher le prochain trajet prévu sur la page d'accueil
* Thème, couleurs et polices de l'application
* Les informations pour chaque trajet (générées par une API) sont affichées dès l'ajout si possible. Si cela consomme trop de requêtes, faire seulement les trajets de la semaine qui suit ou du mois actuel.
* Auto-complétion avec Google API Places lors de l'entrée utilisateur d'une adresse dans les paramètres ou dans la page "Ajouter un trajet"
* Interface de la page de paramètres (nom de l'utilisateur, lieu de travail ou d'études par défaut, ...)
* Demander les autorisations de localisation au moment d'ouverture de la page "Ajouter un trajet"
* Sauvegarder le nom de l'utilisateur entré au lancement