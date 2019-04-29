<!-- TITLE: Notice du plugin Activity -->

Objectif du document
====================

Il s’agit de décrire les différentes fonctionnalités du plugin Gestion des activités.

Description générale
====================

Le plugin doit permettre à un collaborateur de disposer d’un point d’entrée unique pour la saisie de son activité.

Le collaborateur peut renseigner son activité :

-   **Non liés à des tickets** : Ajout d’activité via la sélection d’une plage horaire sur le calendrier intégré au plugin.

-   **Lié à des tickets** : au fil de l’eau au moyen de tickets GLPI (planification des tâches)

Il peut à tout moment consulter son activité pour le mois en cours ou les mois passés grâce à une vue calendaire récapitulative.

Une véritable gestion du temps des journées de travail est appliquée, soit en temps horaire dans le calendrier, soit en fractions de temps (0.25, 0.5, 0.75, 1) dans le compte rendu d’activité (CRA).

Si le cumul des durées des activités du jour est supérieur à 1, il est possible de répartir les temps sur les jours suivants.

Les jours fériés (ceux définis dans GLPI – Périodes de fermetures) sont pris en compte dans l’affichage du calendrier et du compte rendu d’activité.

Types d’activité
================

Le plugin « **Activités quotidienne** » ajoute 2 types d’activités dans le planning :

-   Les activités liées au ticket de GLPI, qui sont affichées en fonction des tâches réalisées dans les tickets de GLPI.

-   Les activités créées directement dans le planning, qui sont les activités natives du plugin.

Configuration de GLPI
=====================

Avant d’utiliser le plugin « **Activités quotidienne** », il est nécessaire de vérifier la configuration des horaires du planning de GLPI. Cela permettra de définir le nombre d’heures d’une journée de travail.

Cette configuration est accessible dans « **Configuration > Générale > Assistance** ».


![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/5b4ab7627092ab3ff84efbe098af5b33.png)

Définition des heures de travail de la journée
----------------------------------------------

Les heures d’une journée de travail sont prises en compte à partir de la configuration de GLPI. Par exemple de 08h à 18h, cela fait 9 heures.

Le plugin enlève systématiquement une heure de 13h à 14h, cela fait donc 8 heures travaillés dans la journée.

Installation du plugin
======================

Le plugin est contenu dans un dossier intitulé « activity ». L’installation sur GLPI se fait en copiant ce dossier dans le répertoire « plugins » de GLPI.

Il faut ensuite se connecter sur l’interface de GLPI et aller dans l’interface des plugins « **Configuration > Plugins** ».

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/83c44e8540e415dbc7d81c7a2207ab3e.png)

Ensuite appuyer sur le bouton « **Installer** » près du nom du plugin, puis « **Activer** ».

Le plugin est alors en état de fonctionner sur GLPI et est disponible dans le menu « **Outils** ».

Modification du cœur de GLPI
----------------------------

Une modification est à apporter dans un fichier de GLPI.

Ce fichier se trouve glpi/inc/html.class.php, il faut ajouter la ligne qui est présente ci-dessous (en vert):

Fichier patch pour la version GLPI 9.1.2 :

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/f7e2369e5bff77c655ab0dbb33fd5d3f.png)

La ligne qui est à ajouter :

Plugin::doHook('display_cmenu');

Droits
======

Les doits du plugin sont configurables dans « **Administration > Profil > [nom du profil]** ».

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/f3bd9c6e7c9b41087a03f24c16beae6a.png)

Les droits disponibles pour le plugin sont :

| **Droit**                           | **Description**                                                     |
|-------------------------------------|---------------------------------------------------------------------|
| Activité quotidienne                | Droit global du plugin                                              |
| Statistique et rapports             | Permet de voir le CRA                                               |
| Voir les activités / congés de tous | Permet de voir les congés et les activités de toutes les ressources |
| Demande de congé                    | Permet de faire la demande de congés                                |
| Valider les congés                  | Permet de valider les congés des ressources                         |

Configuration du plugin
=======================

Une page de configuration est disponible en cliquant sur le symbole

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/6d73db29b0f6b13582a47f826eca1734.png)

du plugin. Ou lorsque vous êtes dans la liste des plugins « **Configuration > Plugins** » de cliquer sur le nom du plugin « **Activités quotidienne** ».

Cette page permet d’activer ou non certaines options.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/f6a33c7b2a08eb1791d0218794aec3bd.png)

Dénomination de l’assistance interne
------------------------------------

Le menu « **Définir la terminologie pour l’assistance interne** » permet de choisir quel sera l’intitulé des activités provenant des tickets de GLPI. Cette option est configurable pour chaque entité de GLPI.

Configuration du plugin
-----------------------

Le menu « **Configuration du plugin** » permet :

-   D’activer ou non la répartition du temps : Si la somme des durées des activités d’un jour est supérieure à 1 jour, les temps peuvent être répartis sur les jours suivants. Cela est visible dans le calendrier et dans le compte rendu d’activité (CRA).

-   D’autoriser uniquement les activités paires : Si une activité ajoutée sur le calendrier à un nombre d’heure impaire, elle ne peut être ajoutée et un message d’erreur s’affiche.

-   De définir le principal client. Cela permet d’afficher un nom sur le PDF du CRA généré.

-   De définir le courriel destinataire des demandes de congés.

-   De définir les informations affichées dans le pied de page du compte rendu d’activité (CRA) généré en PDF.

Menu 
=====

Menu principal
--------------

Le menu principal du plugin regroupe toutes les fonctionnalités disponibles de la vue des activités quotidiennes et des congés.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/96aaa99016e6c9f92898caa73e17e4fd.png)

### Les activités quotidiennes 

La section des activités quotidiennes regroupe :

-   « **Ajouter une activité** » : Permet d’afficher le calendrier, et de gérer ses événements (ajout, suppression, mise à jour, déplacement, redimensionnement).

-   « **Liste des activités** » : Permet d’afficher la liste de toutes les activités créées, et de les modifier.

-   « **CRA** » (Compte Rendu d’Activité) : Permet d’afficher ses activités sous la forme d’un tableau contenant des valeurs en fractions de temps arrondis (0.25, 0.75, 0.5, 1). Dans ce menu il est aussi possible d’exporter son tableau de temps en PDF.

### Les congés personnels

La section des congés personnels regroupe :

-   « **Demande de congé** » : Permet d’ajouter un congé.

-   « **Liste des congés** » : Permet d’afficher la liste des congés créés, et de les modifier.

-   « **Valider les congés** » : Permet de valider les congés, si l’utilisateur est responsable d’au moins une ressource.

Menu latéral
------------

Le menu latéral permet d’accéder rapidement aux éléments décrits dans le menu principal. Il est visible en haut sur la droite de la fenêtre avec un calendrier

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/594a675eb4e66906ba79c137cc95507f.png)

qui permet de l’afficher ou de le cacher.

Ce panneau latéral renseigne aussi sur le nombre de congés dont l’option « **Utiliser ce congé dans le compteur** » est activé dans le type de congés.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/554d4cde29935783d277a25d1866c1da.png)

Activités quotidiennes
======================

Ajouter une activité
--------------------

Le menu « Ajouter une activité » affiche le planning contenant tous les événements de l’utilisateur en cours (par défaut) ou de l’utilisateur choisit dans la liste.

### Ajout

Dans ce calendrier les événements peuvent être créés en glissant le curseur sur la plage horaire voulue ou en cliquant sur la case « **Toute la journée** » en haut de chaque jour.

Après avoir sélectionné sa plage horaire un formulaire d’ajout apparait avec tout d’abord le choix du type d’événement (Activité quotidienne) puis un second formulaire pour l’activité :

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/55165367a92335a8bd1fab120a9da031.png)

### Modification/Suppression

Il est possible de modifier les informations d’une activité.

En cliquant sur l’activité concernée le formulaire suivant apparait :

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/8f58121036e412284233251929b37ff6.png)

En cliquant sur « **Sauvegarder** » les informations sont enregistrées, en cliquant sur « **Supprimer définitivement** » l’activité est supprimée du planning.

### Navigation

Un calendrier

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/72ad7a08f06a8adc56762a380a8c8ff7.png)

est disponible au-dessus du planning pour se positionner à une date précise.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/b78a8b31fb74e93c628267d6293b0af3.png)

Les flèches en haut à droite du calendrier servent à faire défiler les jours, semaine ou mois.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/e29f1a028569fd5400611dd1650d9553.png)

Le bouton « Aujourd’hui » permet d’afficher le calendrier au jour courant.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/8fcdc1c02ee1581e226ecb64dc9ebdd1.png)

### Vues

Il est possible de choisir 3 modes d’affichage : Jour, Semaine, Mois.

**Jour :**

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/37bdb879658ae3e6cca0c4bc18d97e72.png)

 **Semaine :**

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/41d4493aebf626221f4105d2bf68eceb.png)

**Mois :**

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/a921e4242b83c7ffb71dfd6a411f6d5a.png)

Liste des activités
-------------------

Le menu « **Liste des activités** » affiche la liste des activités créées. Il est possible de faire une recherche grâce au moteur de recherche de GLPI ou de modifier les informations de chaque activité.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/aa6bd8ddb5c6b4fffe6b9d9435d28c2c.png)

### Modification / Suppression

Il est possible de modifier les informations des activités avec les actions massives :

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/aa2df7365d79bbf254a0c07a4c629ff5.png)

Ou alors en cliquant sur le lien de l’activité dans la liste. Dans ce cas la page est redirigée vers le calendrier en mode « **Jour** » avec l’activité concernée.

Il est alors possible de cliquer sur l’activité et d’afficher son formulaire de modification.

CRA (Compte Rendu d’Activité)
-----------------------------

Le menu « **CRA** » affiche le tableau des activités sous forme de fractions de temps (0.25, 0.75, 0.5, 1).

Les informations sont filtrées par mois, années et utilisateurs.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/feba8b352a8590e3fa82df6dd16f0962.png)

### Fraction de temps

La fraction de temps est le cumul des durées de toutes les activités du jour, divisé par le nombre d’heures d’une journée de travail.

Le résultat est arrondi avec un seuil de 0.25 minimum et un plafond à 1. Les valeurs possibles sont donc :

-   0.25

-   0.5

-   0.75

-   1

Par exemple :

1 jour = 8h

6h / 1 jour = 0.75 jour

### Export PDF

En cliquant sur « Exporter le CRA », le CRA est généré au format PDF.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/c2c124a7955d2981d25216d5fc036d0a.png)

### Prendre un instantané du CRA

En cliquant sur « **Prendre un instantané du CRA** », un instantané du CRA au format PDF est enregistré dans GLPI et peut être consulté dans la base de document ou en bas de la page du CRA.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/2c421835830717b6322b2e5327cee5d4.png)

Plusieurs instantanés du même CRA peuvent être enregistrés pour le mois concerné.

### Tâches des tickets

Une option est disponible sur les tâches des tickets pour le prendre en compte ou non dans le CRA.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/362de325a6187816e0eafaf40a9fff5d.png)

Congés personnels
=================

Demande de congé
----------------

Le menu « **Demande de congé** » affiche un formulaire permettant d’ajouter un jour de congé sur une période.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/0db2c9a857483a725dca6cd7d5d419c3.png)

### Type de congés

Les demandes de congés doivent correspondre à un type de congé. Ces types de congés doivent être créés au préalable dans « **Configuration > Intitulé > Type de congé** ».

### Période de congés

Les demandes de congés doivent correspondre à une période de congé si on souhaite que ce congé soit décompté. Ces périodes de congés doivent être créés au préalable dans « **Configuration > Intitulé > Période de congé** ». Dans le compteur, les congés qui sont pris en compte sont les périodes de congés dont le nom court est « **CP** » ou « **RTT** ».

### Durée de congé

La période de congé est définie avec une date de début et de fin. Un critère supplémentaire permet de limiter la durée du jour de début et de fin :

-   Que le matin

-   Que l’après-midi

-   Jour entier (par défaut)

### Notifications

Un mail de notification peut être envoyé au responsable lors de la demande de congé. Cette notification se configure dans « **Configuration > Notifications > Notifications > New validation** ».

Valider les congés
------------------

Le menu « **Valider les congés** » s’affiche uniquement si l’utilisateur courant est responsable d’une ressource.

Il affiche une liste des congés à valider. Il est possible de les valider avec les actions massives.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/fd1533bdc0cdeae8a761df4ae8ec9d44.png)

Ou en cliquant sur le lien d’un congé, et en le validant dans le formulaire.

![](https://raw.githubusercontent.com/InfotelGLPI/activity/master/wiki/24c75ea63765c663fc64b9c216b9f958.png)

### Responsable

Pour définir son responsable, il faut l’ajouter dans « **Mes préférences > Activité quotidienne** ». Il peut y avoir plusieurs responsables par ressource.

Une fois le responsable ajouté, ce dernier pourra valider la demande de congé de sa ressource.

### Notifications

Un mail de notification peut être envoyé au responsable lors de la validation d’un congé. Cette notification se configure dans « **Configuration > Notifications > Notifications > Answer validation** ».

### Génération fichier texte/mail

Après avoir validé un congé, il est possible de générer un fichier texte ou d’envoyer un mail contenant les informations du congé et de la ressource concernée.

Note : Ce mail est envoyé avec l’adresse mail « **Courriel utilisé pour les congés** » configuré dans le plugin.
