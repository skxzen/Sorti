# Sorti : Cahier des charges

**Version :** 1.0  
**Date de création :** 1 décembre 2026  
**État actuel du projet :** Phase d'étude

## Présentation

Pour récapituler, Sorti est un projet open source d'une poubelle capable d'identifier automatiquement un déchet et de le trier. Ce projet s'inscrira dans mon dossier scolaire mais également dans une démarche de développement durable et d'apprentissage.

## Les besoins

Les déchets ne sont pas toujours bien triés, comme nous avions vu dans le `readme.md`. Sorti doit permettre à un utilisateur lambda de poser un déchet sur un plateau puis de repartir, sans se soucier de la manière dans laquelle son déchet sera trié. Autrement dit, le système devra identifier le déchet et l'orienter automatiquement.

## Analyse fonctionnelle

### Fonction principale

Identifier un déchet et l'orienter dans la bonne poubelle.

### Fonctions secondaires

- Capter une présence de déchet
- Prendre une photo du déchet
- Traiter la photo par IA (modèle sur mesure)
- Déterminer la catégorie du déchet
- Actionner un servomoteur
- Revenir à la position initiale
- Demander à une API externe lorsqu'un déchet n'est pas reconnu

## Contraintes

### Contraintes économiques

- Limiter les coûts de production
- Privilégier du matériel que je possède déjà

### Contraintes techniques

- Limiter la consommation électrique
- Trouver un protocole de communication fiable entre tous les composants
- Concevoir un mécanisme fonctionnel

### Contraintes environnementales

- Limiter la quantité de matériaux, notamment lors de la modélisation et du prototypage
- Privilégier une conception durable (je m'aiderais sûrement de l'IA)

### Contraintes de sécurité

- Protéger les composants des déchets et des liquides

---

*Traduit du format iCloud Notes vers Markdown par GPT-6.2, ce texte a été écrit par moi-même.*