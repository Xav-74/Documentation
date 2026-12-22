---
layout: default
title: Plugin HP instantInk - Changelog
lang: fr_FR
pluginId: instantInk
---

# Important à lire !

**Vous trouverez ci-dessous les notes, les ajouts et les correctifs de chaque version du plugin**

**Remarque** : en cas de mise à jour non listée ici, c'est que celle-ci ne comporte que des changements mineurs du type documentation ou corrections de bugs mineurs.


# 2026-12-19 [+]

Corrections :
 - Widget : erreur commande getHistory 


# 2026-12-19 [+]

Nouveautés :
 - Ajustements minimes du widget 


# 2026-12-13 [+]

Nouveautés :
 - Nouveau design du widget


# 2026-09-21 [+]

Passage en stable de la version beta 2026-08-28 - Première version stable du plugin !

Attention : la version minimum nécessaire de Jeedom est la v4.4 et Debian 11 !


# 2026-08-28 [~]

Corrections suivantes :
 - Passage du log "expired shellSessionId" en mode ERROR pour notification dans le centre de message Jeedom
 - Suppression préalable des tokens lors du refresh du shellSessionId


# 2026-06-07 [~]

Première version du plugin HP instantInk (instantInk)
 - Connexion au compte HP Smart via API (cloud)
 - Connexion locale à l'imprimante (si elle le permet)
 - Récupération des informations du forfait : période, nombre de page du forfait, nombre de pages reportées, nombre de pages supplémentaires, prix du forfait, prix hors forfait, historique sur 12 mois
 - Récupération du niveau des cartouches noire, cyan, magenta et jaune
 - Widget personnalisé