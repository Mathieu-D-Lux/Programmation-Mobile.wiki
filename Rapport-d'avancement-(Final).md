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
* Mettre en valeur les jours de l'agenda où il y a des événements
* Gérer les fréquences du trajet ajouté à l'agenda (quotidien, hebdomadaire, mensuel)
* Possibilité de définir une date limite de la fréquence d'un itinéraire
* Afficher l'agenda au format hebdomadaire pour faciliter la lecture de celui-ci
* Possibilité de donner un nom aux itinéraires
* Possibilité de cliquer sur un itinéraire dans l'agenda pour en savoir plus
* Thème, couleurs et polices pour rendre l'application plus esthétique
* Lors de l'auto-complétion d'adresse, prioriser les adresses les plus proches de soi
* Entrer une adresse de départ différente de la position actuelle lors de l'ajout d'un trajet

# Fonctionnalités à implémenter (idéalement)

* Après avoir sélectionné une date sur l'agenda, faire apparaître un bouton + qui mène à la page d'ajout d'un trajet avec la date sauvegardée
* Pouvoir actualiser dans la barre supérieure de l'application
* Pouvoir enregistrer plusieurs moyens de transport en tant que favoris

# Étapes de configuration

* Cloner le dépôt Github `git clone https://github.com/Luxioos/Programmation-Mobile.git`
* Ouvrir le projet dans Android Studio
* Installe les composants requis si ce n'est pas fait : Gradle, Android SDK, Plugin Android
* Une fois les fichiers gradle détectés, cliquer sur `Sync Now` pour synchroniser les fichiers gradle
* Ajouter une clé API Google Maps dans la fonction getRoutes de AddTripScreen.kt, dans la fonction geocodeAddress de AddTripScreen.kt, dans le Manifest, dans la fonction getRoutes de FrequencyManager.kt et dans la fonction fetchAddressSuggestions de SettingsScreen.kt.
* Utiliser un émulateur ne fonctionnera pas car ils n'ont pas de localisation, étant donné que c'est le principe même de notre application
* Cependant, il suffit de RUN le projet sur un appareil mobile réel connecté à Android Studio et l'application se lancera

# Évolutions du projet depuis la présentation du concept

* Plusieurs choix d'itinéraires au moment de l'ajout d'un trajet
* Définition d'une adresse de destination par défaut
* Affichage de l'agenda sous forme de calendrier journalier

# Évolutions du projet depuis la version Alpha

* Plusieurs choix d'itinéraires au moment de l'ajout d'un trajet
* Affichage de l'agenda sous forme de calendrier journalier

# Evolutions du projet depuis la version Beta

* Demande d'autorisation aux notifications lors de l'ajout d'un trajet
* Dans la page Paramètres, redirection vers les paramètres système des autorisations de l'application
* Pouvoir filtrer les itinéraires proposés par la durée, la distance et l'heure d'arrivée
* Recevoir une notification de l'application 1 heure avant l'heure de départ
* Les trajets ajoutés sont sauvegardés lorsque l'utilisateur quitte l'application
* Mode de transport par défaut de l'utilisateur sauvegardé dans la page d'ajout d'un trajet
* Date actuelle par défaut dans la page d'ajout d'un trajet
* Ajout d'un icône pour l'application