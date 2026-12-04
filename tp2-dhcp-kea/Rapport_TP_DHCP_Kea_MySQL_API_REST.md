# TP 2 : DHCP avec Kea, backend MySQL et API REST

**Services Réseaux Avancés — L3 GLSI A — ESP / UCAD**

**Présenté par :** DIÈNE Salamba

**Environnement :** Ubuntu 25.10 sous VirtualBox et Windows 11 comme client

# 1. Introduction

Dans ce TP, nous avons pour objectif de mettre en place un service
d’attribution automatique d’adresses IPv4 à l’aide de Kea DHCPv4. Nous
configurons un réseau et une plage d’adresses, réservons une adresse à
un client identifié par son adresse MAC, enregistrons les baux DHCP dans
une base MySQL, puis interrogeons le serveur au moyen de l’API REST du
Kea Control Agent.

Nous avons réalisé les manipulations sur une machine virtuelle Ubuntu
25.10 exécutée avec VirtualBox. Nous avons utilisé une machine Windows
11 physique comme client DHCP. L’interface réseau Host-only du serveur
Ubuntu utilise l’adresse 192.168.50.254/24. Grâce à cette interface,
nous avons également conservé l’accès SSH depuis Windows.

# 2. Configuration du serveur DHCP avec Kea

## 2.1. Installation et préparation

Nous avons installé le serveur Kea DHCPv4 sur Ubuntu. Le service DHCP
écoute les requêtes des clients sur le port UDP 67. Nous avons rencontré
un conflit initial avec le service ISC DHCP ; nous avons donc arrêté ce
dernier afin de laisser Kea utiliser le port nécessaire.

> sudo systemctl stop isc-dhcp-server

Nous avons enregistré la configuration principale dans
/etc/kea/kea-dhcp4.conf. Nous l’avons vérifiée avec l’utilisateur de
service \_kea, notamment pour tenir compte des permissions et du profil
de sécurité du système.

> sudo -u \_kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf

## 2.2. Définition du réseau et de la plage d’adresses

Nous avons configuré le sous-réseau 192.168.50.0/24. Le serveur utilise
l’adresse 192.168.50.254 et nous avons défini une plage dynamique
comprise entre 192.168.50.100 et 192.168.50.150. Nous avons fixé la
durée de validité d’un bail à 4 000 secondes.

Grâce à cette configuration, nous permettons au serveur d’attribuer
automatiquement une adresse IPv4 aux clients qui en font la demande,
dans les limites de la plage définie.

## 2.3. Réservation d’adresse par adresse MAC

Nous avons configuré une réservation pour notre poste Windows 11. Kea
identifie ce client grâce à son adresse MAC 0A:00:27:00:00:12 et lui
attribue l’adresse 192.168.50.110. Après avoir renouvelé le bail depuis
Windows, nous avons bien obtenu l’adresse attendue.

- ipconfig /renew "Ethernet 3"

![](media/01-reservation-mac-ip-client-windows.png)

*Adresse IPv4 réservée sur le client Windows 11*

# 3. Vérification des échanges DHCP

Pour observer les échanges entre notre client et le serveur, nous avons
réalisé une capture réseau avec TShark sur l’interface enp0s3, en
filtrant les ports UDP 67 et 68.

- sudo tshark -i enp0s3 -f "udp port 67 or udp port 68" -w
  /tmp/dhcp-capture.pcap

En analysant cette capture, nous avons identifié les principales étapes
du processus DORA : Discover, Offer, Request et ACK. Nous avons ainsi
observé le client diffuser une demande de configuration, le serveur
proposer une adresse, le client demander cette adresse et le serveur
confirmer son attribution.

- sudo tshark -r /tmp/dhcp-capture.pcap -Y bootp

![](media/02-capture-tshark-sequence-dora.png)

*Échanges DHCP — séquence DORA*

# 4. Stockage des baux DHCP dans MySQL

## 4.1. Création de la base de données

Nous avons installé MySQL afin de stocker les informations relatives aux
baux DHCP dans une base de données relationnelle. Nous avons créé une
base nommée kea ainsi qu’un utilisateur SQL dédié nommé kea, puis nous
lui avons accordé les droits nécessaires sur cette base.

- CREATE DATABASE kea;

- CREATE USER 'kea'@'localhost' IDENTIFIED BY '…';

- GRANT ALL PRIVILEGES ON kea.\* TO 'kea'@'localhost';

Pour préserver la sécurité de notre installation, nous ne reproduisons
volontairement pas le mot de passe dans ce rapport et le conservons
confidentiel.

## 4.2. Initialisation du schéma Kea

Nous avons utilisé l’outil kea-admin pour créer dans MySQL les tables
attendues par Kea. L’initialisation s’est terminée avec succès et nous a
indiqué la version de schéma 22.2. Nous avons ensuite vérifié la base et
constaté la présence de 59 tables, notamment lease4, lease6, hosts et
dhcp4_subnet.

- sudo kea-admin db-init mysql -u kea -n kea -p

- SHOW TABLES;

![](media/03-initialisation-schema-mysql-kea.png)

*Initialisation du schéma MySQL Kea*

## 4.3. Configuration du backend MySQL

Dans le fichier /etc/kea/kea-dhcp4.conf, nous avons configuré MySQL
comme backend de stockage des baux, à la place du stockage local de type
memfile. Nous avons renseigné le type mysql, la base kea, l’utilisateur
dédié, l’hôte localhost et le port 3306. Après avoir validé la
configuration, nous avons redémarré le service Kea DHCPv4.

Après avoir renouvelé l’adresse sur notre client Windows, nous avons
exécuté une requête SQL sur la table lease4. Nous avons ainsi retrouvé
le bail correspondant à l’adresse 192.168.50.110 et à l’adresse MAC du
client.

- SELECT address, hwaddr, state FROM lease4;

Nous avons constaté que la valeur numérique enregistrée dans le champ
address correspond à l’adresse IPv4 stockée sous forme entière. Ce
résultat nous confirme que le bail attribué par Kea est bien enregistré
dans MySQL.

![](media/04-verification-bail-table-lease4.png)

*Vérification du bail dans la table lease4*


# 5. Administration du serveur avec le Kea Control Agent

## 5.1. Installation et communication

Nous avons installé le paquet kea-ctrl-agent afin de disposer d’une
interface HTTP permettant d’envoyer des commandes d’administration à
Kea. Dans notre configuration, le Control Agent écoute uniquement sur
127.0.0.1, au port 8000. Nous avons configuré la communication avec le
serveur DHCPv4 au moyen d’un socket Unix situé à
/run/kea/kea4-ctrl-socket.

Nous avons activé l’authentification HTTP Basic. Le mot de passe généré
est conservé dans le fichier /etc/kea/kea-api-password. Pour des raisons
de sécurité, nous ne faisons pas apparaître le contenu de ce fichier
dans les captures ni dans le rapport.

![](media/05-etat-service-kea-control-agent.png)

*État actif du service Kea Control Agent.*

## 5.2. Activation des commandes de gestion des baux

Nous avons ajouté la bibliothèque libdhcp_lease_cmds.so à la liste des
hooks de Kea DHCPv4. Cette extension nous permet de disposer de
plusieurs commandes de consultation et de gestion des baux, notamment
lease4-get-all. Après avoir validé la configuration et redémarré le
service, nous avons vérifié que la liste des commandes exposées par le
serveur incluait bien les commandes de gestion des baux IPv4.

## 5.3. Interrogation par API REST avec curl

Nous avons utilisé l’outil curl comme client HTTP pour envoyer des
requêtes POST au Control Agent. Nous avons d’abord exécuté la commande
list-commands afin de vérifier les commandes disponibles, puis la
commande lease4-get-all pour demander la liste des baux IPv4.

- curl -u "kea-api:\$(sudo cat /etc/kea/kea-api-password)" \\  
  -H "Content-Type: application/json" -X POST \\  
  -d '{"command":"lease4-get-all","service":\["dhcp4"\]}' \\  
  http://127.0.0.1:8000/

Nous avons obtenu une réponse contenant result: 0 et indiquant qu’un
bail IPv4 avait été trouvé. Elle contient notamment l’adresse
192.168.50.110, l’adresse MAC 0a:00:27:00:00:12, l’identifiant du
sous-réseau et la durée de validité de 4 000 secondes. Ce résultat nous
confirme que le Control Agent transmet correctement la commande à Kea et
nous retourne les informations du bail.

![](media/06-reponse-api-rest-lease4-get-all.png)

*Réponse de l’API REST — lease4-get-all*

# 6. Difficultés rencontrées et solutions apportées

Lors de la mise en place du serveur, nous avons dû effectuer plusieurs
vérifications et apporter différents ajustements. Nous avons traité les
difficultés progressivement, en analysant les messages d’erreur, en
corrigeant la configuration ou en adaptant les commandes utilisées.

| **Difficulté**                                            | **Constat**                                                                                                                                                                                                                            | **Solution appliquée**                                                                                                                                                                                                                         |
|-----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Conflit sur le port DHCP (UDP 67)                         | Nous avons constaté que le service ISC DHCP était déjà actif et pouvait entrer en conflit avec Kea pour l’utilisation du port UDP 67.                                                                                                  | Nous avons arrêté le service ISC DHCP avec « sudo systemctl stop isc-dhcp-server », afin de laisser Kea prendre en charge les requêtes DHCP.                                                                                                   |
| Initialisation du schéma MySQL refusée                    | Nous avons d’abord rencontré un échec de la commande kea-admin db-init à cause des restrictions MySQL liées au binaire logging et à la création de fonctions.                                                                          | Nous avons ouvert une session administrateur MySQL et activé temporairement le paramètre « log_bin_trust_function_creators » au niveau global. Nous avons ensuite relancé l’initialisation du schéma, qui a abouti et indiqué la version 22.2. |
| Format JSON incorrect lors de l’appel REST                | Nous avons d’abord envoyé la commande curl sous forme de tableau JSON. Le Control Agent attendait un objet JSON à la racine et nous a retourné un message indiquant qu’il attendait une entrée de type map, mais avait reçu une liste. | Nous avons corrigé le corps de la requête en utilisant un objet JSON contenant les champs « command » et « service ». Nous avons alors obtenu une réponse correcte à la commande list-commands.                                                |
| Commandes de consultation des baux absentes               | Lors de notre premier contrôle avec list-commands, nous avons constaté que les commandes spécialisées de consultation des baux, dont lease4-get-all, n’étaient pas proposées.                                                          | Nous avons ajouté la bibliothèque de hook « libdhcp_lease_cmds.so » à la configuration de Kea DHCPv4. Après avoir validé la configuration et redémarré le service, nous avons retrouvé les commandes lease4 dans la liste.                     |
| Problème de droits lors de l’enregistrement d’une capture | Nous avons constaté que le premier emplacement choisi dans notre répertoire personnel n’était pas accessible en écriture avec les droits utilisés pour la capture réseau.                                                              | Nous avons enregistré le fichier de capture TShark dans le répertoire temporaire « /tmp », ce qui nous a permis de réaliser l’opération.                                                                                                       |

Ces incidents nous ont permis de mieux comprendre les dépendances entre
les services réseau, les permissions du système, le moteur MySQL et
l’interface d’administration REST. Ils nous ont également montré
l’importance de valider la configuration avant chaque redémarrage.

# 7. Bilan des résultats

Grâce aux tests que nous avons réalisés, nous pouvons confirmer les
points suivants :

- nous avons mis en fonctionnement le serveur Kea DHCPv4 sur Ubuntu ;

- nous avons configuré le sous-réseau 192.168.50.0/24 et la plage
  192.168.50.100 à 192.168.50.150 ;

- nous avons vérifié que notre client Windows reçoit l’adresse réservée
  192.168.50.110 en fonction de son adresse MAC ;

- nous avons observé les échanges DHCP Discover, Offer, Request et ACK
  avec TShark ;

- nous avons vérifié que les baux sont enregistrés dans la base MySQL
  kea ;

- nous avons vérifié que le Kea Control Agent répond aux commandes HTTP
  et que la commande lease4-get-all retourne le bail attendu.

# 8. Contre-épreuve : client avec une adresse MAC non réservée

Afin de vérifier que seule l’adresse MAC réservée obtient l’adresse
192.168.50.110, et qu’un client non reconnu reçoit une adresse
quelconque de la plage 192.168.50.100-150, nous avons ajouté une
seconde carte réseau virtuelle à notre VM Ubuntu (adaptateur 2, sur le
même réseau Host-only), afin de simuler un second client avec une
adresse MAC différente et non réservée (08:00:27:7d:be:54 sur
l’interface enp0s8).

Après avoir renouvelé le bail DHCP sur cette interface, nous avons bien
obtenu une réponse DHCPACK du serveur, mais pour l’adresse
192.168.50.13, c’est-à-dire une adresse **en dehors** de la plage
configurée (100-150). En interrogeant l’API REST du Kea Control Agent
(lease4-get-all), nous avons constaté qu’aucun bail n’était enregistré
côté Kea, y compris après plusieurs tentatives et un redémarrage complet
de la machine virtuelle. Le journal du service a par ailleurs révélé
l’erreur suivante au démarrage :

```
DHCPSRV_OPEN_SOCKET_FAIL failed to open socket: Failed to open socket
on interface enp0s3, reason: failed to bind fallback socket to address
192.168.50.254, port 67, reason: Address already in use - is another
DHCP server running?
```

Ce message indique qu’un autre processus occupe le port UDP 67 sur
cette interface avant même le démarrage de Kea, empêchant celui-ci
d’ouvrir son propre socket d’écoute. Nous n’avons pas réussi à
identifier ce second processus dans le temps imparti (il ne s’agissait
ni d’ISC DHCP, ni de dnsmasq, ni du serveur DHCP intégré de VirtualBox,
que nous avons chacun vérifiés et exclus). Nous n’avons donc pas pu
confirmer avec certitude que l’adresse 192.168.50.13 provenait bien de
Kea plutôt que de ce processus concurrent non identifié.

Cette contre-épreuve reste donc **incomplète** : elle montre qu’un
client avec une adresse MAC non réservée reçoit une adresse différente
de 192.168.50.110, ce qui est le comportement attendu, mais nous
n’avons pas pu vérifier avec certitude que cette adresse provient du
pool Kea plutôt que d’un service concurrent sur le même port.

# 9. Conclusion

Ce TP nous a permis de mettre en œuvre un service DHCPv4 avec Kea et
d’en vérifier le fonctionnement à plusieurs niveaux. Grâce à la
réservation par adresse MAC, nous avons attribué l’adresse attendue à
notre client Windows. Avec la capture TShark, nous avons observé le
déroulement du protocole DHCP, tandis que MySQL nous a fourni un
stockage persistant des baux. Enfin, nous avons utilisé le Kea Control
Agent et son API REST pour consulter les informations du serveur à
l’aide de commandes HTTP. À travers ces manipulations, nous avons
compris l’intérêt de combiner un service réseau, une base de données et
une interface d’administration pour faciliter le suivi et l’exploitation
d’un serveur DHCP.
