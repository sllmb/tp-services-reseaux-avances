# TP 1 : Mise en place du protocole SSH

![Logo UCAD](media/00-logo-ucad.png)

**Services Réseaux Avancés — L3 GLSI A — ESP / UCAD**

**Rédigé par :** DIENE Salamba

## Introduction

Dans le cadre du cours de réseaux, ce travail pratique a pour objectif
de mettre en place une communication sécurisée entre une machine
physique et une machine virtuelle Ubuntu à l’aide du protocole SSH.
Après l’installation de VirtualBox et la configuration d’Ubuntu, nous
avons testé la connectivité entre les deux machines, puis établi une
connexion client/serveur. Enfin, nous avons généré et utilisé des clés
publiques et privées afin de renforcer la sécurité de
l’authentification. Ce rapport présente les différentes étapes de cette
mise en œuvre, les résultats obtenus, les conclusions tirées et
éventuellement les problèmes que nous avons rencontrés.

**Outils utilisés** : VirtualBox, Ubuntu, OpenSSH, terminal, invite de
commande Windows.

## Installation et configuration de la machine virtuelle

### Installation de VirtualBox

Afin de créer un environnement isolé pour nos tests, nous avons installé
**Oracle VirtualBox** sur la machine physique. Cet outil permet de
simuler une machine virtuelle et de gérer ses paramètres (mémoire,
disque dur, carte réseau).

### Création de la machine virtuelle Ubuntu

Nous avons créé une machine virtuelle Ubuntu (64-bit) avec 2 Go de RAM
et 20 Go de disque dur virtuel, puis installé Ubuntu à partir de l’image
ISO officielle en suivant l’assistant d’installation.

## Étape 1 : Installation de SSH

Une fois Ubuntu installé, nous avons configuré le réseau et installé le
service SSH depuis le terminal :

```
sudo apt update && sudo apt upgrade
sudo apt install openssh-server
systemctl status ssh
```

Lors de cette commande, nous avons constaté que le service **n’était pas
actif**. Le message indiquait que le démon SSH ne s’exécutait pas
correctement. Pour résoudre ce petit souci, nous avons entré cette
commande :

```
sudo systemctl enable ssh
```

## Étape 2 : Connexion SSH depuis le client

Nous avons identifié l’adresse IP de la VM (`192.168.50.254`) avec
`ip a`. Le test de ping depuis la machine physique a échoué pour deux
raisons :

1. **Mode NAT :** ne permet pas une communication directe. Nous avons
   donc choisi le mode Bridge, qui place la VM sur le même réseau que
   l’hôte.
2. **Pare-feu actif :** vérifié avec `sudo ufw status`. Après
   désactivation temporaire (`sudo ufw disable`), le ping a fonctionné.
   Nous avons ensuite ajusté le pare-feu pour autoriser les connexions
   nécessaires.

Grâce à cette configuration, nous avons pu établir avec succès la
connexion par ping et préparer l’accès SSH.

Enfin, nous avons tenté une connexion SSH depuis la machine physique :

```
ssh slmb@192.168.50.254
```

![Connexion SSH établie depuis le client Windows vers la VM Ubuntu](media/01-connexion-ssh-depuis-client.png)

*Connexion SSH établie avec succès depuis le client Windows.*

À ce stade, notre connexion SSH repose sur un chiffrement symétrique.
Une clé de session unique est générée et partagée entre le client et le
serveur, ce qui permet de sécuriser les échanges de données de manière
efficace. Cependant ce chiffrement n’est pas adapté à tous les
protocoles. Ainsi nous avons fait une authentification asymétrique : un
chiffrement asymétrique consiste à utiliser deux clés différentes (une
clé publique pour chiffrer et une clé privée pour déchiffrer).

## Étape 3 : Configuration des clés SSH

Après avoir validé la connexion SSH avec chiffrement symétrique, nous
avons mis en place une authentification asymétrique afin de renforcer la
sécurité et d’éviter l’utilisation systématique du mot de passe.

**1. Génération de la paire de clés**

Sur la machine physique (client), nous avons généré une paire de
clés publique/privée avec la commande :

```
ssh-keygen -t rsa -b 4096
```

Cette opération a produit deux fichiers :

- une **clé privée** (conservée sur le client et jamais partagée),
- une **clé publique** (destinée à être copiée sur le serveur).

![Génération de la paire de clés SSH sur le client Windows](media/02-generation-cles-client-windows.png)

*Génération de la paire de clés RSA 4096 bits sur le client Windows.*

Par souci de vérification, nous avons également généré une paire de
clés directement sur la machine virtuelle Ubuntu (serveur), ce qui nous
a permis de bien distinguer les deux rôles : seule la **clé publique du
client** doit être copiée vers le serveur, jamais l’inverse.

![Génération de la paire de clés SSH sur la VM Ubuntu](media/03-generation-cles-serveur-ubuntu.png)

*Génération d’une paire de clés RSA sur la VM Ubuntu (serveur), à titre de comparaison.*

**2. Copie de la clé publique sur le serveur**

Nous avons ensuite transféré la clé publique du client vers la machine
virtuelle Ubuntu :

```
ssh-copy-id slmb@192.168.50.254
```

**3. Connexion sans mot de passe**

Enfin, nous avons testé la connexion SSH :

```
ssh slmb@192.168.50.254
```

La connexion s’est établie avec succès, sans demande de mot de passe,
grâce au mécanisme de chiffrement asymétrique.

## Étape 4 : Tunnel SSH en ligne de commande

Le TP propose aussi de créer un tunnel SSH, c’est-à-dire faire passer un
autre protocole (par exemple HTTP ou MySQL) à travers la connexion SSH
déjà établie entre le client et le serveur. Concrètement, on redirige un
port local vers un port du serveur distant : tout ce qui est envoyé sur
ce port local est transporté de façon chiffrée jusqu’au serveur, puis
redirigé vers le service voulu (un serveur web ou une base de données
par exemple).

Pour cette étape, nous avons utilisé Apache comme service web, et
MariaDB comme base de données, tous deux exposés à travers le tunnel
depuis la machine virtuelle Ubuntu qui nous sert de serveur SSH.

**1. Installation et vérification du service web**

Sur le serveur, nous avons activé Apache et vérifié qu’il écoutait
bien sur le port 80 :

```
sudo systemctl enable --now apache2
sudo ss -tlnp | grep ':80'
```

![Activation d'Apache2 et vérification du port 80](media/04-activation-apache2-port80.png)

*Apache2 actif et en écoute sur le port 80.*

**2. Création du tunnel depuis le client**

Depuis l’invite de commande Windows, nous avons ouvert le tunnel SSH
en redirigeant le port local 1024 vers le port 80 du serveur :

```
ssh -L 1024:localhost:80 slmb@192.168.50.254
```

![Création du tunnel SSH vers Apache (port local 1024 → port distant 80)](media/05-creation-tunnel-ssh-apache.png)

*Tunnel SSH ouvert : port local 1024 redirigé vers le port 80 du serveur.*

**3. Vérification du tunnel côté client**

Sans fermer cette fenêtre, nous avons vérifié depuis une seconde
invite de commande qu’un port local était bien en écoute :

```
netstat -ano | findstr 1024
```

![Vérification que le port local 1024 est bien en écoute](media/06-verification-port-1024-ecoute.png)

*Le port local 1024 est bien en écoute côté client.*

**4. Test dans le navigateur**

Nous avons enfin ouvert la page suivante dans le navigateur,
toujours sans fermer le tunnel :

![Page Apache affichée dans le navigateur via le tunnel SSH (localhost:1024)](media/07-test-navigateur-via-tunnel.png)

*Page Apache du serveur affichée via le tunnel, sur `http://localhost:1024`.*

La page du site s’est affichée correctement sur le port local 1024, ce
qui confirme que le trafic HTTP a bien été redirigé vers le serveur
distant à travers la connexion SSH chiffrée, sans qu’aucun port web
n’ait eu besoin d’être ouvert directement sur le pare-feu.

**5. Tunnel vers la base de données MariaDB**

Nous avons ensuite testé un second tunnel, cette fois vers le port
3306 (MariaDB) du serveur, en redirigeant le port local 3307 :

```
ssh -L 3307:localhost:3306 slmb@192.168.50.254
```

![Création du tunnel SSH vers MariaDB (port local 3307 → port distant 3306)](media/08-creation-tunnel-ssh-mariadb.png)

*Tunnel SSH ouvert : port local 3307 redirigé vers le port 3306 (MariaDB) du serveur.*

Sans fermer cette fenêtre, nous avons vérifié depuis une seconde invite
de commande qu’un second port local était bien en écoute :

```
netstat -ano | findstr 3307
```

![Vérification que le port local 3307 est bien en écoute](media/09-verification-port-3307-ecoute.png)

*Le port local 3307 est bien en écoute côté client.*

Nous avons enfin interrogé la base de données à travers ce tunnel, avec
un client MySQL installé sur Windows :

```
mysql -h 127.0.0.1 -P 3307 -u slmb -p tpssh -e "SELECT * FROM etudiants;"
```

![Requête MySQL exécutée via le tunnel SSH, résultat de la table etudiants](media/10-requete-mysql-via-tunnel.png)

*Requête SQL exécutée à travers le tunnel, retournant les lignes de la table `etudiants`.*

La requête a renvoyé les deux lignes de la table `etudiants`, alors que
MariaDB n’écoute que sur 127.0.0.1 du serveur et n’est donc pas
accessible directement depuis une autre machine. Ce test confirme que le
tunnel SSH permet aussi de sécuriser l’accès à une base de données
distante, tout comme il l’a fait pour le service web.

## Conclusion

Au terme de ce travail, nous avons réussi à installer et configurer une
machine virtuelle Ubuntu sous VirtualBox, mettre en place le service SSH
et vérifier la connectivité avec la machine physique. Les tests réalisés
nous ont permis d’identifier et de résoudre différents problèmes liés au
mode réseau et au pare-feu. Nous avons aussi expérimenté
l’authentification par clés SSH, illustrant la complémentarité entre
chiffrement symétrique et asymétrique, puis mis en place deux tunnels
SSH, l’un vers le serveur web Apache et l’autre vers la base de données
MariaDB, ce qui nous a permis de constater concrètement l’intérêt du
tunneling pour sécuriser l’accès à des services distants qui n’écoutent
qu’en local sur le serveur. Ce projet nous a ainsi permis de mieux
comprendre les mécanismes de communication sécurisée et les enjeux de
configuration réseau dans un environnement virtualisé.
