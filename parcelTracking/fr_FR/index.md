---
layout: default
title: Plugin Suivi Colis - Documentation
lang: fr_FR
pluginId: parcelTracking
---

# Présentation

Ce plugin vous permet de suivre vos colis en provenance des principaux transporteurs français et internationaux (La Poste, Mondial Relay, Relais Colis, Colis Privé, Aliexpress, Shein, Amazon, eBay, FedEx, UPS, ...) via votre compte [**17Track**](https://www.17track.net/).

Le compte gratuit 17Track permet de suivre jusqu'à **40 colis en même temps**, sans quota mensuel : chaque colis archivé libère une place. Le plugin archive automatiquement les colis 15 jours après leur livraison.

Certains transporteurs (Mondial Relay, Colis Privé, ...) demandent un **code postal** pour fournir le suivi, ce que le compte 17Track ne permet pas de transmettre. Pour ces transporteurs, le plugin peut utiliser en complément l'API de [**Ship24**](https://www.ship24.com) (optionnelle, offre gratuite de 10 colis par mois).

> **Tip**
>
> La **version minimale de Jeedom** nécessaire au bon fonctionnement du plugin est la **version 4.4**
> Le plugin est d'ores et déjà compatible avec la **version 4.6** de Jeedom ainsi que les **versions Debian 12**

# Installation

Le plugin s'installe comme n'importe quel autre plugin sur Jeedom, via le Market.

# Configuration

## Paramètres 17track

1. Créez un compte gratuit sur [www.17track.net](https://www.17track.net/), ou utilisez votre compte existant
2. Sur la page de configuration du plugin, renseignez l'**email** et le **mot de passe** de votre compte 17Track
3. Cliquez sur le bouton **Vérifier** : le plugin teste la connexion et affiche le nombre de colis suivis en cours sur votre compte (40 au maximum)
4. La **liste des transporteurs** provient directement de 17Track. Elle est mise à jour chaque jour lors du cron journalier, et vous pouvez l'actualiser à tout moment avec le bouton dédié

## Paramètres Ship24 (optionnel)

Ship24 n'est utilisé que pour les transporteurs demandant un code postal (Mondial Relay, Colis Privé, ...). Tous les autres colis restent suivis via 17Track.

1. Créez un compte gratuit sur [www.ship24.com](https://www.ship24.com) et activez l'offre gratuite de l'onglet **Tracking API** (10 colis par mois, API incluse)
2. Copiez votre clé API depuis votre [tableau de bord Ship24](https://dashboard.ship24.com/) et collez-la dans la configuration du plugin
3. Cliquez sur le bouton **Vérifier** : le plugin teste la clé et affiche le nombre de colis Ship24 utilisés ce mois-ci
4. La **liste des transporteurs Ship24** est chargée automatiquement à la sauvegarde de la configuration, puis mise à jour chaque jour. Le plugin y associe automatiquement les transporteurs 17Track. Vous pouvez l'actualiser à tout moment avec le bouton dédié

> **Tip**
>
> Seule la création d'un suivi consomme le quota Ship24 : les rafraîchissements suivants sont gratuits. Lorsque le quota du mois est atteint, les nouveaux colis sont automatiquement suivis via 17Track (sans code postal, le suivi risque alors d'être incomplet).

## Paramètres optionnels du plugin

- **Objet parent par défaut** : ajout automatique de l'objet spécifié lors de la création de nouveaux colis
- **Durée de conservation de l'équipement après livraison (en jours)** : suppression automatique de l'équipement X jours après sa livraison

## Paramètres des notifications

Renseignez ces paramètres si vous souhaitez être informé à chaque nouvel évènement sur vos colis.

- Les 2 premières lignes concernent l'envoi des notifications via une commande action de type message

  Option : vous pouvez personnaliser le message en utilisant les tags suivants : `#name#`, `#trackingId#`, `#carrier#`, `#status#`, `#lastState#`, `#date#`, `#time#`, `#location#` et `#url#`

  Vous pouvez tester le bon fonctionnement avec l'envoi d'une notification de test
- Les 2 dernières lignes concernent l'envoi des notifications via un scénario

  Vous pouvez utiliser les tags suivants : `#name#`, `#object#`, `#trackingId#`, `#carrier#`, `#status#`, `#lastState#`, `#date#`, `#time#`, `#location#` et `#url#`

  Ils fonctionnent ainsi : `nomdusuivi=#name#` où nomdusuivi est le nom du tag et `#name#` la valeur du tag

## Paramètres du widget

4 choix possibles :

- Aucun widget (vous recevrez uniquement les notifications)
- Un widget par colis
- Un widget unique pour l'ensemble des colis
- Un widget par colis + le widget unique

Pensez à **sauvegarder** la configuration.

![Config parcelTracking](../images/config_parcelTracking.png)

> **Tip**
>
> Pour faciliter une demande d'aide à distance, il est conseillé de régler les logs en **mode debug**.

# Utilisation

1. Lancez le plugin qui se trouve dans la catégorie **Organisation** du menu **Plugins**
2. Ajoutez un colis, comme n'importe quel équipement sous Jeedom, ou directement depuis les widgets (icône <img src="../images/plus-solid.svg" class="inline-img" width="15" height="15">)
3. Indiquez le nom de votre colis, son numéro de suivi et, si vous le connaissez, son transporteur. Pour trouver le transporteur, tapez au moins 2 caractères dans le champ de recherche : la liste des transporteurs correspondants s'affiche (une punaise signale les transporteurs demandant un paramètre additionnel)
4. Si le transporteur demande un code postal et qu'une clé Ship24 est renseignée, le champ **Code postal** apparaît : saisissez le code postal du destinataire
5. Avant l'enregistrement, la ligne **Suivi** vous indique par quel service le colis sera suivi (17Track ou Ship24) et, pour Ship24, le nombre de colis déjà utilisés ce mois-ci
6. Sauvegardez puis lancez un **enregistrement** afin que le colis soit pris en compte et assurez-vous du succès de cette action (notification verte). La ligne **Source actuelle** indique ensuite le service qui suit réellement le colis

> **Tip**
>
> Si le transporteur demande un autre paramètre qu'un code postal (4 derniers chiffres du téléphone, date d'expédition, ...), ou si aucune clé Ship24 n'est renseignée, un avertissement s'affiche : le colis est suivi via 17Track et le suivi risque de ne pas aboutir.

> **Tip**
>
> Si, à l'issue du premier enregistrement **réussi**, vous devez modifier le transporteur, vous pouvez le faire grâce au bouton de mise à jour. Si vous ajoutez ou modifiez le code postal, relancez simplement un **enregistrement** : le colis basculera sur Ship24. Attention, il arrive parfois qu'à l'issue d'une mise à jour, les informations de suivi ne remontent pas immédiatement. Patientez 1 à 2 heures. Passé ce délai, il est préférable de supprimer le colis, et de le recréer **avec l'ensemble des paramètres à jour dès le premier enregistrement**

![Eqt parcelTracking](../images/eqt_parcelTracking.png)

# Commandes

Il existe actuellement plusieurs commandes qui sont décrites ci-dessous.

> **Tip**
>
> Si la commande renvoie "indisponible", c'est que l'information correspondante n'est pas présente sur le suivi du colis.

## Info

| Commande | Description |
|---|---|
| **Statut colis** | état du colis : NotFound (introuvable), InfoReceived (pris en charge), InTransit (en transit), OutForDelivery (en livraison), AvailableForPickup (à retirer), DeliveryFailure (échec de livraison), Delivered (livré), Exception, Expired (expiré) |
| **Transporteur** | nom du transporteur principal |
| **Origine** | pays d'origine du colis |
| **Destination** | pays de destination du colis |
| **Etats** | liste de toutes les étapes de la livraison |
| **Dernier évènement** | date et heure du dernier évènement envoyé par le transporteur. Utilisé pour l'envoi des notifications |
| **Dernier état** | dernier état envoyé par le transporteur. Utilisé pour l'envoi des notifications |
| **Date de livraison** | uniquement disponible lorsque le colis a été livré |
| **Source de suivi** | service qui suit le colis : 17track ou ship24 |

> **Tip**
>
> Les statuts **InfoReceived** et **OutForDelivery** ne sont fournis que pour les colis suivis via Ship24. Le compte 17Track ne transmet pas ces étapes.

## Action

| Commande | Description |
|---|---|
| **Rafraichir** | met à jour l'ensemble des informations du colis |

# Dashboard

Le plugin inclut 2 widgets personnalisés qui permettent d'afficher l'ensemble des informations des colis. Vous pouvez choisir soit :

- un widget par colis : transporteur, trajet, dates d'expédition et de livraison, étapes et progression, dernier évènement et historique complet

![widget](../images/widget.png)

- un widget unique pour l'ensemble des colis, avec des filtres par état (en cours, à retirer, incidents, livrés)

![widget global](../images/widget_global.png)

- les widgets ci-dessus en parallèle

Sur chaque widget, le logo du service de suivi (17Track ou Ship24) ouvre directement son tableau de bord. Sur le widget unique, ce logo est également affiché sur chaque colis.

Dans tous les cas, vous avez la possibilité de supprimer les colis (icône <img src="../images/trash-solid.svg" class="inline-img" width="15" height="15">) ou d'en ajouter un nouveau (icône <img src="../images/plus-solid.svg" class="inline-img" width="15" height="15">) depuis les widgets directement.

> **Attention**
>
> Le widget unique est visible sur la page des équipements du plugin. Il ne doit en aucun cas être supprimé. S'il l'est par erreur, il vous suffit de forcer une réinstallation du plugin (pas de perte des données) et celui-ci sera recréé.

# Rafraichissement

## Automatique

- Les informations des colis sont actualisées **toutes les 10 minutes**
- Un CRON quotidien archive les colis livrés depuis 15 jours (17Track et Ship24), supprime les colis selon la durée de conservation configurée, et met à jour les listes de transporteurs et les compteurs 17Track et Ship24

## Manuel

Vous pouvez à tout moment utiliser la commande **Rafraichir** afin d'actualiser les informations des colis.

# Roadmap & support

Ce plugin évoluera au fil du temps en fonction de vos demandes et des possibilités des API 17Track et Ship24.

> **Tip**
>
> Vous pouvez faire votre demande d'amélioration en créant une issue "enhancement" sur [GitHub](https://github.com/Xav-74/parcelTracking/issues/new).
> N'hésitez pas non plus à venir échanger sur ce plugin sur le Community Jeedom !

En cas de dysfonctionnement, vous pouvez créer directement un sujet sur le Community depuis la page principale du plugin. Les informations utiles de Jeedom et du plugin sont automatiquement ajoutées. N'hésitez pas également à copier les logs parcelTracking (mode debug) pour une résolution plus rapide !

![Community](../images/community.png)
