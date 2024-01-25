# Cahier des Charges - Système de Calcul de Points ELO pour Kicker
## Objectif du Projet
Créer un système automatisé de calcul de points ELO pour des matchs de kicker, intégré à un bot Discord, avec un classement actualisé en temps réel.

## Fonctionnalités Principales
1. Calcul de Points ELO : Le système doit calculer les points ELO des joueurs à la suite de chaque partie en fonction de la différence de points ELO entre les deux joueurs.

2. Classement : Afficher un classement des joueurs basé sur leurs points ELO, accessible à tout moment.

3. Interface Discord : Intégrer le système dans un bot Discord pour faciliter l'encodage des résultats et la consultation du classement.

4. Utilisation Conviviale : Assurer une utilisation conviviale pour que les joueurs puissent facilement encoder les résultats de leurs parties.

## Utilisateurs Cibles
Le système cible principalement des amis fan de kicker qui souhaitent organiser des compétitions amicales entre eux.

## Technologies Utilisées
Le projet sera développé en Python, avec l'utilisation d'une bibliothèque Discord appropriée pour intégrer le système dans un bot Discord tel que discord.py.

## Contraintes
Le projet doit être simple et intuitif pour permettre une adoption rapide par les utilisateurs. Les mises à jour du classement doivent être en temps réel.

## Scénarios d'Utilisation
Encodage d'un Résultat : Un joueur entre le résultat d'une partie gagnée ou perdue via une commande Discord.

1. Calcul Automatique : Le système calcule automatiquement les nouveaux points ELO des joueurs.

2. Consultation du Classement : Les joueurs peuvent consulter le classement en temps réel à tout moment avec la commande Discord.

## Méthode de Développement
Le développement se fera de manière itérative, en lançant des versions testables à chaque itération pour recueillir des commentaires des utilisateurs.

## Ajout futur
- Ajout de nouveau utilisateur directement via discord.
- Séparer le ELO 1v1 et 2v2
- Ajout de système de pts en fonction du scores(11-0, bonus de perf).