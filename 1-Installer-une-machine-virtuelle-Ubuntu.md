[Configurer l'environnement de travail](Configuration-de-l'environnement-de-travail) > 1 Installer un machine virtuelle Ubuntu

Cette page explique comment installer une machine virtuelle Ubuntu 16.4 en utilisant VirtualBox sous Windows 10.

# PREREQUIS

## S'assurer qu'Hyper-V est désactivé.

Si vous avez déjà fait de la virtualisation sur votre machine (par exemple avec Docker ou Windows subsystem linux), alors il est possible qu&#39;Hyper-V soit activé. Il faut le désactiver pour utiliser VirtualBox.

Accéder à la fenêtre « Activer ou désactiver les fonctionnalités Windows ». La méthode peut varier en fonction de la version de Windows. Une méthode possible est : clic droit sur l&#39;icône « Windows » dans la barre des tâches. Dans le menu contextuel qui apparaît, sélectionner « Programmes et fonctionnalités ». Dans la fenêtre « Programmes et fonctionnalités », sélectionner l&#39;onglet « Activier ou désactiver des fonctionnalités Windows ». Dans la fenêtre « Fonctionnalités Windows », décocher « Hyper-V » (Figure 1).

![Figure1_1](https://user-images.githubusercontent.com/11695651/80085749-f6a75880-8558-11ea-93fd-e4bcee75c095.png)

_Figure 1 : Désactiver Hyper-V_

Source : [https://stackoverflow.com/questions/56823151/vt-x-is-not-available-verr-vmx-no-vmx-when-starting-ubuntu-in-virtualbox](https://stackoverflow.com/questions/56823151/vt-x-is-not-available-verr-vmx-no-vmx-when-starting-ubuntu-in-virtualbox)

# INSTALLER ORACLE VIRTUALBOX

## Télécharger VirtualBox

Se connecter à [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

Choisir VirtualBox 6.1.4

## Installer VirtualBox

Voulez-vous installer ce logiciel de périphérique :

- Oracle corporation Controleurs de bus US…

## Créer une machine virtuelle qui contiendra une installation d'Ubuntu (64 bits)

Ouvrir VirtualBox.

Cliquer sur le bouton « Nouvelle ».

Choisir le système d&#39;exploitation (Figure 2).

![Figure1_2](https://user-images.githubusercontent.com/11695651/80086043-6fa6b000-8559-11ea-8232-04a97a25bfc7.png)

_Figure 2 : Créer une machine virtuelle Ubuntu 64 bits_

Augmenter la taille de la mémoire de la machine à 4096 Mo ou plus (Figure 3).

![Figure1_3](https://user-images.githubusercontent.com/11695651/80086205-ab417a00-8559-11ea-94e4-2a9332ea288c.png)

_Figure 3 : Augmenter la taille de la mémoire à 4096 Mo._

Augmenter la taille du fichier a 20 Gio ou plus (Figure 4).

![Figure1_4](https://user-images.githubusercontent.com/11695651/80086398-ef347f00-8559-11ea-900a-dfdfa842bd7d.png)

_Figure 4 : Augmenter la taille du fichier à 20 Gio._

Pour information, la taille de la VM peut être augmentée ultérieurement mais c&#39;est un peu compliqué. Source [http://derekmolloy.ie/resize-a-virtualbox-disk/](http://derekmolloy.ie/resize-a-virtualbox-disk/).

![Figure1_5](https://user-images.githubusercontent.com/11695651/80086469-0e331100-855a-11ea-9a81-a6f291498da6.png)

_Figure 5 : Gestion des machines_

## Configurer la VM ##

L'utilisation de Gazebo nécessite une certaine puissance de calcul. Vous pouvez augmenter le nombre de coeurs alloués à la VM à 4 (menu Configuration/Système/processeurs): 
 
![Configuration VM_4coeur](https://user-images.githubusercontent.com/11695651/82649667-df23c400-9c19-11ea-9b13-12e79b3e87d0.PNG)

## Télécharger Ubuntu 16.04

Télécharger la version **Ubuntu 16.04** depuis [http://releases.ubuntu.com/16.04/](http://releases.ubuntu.com/16.04/).

Télécharger le fichier **ubuntu-16.04.6-desktop-amd64.iso**

**ATTENTION:** si un message proposant de mettre à jour Ubuntu s'affiche, il faut refuser. Il faut bien rester en Ubuntu 16.4 xenial.

## Démarrer la machine virtuelle

Cliquer sur le bouton « Démarrer » (Figure 5 : flèche verte).

Dans la fenêtre "Choisissez le disque de démarrage", cliquez sur l'icone "dossier" et sélectionnez le fichier ubuntu-**16.04.6-desktop-amd64.iso** que vous venez de downloader (Figure 6).

![Figure1_6](https://user-images.githubusercontent.com/11695651/80086696-60743200-855a-11ea-9e02-921bb2ce4fa0.png)

_Figure 6 : Choisir le disque de démarrage_

## Dépannage

Quand Hyper-V est activé, on peut avoir le message d&#39;erreur de la Figure 7. Dans ce cas il faut désactiver Hyper-V comme indiqué dans la section Prérequis.

![Figure1_7](https://user-images.githubusercontent.com/11695651/80087004-ccef3100-855a-11ea-9843-a91b1c881826.png)

_Figure 7 : Echec_

# INSTALLER UBUNTU

Dans VirtualBox, sélectionner la machine virtuelle créée au 2.3. Cliquer sur Démarrer. Vous obtenez la fenêtre en Figure 8. Cliquer sur « Installer Ubuntu ».

![Figure1_8](https://user-images.githubusercontent.com/11695651/80087151-045ddd80-855b-11ea-80a9-0c6611a675da.png)

_Figure 8 : Installer Ubuntu._

Laisser le choix de langue « English ».

Dans la fenêtre « Preparing to install Ubuntu (Figure 9), il n&#39;est pas nécessaire de chocher « Install third-party software ».

![Figure1_9](https://user-images.githubusercontent.com/11695651/80087157-06c03780-855b-11ea-9e8c-b2cffb3df8ff.png)

_Figure 9 : Preparing to install Ubuntu_

Dans la fenêtre &quot;Installation type&quot; (Figure 10), Sélectionner « Erase disk ». Il s&#39;agit du disque virtuel de la machine virtuelle, non du disque physique.

![Figure1_10](https://user-images.githubusercontent.com/11695651/80087160-0889fb00-855b-11ea-8126-c98616125893.png)

_Figure 10 : Installation type_

Ensuite, choose your keyboard layout: French.

## Configurer votre machine virtuelle

Menu &quot;Périphériques&quot; &quot;Insérer Image CD des Addition invités

## Mise à jour de Ubuntu

Recensement des mises à jour :

Dans un terminal, taper :

```
sudo apt update
```

Mise à jour :

```
sudo apt upgrade
```

# Etape suivante

[Configurer l'environnement de travail](Configuration-de-l'environnement-de-travail) > [2. Installer ROS Kinetic](2.-Installer-ROS-Kinetic)