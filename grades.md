---
icon: ruby
title: Les Grades
description: "Tous les grades de Decacraft : Citoyen, VIP et Master. Vous retrouverez ici un comparatif des avantages et la liste complète des commandes disponibles pour chaque grade."
order: 355
---

# Les Grades

DecaCraft compte **trois grades** : **Citoyen**, **VIP** et **Master**. Chaque grade apporte plus de **confort** (téléportations, commandes pratiques, places supplémentaires), jamais de la puissance : ils ne remplacent pas la progression [Play to Win](Play%20to%20Win.md).

> **ℹ️ Les grades sont cumulatifs :** un VIP a aussi toutes les commandes du Citoyen, et un Master a aussi celles du VIP.

Tape **`/grades`** en jeu pour voir les grades du serveur.

## Obtenir un grade

Les grades s'achètent sur la **boutique du serveur**, accessible en jeu avec la commande **`/boutique`**.

| Grade | Prix |
|---|---:|
| **Citoyen** | Gratuit |
| **VIP** | 5 € |
| **Master** | 15 € |

> **💡 Astuce :** tu as déjà le grade VIP ? Il te suffit de **10 €** pour passer Master : tu ne repayes pas le VIP.

## Comparatif des avantages

| Avantage | Citoyen | VIP | Master |
|---|:---:|:---:|:---:|
| **Places au [market](/economy/)** | 10 | 15 | 20 |
| **Coffres Bêta [Master SDC](/mastersdc/)** | 40 par niveau | 500 d'emblée | 2000 (maximum) |
| **Parcelles en [monde créatif](/creative/)** | 1 | 2 | 3 |
| **Météo de ta parcelle** | ❌ | ✅ | ✅ |
| **Heure de ta parcelle** | ❌ | ✅ | ✅ |
| **Biome de ta parcelle** | ❌ | ❌ | ✅ |
| **Téléportation vers un joueur** | Sur demande (`/tpa`) | Directe (`/tp`) | Directe (`/tp`) |
| **Faire venir un joueur à toi** | ❌ | ❌ | ✅ (`/tpahere`) |
| **Retour à la position précédente** | ❌ | ✅ (`/back`) | ✅ |
| **Table de craft virtuelle** | ❌ | ✅ (`/wb`) | ✅ |
| **Restaurer sa faim** | ❌ | ❌ | ✅ (`/feed`, toutes les 3 min) |
| **Nombre de homes** | 3 + récompense de niveau du Play to Win (`/menu`) | 30 | 50 |
| **Kick pour inactivité** | Après 15 min | Après 2 h | Après 3 h |
| **Délai entre deux `/rtp`** | 1 min | 45 s | 30 s |

## Commandes du grade Citoyen

Le grade **Citoyen** est celui de tous les joueurs. Voici toutes les commandes disponibles.

### Économie

| Commande | Effet |
|---|---|
| `/money` ou `/balance` | Voir ton solde d'argent |
| `/baltop` | Voir le classement d'argent du serveur |
| `/pay <pseudo> <montant>` | Donner une somme d'argent à un joueur |
| `/sell <hand/inventory>` | Vendre l'objet de ta main ou tout ton inventaire |
| `/worth <hand/inventory>` | Voir la valeur de l'objet de ta main ou de ton inventaire |
| `/market` | Ouvrir le market |
| `/market add <prix>` | Mettre en vente l'objet de ta main au prix souhaité (10 emplacements) |

Plus de détails sur la page [L'économie](/economy/).

### Téléportation et déplacements

| Commande | Effet |
|---|---|
| `/sethome <nom>` | Créer un point de téléportation personnel (le nombre de homes dépend de ton [grade](#comparatif-des-avantages)) |
| `/home <nom>` | Te téléporter à un de tes homes |
| `/delhome <nom>` | Supprimer un home définitivement |
| `/rtp` | Te téléporter aléatoirement sur la carte où tu te trouves (délai entre deux utilisations selon ton grade) |
| `/tpa <pseudo>` | Envoyer une demande de téléportation à un joueur |
| `/tpaccept` | Accepter une demande de téléportation |
| `/tptoggle` | Désactiver les demandes de téléportation sur toi |
| `/tptrust <pseudo>` | Autoriser un joueur à se téléporter à toi malgré `/tptoggle` |
| `/sit` | S'asseoir |

### Communication

| Commande | Effet |
|---|---|
| `/msg` ou `/message` | Envoyer un message privé à un joueur connecté |
| `/r` | Répondre à la dernière personne qui t'a envoyé un message privé |
| `/mail <send/read/clear>` | Envoyer, lire et supprimer des mails. Ce sont des messages pour les joueurs **déconnectés** : ils les recevront à leur prochaine connexion |
| `/report` | Signaler un joueur ou un bug |
| `/afk` | Indiquer dans le tchat que tu es désormais AFK. Attention, tu peux être expulsé du serveur pour inactivité (délai selon ton grade) |

### Jeu et progression

| Commande | Effet |
|---|---|
| `/reward` | Ouvrir l'inventaire des récompenses |
| `/succes` | Ouvrir le menu des succès |
| `/vote` | Voir les liens de vote et activer les rappels Discord (voir [Vote et Vote Party](/vote/)) |
| `/sdc` | Ouvrir le menu de gestion de ta salle des coffres (voir [Master SDC](/mastersdc/)) |
| `/hdb` | Ouvrir le menu d'achat des têtes de décoration |
| `/hdb search <mot-clef>` | Rechercher une tête ou une catégorie de têtes |
| `/cosmetics` ou `/cosmetiques` | Ouvrir ton menu de cosmétiques |
| `/pvp` | Activer le PVP pendant **15 minutes**. Les **deux joueurs** doivent l'activer pour pouvoir se battre (voir le [règlement](/rules/#article-8--le-pvp)) |
| `/vsun` | Voter pour arrêter la pluie. Il faut **50 % + 1** des joueurs actifs |

### Informations et liens

| Commande | Effet |
|---|---|
| `/menu` | Ouvrir le menu du serveur |
| `/help` ou `/wiki` | Obtenir le lien du wiki |
| `/rules` | Ouvrir le règlement du serveur |
| `/staff` | Voir la liste des membres du staff |
| `/grades` | Voir les différents grades du serveur |
| `/discord` | Obtenir le lien du serveur Discord |
| `/boutique` | Obtenir le lien de la boutique du serveur |
| `/notif <annonce/events/patchnote>` | Ouvrir les dernières actualités du serveur |

## Commandes du grade VIP

Le grade **VIP** (`/vip`) ajoute ces commandes à celles du Citoyen.

| Commande | Effet |
|---|---|
| `/vip` | Informations sur le grade VIP |
| `/back` | Revenir à ta position précédente |
| `/wb` ou `/craft` | Ouvrir une table de craft virtuelle |
| `/tp <pseudo>` | Te téléporter **directement** à un joueur, sans demande |
| `/plot auto` | Revendiquer une **2<sup>e</sup> parcelle** en monde créatif (refais la commande) |
| `/plot home 2` | Te téléporter à ta 2<sup>e</sup> parcelle |
| `/plot flag set weather <clear/rain>` | Retirer (`clear`) ou mettre (`rain`) la pluie sur ta parcelle |

Autres avantages VIP : 30 homes, 15 places au market, 500 coffres Bêta d'emblée, une 2<sup>e</sup> parcelle créative, le choix de la météo et de l'heure de ta parcelle (voir [Monde Créatif](/creative/)), un kick pour inactivité repoussé à 2 h et un délai de `/rtp` de 45 secondes.

> **⚠️ Règle :** il est interdit de se téléporter sur un membre du staff ou à un joueur sans son accord.(voir le [règlement](/rules/#article-4--la-téléportation)).

## Commandes du grade Master

Le grade **Master** (`/master`) ajoute ces commandes à celles du VIP.

| Commande | Effet |
|---|---|
| `/master` | Informations sur le grade Master  |
| `/tpahere` | Envoyer une demande pour qu'un joueur se téléporte à toi |
| `/feed` | Restaurer ta barre de nourriture, toutes les **3 minutes** |
| `/plot auto` | Revendiquer une **3<sup>e</sup> parcelle** en monde créatif (refais la commande) |
| `/plot home 3` | Te téléporter à ta 3<sup>e</sup> parcelle |
| `/plot setbiome` | Choisir le biome de ta parcelle |
| `/plot flag set time <0-24000>` | Choisir l'heure du jour ou de la nuit sur ta parcelle (voir [Monde Créatif](/creative/)) |

Autres avantages Master : 50 homes, 20 places au market, 2000 coffres Bêta, une 3<sup>e</sup> parcelle créative, le choix du biome de ta parcelle (voir [Monde Créatif](/creative/)), un kick pour inactivité repoussé à 3 h et un délai de `/rtp` de 30 secondes.
Vous débloquez également l'accès à la boussole qui permet de se téléporter à l'endroit ciblé.

## Pages liées

- [Play to Win](Play%20to%20Win.md) : la progression, indépendante des grades
- [L'économie](/economy/) : le market et la monnaie
- [Monde Créatif](/creative/) : les parcelles et leurs options
- [Master SDC](/mastersdc/) : les coffres Bêta par grade
