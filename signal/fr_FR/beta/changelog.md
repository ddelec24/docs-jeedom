# Changelog plugin Signal  
  
    
> **IMPORTANT**  
>    
> S'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte.  

> **⚠️ À LIRE AVANT DE METTRE À JOUR**
>
> - **Debian 12 minimum (Debian 13 supportée) et Jeedom 4.4 minimum.** Sur Debian 10 ou 11, le plugin ne pourra plus être activé : ne faites pas cette mise à jour.
> - **Mise à jour de sécurité importante**, à effectuer dès que possible (voir « Sécurité » ci-dessous).  

  
# Version du 10/12/2026  

  - Logs : les erreurs de connexion passagères au démarrage ou au redémarrage de la machine ne s'affichent plus (une erreur n'est remontée que si l'API reste injoignable plus de 5 minutes)  
  - Envoi de fichier : un fichier introuvable ou vide est maintenant signalé en erreur.  
  - Possibilité d'envoyer à plusieurs destinataires ou groupes via le bloc code.
  - Possibilité de récupérer l'identifiant des groupes depuis la page de l'équipement (utile en scénario)  
  
# Version du 06/12/2026  

## Actions à faire après la mise à jour
  1. **Relancer les dépendances** depuis la page de configuration du plugin. Elles ont changé : `ffmpeg` est ajouté (nécessaire pour l'envoi de flux RTSP), et les modules Node du démon sont allégés.
  2. **Vérifier le service de communication avec l'API.** Le container est recréé automatiquement lors de la mise à jour, pour passer à la nouvelle configuration exigée par signal-cli-rest-api 0.102. Si l'« Etat du service API » n'est pas vert, cliquez sur **Installation/Réinstallation du service** et patientez. Vos numéros et votre configuration Signal sont conservés.
  3. Le démon redémarre de lui-même. Il n'est plus nécessaire de le relancer à la main après l'ajout d'un numéro.

## Sécurité
  - Correction de failles permettant, dans certains cas, l'exécution de commandes sur la box à partir du contenu d'un message (par exemple un scénario qui renvoie un message reçu). Les appels à l'API ne passent plus par le shell.
  - L'API Signal n'est plus accessible depuis le réseau local, seulement depuis la box elle-même. Auparavant, n'importe quel appareil du réseau pouvait utiliser l'API sans authentification, y compris pour lier un appareil à votre compte.
  - Le QR code de liaison est maintenant affiché directement par le plugin, dans une fenêtre.
  - Protection contre l'injection de code HTML ou JavaScript via les noms de groupes, de contacts ou d'expéditeurs.

## Changements de comportement (régressions possibles)
  - **Le mode de réception n'est plus réglable** : il est choisi automatiquement.
    - **Box 64 bits (x64, ARM 64)** : réception en temps réel pour **tous** les numéros (mode json-rpc-native, moins gourmand). Le choix du « numéro en écoute » disparaît.
    - **ARM 32 bits** : plus de réception en temps réel. Les messages sont récupérés une fois par jour. Ceux qui avaient activé la réception en temps réel sur ce type de box la perdent.
  - Paramètres supprimés de la configuration : « Réception des messages », « Numéro en écoute », « Port socket interne » et « Cycle ».
  - L'API n'est plus joignable depuis un autre appareil du réseau (par exemple un `curl` lancé depuis un PC vers `IP_jeedom:8099`). Il faut passer par la box en SSH.
  - **Message reçu** : les accents ne sont plus encodés (`Allumé` au lieu de `Allum&eacute;`). Adaptez les scénarios qui comparaient la version encodée.
  - **Expéditeur avec numéro masqué** (confidentialité du numéro activée dans Signal) : la commande « Numéro de l'expéditeur » reste vide. Dans « Message brut reçu », la clé `sourceNumber` est alors remplacée par `sourceUuid`.
  - Les messages, noms et messages bruts sont limités à 127 caractères, la taille maximale de l'historique Jeedom (115 caractères auparavant pour les messages).
  - Les apostrophes et guillemets sont envoyés tels quels. Auparavant, l'apostrophe était remplacée par `’`.

## Améliorations
  - Compatibilité avec signal-cli-rest-api 0.102 (fonctionnement sans droits root).
  - Un numéro peut être enregistré ou lié pendant que la réception en temps réel est active : plus besoin de jongler entre les modes.
  - Un numéro peut être supprimé même quand la réception en temps réel est active.
  - Le démon se reconnecte automatiquement à l'API en cas de coupure.
  - Un indicateur d'attente s'affiche pendant l'installation du service.
  - L'encart « Démon » est masqué quand le démon n'est pas nécessaire (ARM 32 bits ou aucun numéro configuré), pour ne plus afficher un « NOK » trompeur.
  - Le nom de l'expéditeur reprend le nom saisi dans votre liste de contacts quand Signal ne le fournit pas.
  - Plugin traduit en anglais, espagnol, italien, russe, portugais et allemand.
  - Désinstaller le plugin supprime aussi son container Docker.
  - Licence passée en GPL v3.
  - Scénario : nouvelle option **Mise en forme** (décochée par défaut) dans les actions d'envoi de message et de fichier, pour écrire en **gras**, *italique*, ~barré~, `monospace` ou ||spoiler|| (syntaxe rappelée au survol du point d'interrogation)

## Corrections
  - Erreur JavaScript `listSignalGroups` à l'ouverture d'un équipement nouvellement créé.
  - En réception quotidienne (ARM 32 bits), tous les messages en attente sont traités, et plus seulement le dernier.
  - Le nom de l'expéditeur est toujours mis à jour (auparavant, celui du message précédent pouvait rester affiché).
  - Un message identique au précédent déclenche bien un nouvel événement.
  - Les messages longs contenant des accents ou des emojis ne sont plus coupés au milieu d'un caractère.
  - Correction de l'affichage de la page de l'équipement quand le service est arrêté.
  - Les groupes quittés sur le téléphone ne sont plus synchronisés, et leur équipement est supprimé à la synchronisation suivante. Plus besoin d'attendre que Signal les oublie.  

# Version du 22/11/2026  
  - Mise à jour du client signal-cli-rest en version 0.102. Fix une vulnérabilité! mise à jour importante à effectuer dès que possible.  
  Merci de relancer le service dans la page de configuration pour que ce changement soit pris en compte.  
  Lien du [changelog complet](https://github.com/bbernhard/signal-cli-rest-api/releases/tag/0.102)  

# Version du 18/08/2026  
  - Suite à la [PR #6](https://github.com/ddelec24/plugin-signalapi/pull/6), ajoute la possibilité dans les scénarios de faire de la mise en forme.
  - Mise à jour du client signal-cli-rest en [Version 0.100](https://github.com/bbernhard/signal-cli-rest-api/releases/tag/0.100) 

# Version du 22/04/2026  
  - Mise à jour du client signal-cli-rest en version 0.98  
Merci de relancer le service dans la page de configuration pour que ce changement soit pris en compte.


# Version du 09/02/2024  
  - Mise à jour du client signal-cli-rest en version 0.80, suite au message `signal-cli version is too old for the Signal-Server`
  
# Version du 03/02/2024  
  - Mise à jour du client signal-cli-rest en version 0.80
  
  Merci de relancer le service dans la page de configuration pour que ce changement soit pris en compte.

# 17/08/2023  
  - Mise à jour de la librairie signal-api : version 0.67 (vous devez relancer les dépendances et relancer le service dans la configuration pour qu'elle soit en fonctionnement)  
  - La synchronisation des contacts est effectuée (les noms ne remontent pas, juste les numéros). Possibilité d'envoyer à un contact hors d'un groupe. (Demande de Biscwii)  
  
# 18/06/2023  
  - Exclusion du dossier contenant les pièces jointes lors du backup (évite d'alourdir le backup de jeedom)
  
# 10/03/2023  
  - Fix: Problème de redémarrage du container docker après une mise à jour ou un redémarrage de jeedom.  
  - Ajout: On peut désormais fournir un flux RTSP qui va durer 10sec avant d'être envoyé (voir documentation pour l'usage).  
  
# 27/01/2023  
  - Amélioration: Les groupes n'ayant pas de nom ne sont plus synchronisés.  
  
# 22/01/2023  
  - Nouvelle fonctionnalité: Cron journalier pour récupérer le dernier message. Lorsque l'on est pas en réception automatique des messages, il faut quand même recevoir un message régulièrement pour que la liaison fonctionne (désactivation si pas de réception dans les 35 derniers jours). Permet aussi la synchronisation des groupes sans avoir activé la réception automatique des messages. 
  
# 19/01/2023  
  - Amélioration: évite une erreur dans le fichier de log **http.error** lorsqu'on reçoit un message trop long. Message tronqué à 115 caractères maintenant.  
  - Fix: Lors de la suppression d'un numéro, on supprime les fichiers laissés par le service API en même temps.  
 
# 18/01/2023  
  - FIX: Dans certaines situations, des guillemets ou caractères spéciaux (retour ligne) pouvaient générer des erreurs dans jeedom.  
  
# 14/01/2023  
  - Possibilité d'envoi de fichiers depuis des commandes d'autres plugins (camera par exemple)  

# 29/12/2022  
  - Support des groupes. Il est désormais possible d'envoyer un message à un groupe signal. Voir documentation pour la mise en place.  

# 16/12/2022  
  - FIX: Suite redémarrage de la machine, le service ne se relançait pas seul. à Vérifier si la correction est fonctionnelle pour tous. (Il faut relancer les dépendances)  

# 14/12/2022  
  - Les retours à la ligne dans les messages sont désormais bien pris en comptes  
  
# 22/11/2022  
  - Upgrade du signal REST API en version 0.64  

# VERSION INITIALE - 16/09/2022
