# TP 4 : Bureau à distance avec VNC et noVNC

**Services Réseaux Avancés — L3 GLSI A — ESP / UCAD**

**Rédigé par :** DIENE Salamba

## Environnement

| Machine | Rôle | Système |
|---|---|---|
| Machine physique (hôte) | Client | Windows 11 Home |
| Machine virtuelle | Serveur | Ubuntu 25.10 (VirtualBox, réseau Host-only, IP 192.168.50.254) |

## 1. Différence avec RDP

Contrairement à RDP, qui tente de partager une session graphique déjà
ouverte sur la machine, **VNC lance sa propre session graphique
indépendante** (via un serveur X virtuel, `Xvnc`). C'est un protocole plus
simple et multiplateforme. **noVNC** est une variante qui permet de s'y
connecter directement depuis un **navigateur web**, via un pont
(`websockify`) qui convertit le flux VNC en WebSocket, sans installer de
client dédié.

## 2. Installation du serveur VNC et de noVNC

Sur la VM Ubuntu :

```
sudo apt install tigervnc-standalone-server tigervnc-common novnc websockify -y
```

![Installation de TigerVNC, noVNC et websockify](media/01-installation-tigervnc-novnc.png)

## 3. Configuration du mot de passe VNC

```
vncpasswd
```

![Configuration du mot de passe VNC](media/02-configuration-mot-de-passe-vnc.png)

## 4. Difficulté rencontrée : la session graphique ne démarre pas

C'est à cette étape que nous avons rencontré un blocage que nous n'avons
pas pu résoudre complètement dans le temps imparti. Nous détaillons ici la
démarche de diagnostic suivie, qui constitue en soi un travail d'analyse
réseau et système.

### 4.1. Premier symptôme

En lançant le serveur :

```
vncserver :2 -localhost yes -geometry 1280x800
```

la session se fermait systématiquement après 1 à 3 secondes, avec le
message :

```
Session startup via '/etc/X11/Xtigervnc-session' cleanly exited too early (< 3 seconds)!
```

![Message d'échec : session fermée trop tôt](media/05-session-exitee-trop-tot.png)

Pour écarter toute incertitude liée à une éventuelle instabilité de la
connexion SSH utilisée pour taper les commandes, nous avons reproduit
exactement le même test **directement dans le terminal local de la VM**
(ouvert dans la fenêtre VirtualBox elle-même, sans passer par SSH), avec
le même résultat :

![Terminal ouvert localement dans la fenêtre VirtualBox](media/03-terminal-local-vm.png)

### 4.2. Première piste : le script `xstartup`

Notre première hypothèse portait sur `~/.vnc/xstartup`, le script censé
démarrer l'environnement graphique. Par défaut, celui-ci lance
`startxfce4 &` (en arrière-plan) : le script se termine donc aussitôt, ce
qui fait croire à VNC que la session est finie. Nous avons corrigé cela
avec `exec startxfce4` (qui remplace le script par XFCE au lieu de
l'arrière-plan), ainsi que `unset SESSION_MANAGER` et `unset
DBUS_SESSION_BUS_ADDRESS` pour éviter que XFCE ne tente de se rattacher à
la session GNOME locale déjà ouverte. Le problème a persisté à l'identique.

### 4.3. Deuxième piste : le vrai script utilisé

En examinant le script système réellement invoqué par TigerVNC sur cette
version d'Ubuntu :

```
cat /etc/X11/Xtigervnc-session
```

![Contenu du script /etc/X11/Xtigervnc-session](media/04-script-xtigervnc-session.png)

nous avons découvert qu'il n'utilise **pas** `~/.vnc/xstartup`, mais
exécute `/etc/X11/Xsession`, le mécanisme standard de Debian/Ubuntu, qui
se base plutôt sur `~/.xsession`. Nous avons donc appliqué la même
correction (`unset` des variables + `exec startxfce4`) à ce fichier. Le
symptôme est resté identique : fermeture de la session en moins de 3
secondes, sans qu'aucune sortie de XFCE n'apparaisse dans les journaux.

### 4.4. Indices d'un problème plus profond

En isolant le serveur X virtuel de son script de supervision (en lançant
`Xtigervnc` directement, sans passer par l'utilitaire `vncserver`), puis
en exécutant la session manuellement, nous avons observé à plusieurs
reprises des **coupures de connexion SSH** survenant précisément au
moment où l'environnement graphique tentait de démarrer. En consultant le
journal noyau (`sudo dmesg -T`), nous avons également relevé :

- un plantage (segfault) du gestionnaire de fichiers **Nautilus**, un
  composant graphique de GNOME, sans rapport direct avec VNC ;
- plusieurs alertes répétées de type « workqueue ... hogged CPU », signe
  d'une pression sur le CPU de la VM ;
- des messages « VMware: No 3D enabled », déjà rencontrés lors du TP3
  (RDP), indiquant l'absence d'accélération graphique 3D sur cette
  machine virtuelle (pilote VMSVGA de VirtualBox).

L'ensemble de ces indices pointe vers une **fragilité générale de
l'environnement graphique de la VM** (accélération 3D indisponible,
ressources limitées), plutôt que vers une erreur de configuration précise
de VNC ou de noVNC — un constat cohérent avec le blocage similaire déjà
rencontré au TP3 avec xrdp et GNOME.

## 5. Bilan

Nous avons réussi à :

- comprendre et expliquer la différence de fonctionnement entre RDP et
  VNC (session partagée vs. session indépendante) ;
- installer et configurer un serveur VNC (TigerVNC) ainsi que noVNC et
  websockify sur la VM Ubuntu ;
- définir un mot de passe d'accès VNC ;
- mener une démarche de diagnostic structurée face à un échec de
  démarrage de session, en isolant successivement chaque composant
  (script utilisateur, script système, serveur X, journal noyau) jusqu'à
  identifier la cause la plus probable.

En revanche, nous n'avons **pas réussi à obtenir une session graphique
VNC stable**, ni par conséquent à tester la connexion client ou l'accès
via noVNC dans un navigateur. Cette partie du TP reste donc
**incomplète**, pour une raison qui semble dépasser la configuration
logicielle de VNC elle-même.

## 6. Conclusion

Ce TP visait à mettre en œuvre un serveur VNC et son accès via noVNC
depuis un navigateur, en complément du RDP étudié au TP3. La démarche de
diagnostic suivie — vérification du script utilisateur, puis du script
système réellement utilisé, puis isolement du serveur X et consultation
du journal noyau — nous a permis de remonter progressivement jusqu'à une
cause probable commune avec le blocage déjà rencontré au TP3 : les
limitations graphiques de notre machine virtuelle (absence
d'accélération 3D, ressources contraintes), plutôt qu'une erreur de
configuration de VNC en tant que telle. Ce TP illustre ainsi qu'un
problème réseau apparent peut en réalité trouver son origine dans
l'environnement système sous-jacent, et que savoir isoler les couches
(réseau, service, système graphique) est aussi important que la
configuration du service lui-même.
