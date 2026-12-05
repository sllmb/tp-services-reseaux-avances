# TP 3 : Configuration et utilisation du Bureau à distance (RDP)

**Services Réseaux Avancés — L3 GLSI A — ESP / UCAD**

**Rédigé par :** DIENE Salamba

## Environnement

| Machine | Rôle | Système |
|---|---|---|
| Machine physique (hôte) | Client | Windows 11 Home |
| Machine virtuelle | Serveur | Ubuntu 25.10 (VirtualBox, réseau Host-only, IP 192.168.50.254) |

## 1. Vérification de l'édition de Windows

Le Bureau à distance de Windows ne peut faire office de **serveur** que sur
les éditions Pro, Entreprise ou Éducation. L'édition Famille (Home) peut
seulement s'y connecter en tant que **client**.

![Vérification de l'édition de Windows (About Windows)](media/01-edition-windows-home.png)

*Édition confirmée : Windows 11 Home — notre machine physique ne peut donc
pas servir de serveur RDP. Nous avons configuré le sens inverse : la
machine virtuelle Ubuntu comme serveur, et le client Windows comme client,
ce qui correspond de toute façon à notre architecture habituelle.*

## 2. Installation du serveur RDP sur la VM Ubuntu

Linux n'intègre pas de serveur RDP nativement. Nous avons donc installé
**xrdp**, qui fait le pont entre le protocole RDP et l'environnement
graphique de la machine :

```
sudo apt install xrdp -y
sudo systemctl enable --now xrdp
sudo systemctl status xrdp
```

![Installation et statut actif du service xrdp](media/02-installation-xrdp-actif.png)

*Le service xrdp est actif et écoute sur le port 3389.*

## 3. Connexion sécurisée via un tunnel SSH

Comme pour les services testés au TP1 (Apache, MariaDB), nous avons fait
passer la connexion RDP à travers un tunnel SSH, afin de la chiffrer :

```
ssh -L 13389:localhost:3389 slmb@192.168.50.254
```

![Tunnel SSH ouvert (port local 13389 → port distant 3389)](media/03-tunnel-ssh-rdp.png)

*Tunnel SSH établi : le trafic RDP vers la VM transitera entièrement dans
cette connexion chiffrée.*

Depuis l'outil **Connexion Bureau à distance** de Windows (`mstsc`), nous
nous sommes connectés à `localhost:13389`. Un avertissement de certificat
est apparu, car xrdp génère un certificat auto-signé qui ne correspond pas
exactement au nom `localhost` :

![Avertissement de certificat auto-signé](media/04-avertissement-certificat.png)

*Avertissement accepté : il s'agit de notre propre serveur, atteint via
notre propre tunnel chiffré.*

L'écran de connexion xrdp s'affiche ensuite, demandant les identifiants du
compte Linux :

![Écran de connexion xrdp (identifiants slmb)](media/05-ecran-connexion-xrdp.jpg)

## 4. Difficultés rencontrées

| **Difficulté** | **Constat** | **Solution appliquée** |
|---|---|---|
| Session déjà ouverte localement sur la VM | Lors de la première tentative, la connexion RDP se refermait aussitôt et nous ramenait au bureau Windows. | Nous avons déconnecté la session graphique locale sur la VM (bouton « Se déconnecter ») avant de relancer RDP, le même compte ne pouvant pas être affiché à la fois en local et via RDP. |
| Fermeture immédiate de la session malgré la déconnexion locale | Le problème persistait. Le journal `/var/log/xrdp-sesman.log` a révélé : « Window manager exited with signal SIGTRAP... This could indicate a window manager config problem », environ 1 à 3 secondes après le démarrage de chaque session. | GNOME Shell (l'environnement graphique par défaut d'Ubuntu) est connu pour être incompatible avec les sessions virtuelles de xrdp, faute d'accélération graphique disponible. Nous avons installé un environnement plus léger, XFCE (`sudo apt install xfce4 xfce4-goodies`), et configuré xrdp pour l'utiliser à la place de GNOME pour les sessions distantes, via `echo "xfce4-session" > ~/.xsession`, en conservant gdm3 comme gestionnaire d'affichage local. |
| Échec d'authentification ponctuel | Une tentative a échoué avec « User does not exist, or could not be authenticated » ; le journal a confirmé `pam_authenticate failed: Authentication failure`. | Simple erreur de saisie du mot de passe lors de cette tentative ; la connexion suivante, avec les identifiants correctement saisis, a été acceptée par le serveur. |
| Écran noir persistant côté client | Après correction des points précédents, le journal confirme que la session XFCE démarre et reste active sans erreur (plus de SIGTRAP), et qu'une reconnexion à cette session a bien été acceptée côté serveur (`++ reconnected session`). Malgré cela, la fenêtre RDP côté Windows est restée noire, y compris après redimensionnement de la fenêtre et redémarrage complet des services xrdp et xrdp-sesman. | Non résolu dans le temps imparti. La partie serveur fonctionne (session graphique active et stable), mais l'affichage ne parvient pas à s'actualiser côté client Windows. |

## 5. Bilan

Nous avons réussi à :

- confirmer que notre édition de Windows (Home) ne peut agir qu'en tant
  que client RDP ;
- installer et activer un serveur RDP (xrdp) sur la VM Ubuntu ;
- sécuriser la connexion RDP par un tunnel SSH, comme pour les autres
  services du TP1 ;
- diagnostiquer et corriger un plantage du gestionnaire de fenêtres
  (GNOME Shell incompatible avec xrdp) en basculant vers XFCE, avec une
  session graphique qui reste désormais active et stable côté serveur.

En revanche, nous n'avons **pas réussi à obtenir un affichage fonctionnel
côté client** : la fenêtre de connexion Bureau à distance reste noire,
alors même que les journaux serveur confirment une session graphique
valide et une reconnexion acceptée. Cette partie du TP reste donc
**incomplète**.

## 6. Conclusion

Ce TP nous a permis de comprendre les rôles respectifs de client et de
serveur dans le protocole RDP, ainsi que les limitations liées à
l'édition de Windows utilisée. La mise en place d'un serveur RDP sur
Linux via xrdp nous a aussi confrontés à une incompatibilité réelle et
documentée entre GNOME Shell et les sessions distantes, que nous avons su
diagnostiquer à partir des journaux système puis corriger côté serveur.
Le blocage final, purement lié au rendu de l'affichage côté client,
illustre la difficulté à diagnostiquer un problème qui ne se situe ni
dans la configuration réseau, ni dans l'authentification, ni dans le
service lui-même, mais potentiellement dans la négociation d'affichage
entre le client et le serveur RDP.
