# Sorti : Une poubelle capable de trier automatiquement.

Actuellement étudiant en seconde générale au moment où j’écris ce texte, j’ai décidé de me lancer un défi. Pour maximiser mes chances de rentrer en Sciences Techniques de L’Industrie et du Développement Durable (STI2D), j’aimerais réaliser un projet qui me permettrait de reprendre mes activités électroniques dans le thème du développement durable.

Environ 70% des déchets de la poubelle grise pourraient être mieux orientés. 46% des Français ont encore un doute au moment de jeter un emballage. 14% des Français ne font pas attention au tri. Mon projet pourrait, à petite échelle, améliorer ces statistiques.

## L’idée derrière mon projet

Mon objectif est de créer une poubelle capable de détecter différents types de déchets, pour les orienter dans le compartiment correspondant. L’idée que j’ai eu ne servira pas seulement a rendre le tri plus simple et à limiter les erreurs, mais aussi à s’amuser en créant.

Pour cela, nous utiliserons :

- **L’impression 3D :** Modélisation en réalisation en taille réelle des pièces nécessaires
- **L’électronique :** L’utilisation de moteurs, microcontrôleurs et de capteurs
- **La programmation :** Créer un système intelligent capable d’identifier un déchet a partir d’une photo, et de rendre une réponse au format JSON, permettant au microcontrôleur d’interpréter la réponse.

## Les objectifs du projet

Honnêtement, mon but n’est pas d’utiliser l’IA et m’approprier son travail. Je souhaite réellement prendre le temps d’apprendre à faire les choses correctement. Cependant, mes connaissances et mon temps sont limités. J’utiliserai l’Intelligence Artificielle dans un cadre limité. Je citerai son utilisation dans les travaux concernés.

Je souhaite développer progressivement ce projet : je commencerai par un prototype simple avant de commencer une version complète.

Mes principaux objectifs sont :

- Obtenir une reconnaissance fiable, capable d’identifier un déchet a partir d’une photo et éventuellement de son poids.
- Concevoir en CAO un système mécanique de tri fonctionnel et rapide fonctionnant avec un servomoteur
- Limiter les couts (utilisation d’ESP32 au lieu d’un Raspberry Pi...)
- Tester le système dans un prototype avant de commencer une version finale.

## La conception

J’utiliserai d’abord des DevKit/DevBoard liés a des composants externes. Je modéliserai par la suite un circuit imprimé PCB. Le but n’est pas seulement d’assembler les composants existants mais de comprendre le fonctionnement de chacun d’eux. J’essaierai de documenter mes choix et de comparer les différentes solutions possibles.

## Enfin

Pour finir, je tenais a préciser que « Sorti » n’est encore qu’une idée. Il reste encore beaucoup de choses a étudier avant de pouvoir faire un premier prototype. La prochaine étape consistera a faire le choix des composants.

---

*Traduit du format iCloud notes vers MarkDown par GPT-6, ce texte a été écrit par moi même*
