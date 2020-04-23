# PREREQUIS

## S'assurer qu'Hyper-V est désactivé.

Si vous avez déjà fait de la virtualisation sur votre machine (par exemple avec Docker), alors il est possible qu&#39;Hyper-V soit activé. Il faut le désactiver pour utiliser VirtualBox.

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

## Créer une machine virtuelle Ubuntu (64 bits)

Ouvrir VirtualBox.

Cliquer sur le bouton « Nouvelle ».

Choisir le système d&#39;exploitation (Figure 2).

![Figure1_2](https://user-images.githubusercontent.com/11695651/80086043-6fa6b000-8559-11ea-8232-04a97a25bfc7.png)

_Figure 2 : Créer une machine virtuelle Ubuntu 64 bits_

Augmenter la taille de la mémoire de la machine à 2048 Mo ou plus (Figure 3).

![Figure1_3](https://user-images.githubusercontent.com/11695651/80086205-ab417a00-8559-11ea-94e4-2a9332ea288c.png)

_Figure 3 : Augmenter la taille de la mémoire à 2048 Mo._

Augmenter la taille du fichier a 20 Gio ou plus (Figure 4).

![Figure1_4](https://user-images.githubusercontent.com/11695651/80086398-ef347f00-8559-11ea-900a-dfdfa842bd7d.png)

_Figure 4 : Augmenter la taille du fichier à 20 Gio._

Pour information, la taille de la VM peut être augmentée ultérieurement mais c&#39;est un peu compliqué. Source [http://derekmolloy.ie/resize-a-virtualbox-disk/](http://derekmolloy.ie/resize-a-virtualbox-disk/).

![Figure1_5](https://user-images.githubusercontent.com/11695651/80086469-0e331100-855a-11ea-9a81-a6f291498da6.png)

_Figure 5 : Gestion des machines_

## Télécharger Ubuntu

Télécharger une version Ubuntu (dans notre cas la 16.O4) depuis [http://releases.ubuntu.com/16.04/](http://releases.ubuntu.com/16.04/).

Prendre desktop-amd64.iso

## Démarrer la machine virtuelle

Cliquer sur le bouton « Démarrer » (Figure 5 : flèche verte).

Sélectionner le disque Ubuntu téléchargé (Figure 6).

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

  1.
## Mise à jour de Ubuntu

Recensement des mises à jour :

Dans un terminal, taper :

sudo apt update

Mise à jour :

sudo apt upgrade

# INSTALLER ROS-KINETIC

Les instruction peuvent être copiées depuis le tutoriel [http://wiki.ros.org/kinetic/Installation/Ubuntu](http://wiki.ros.org/kinetic/Installation/Ubuntu)

## Configurez votre source.list

Faire :

sudo sh -c &#39;echo &quot;deb [http://packages.ros.org/ros/ubuntu](http://packages.ros.org/ros/ubuntu) $(lsb\_release -sc) main&quot; \&gt; /etc/apt/sources.list.d/ros-latest.lis

## Configurez vos clés

Faire :

sudo apt-key adv --keyserver &#39;hkp://keyserver.ubuntu.com:80&#39; --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654

## Installer ROS.

Faire :

sudo apt-get update

sudo apt-get install ros-kinetic-desktop-full

## Configuration de l&#39;environnement

C&#39;est pratique si les variables d&#39;environnement ROS sont automatiquement ajoutées à votre session bash chaque fois qu&#39;un nouveau shell est lancé.

Faire :

echo &quot;source /opt/ros/kinetic/setup.bash&quot; \&gt;\&gt; ~/.bashrc

source ~/.bashrc

## Dépendances pour la construction de packages

Faire :

sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential

## Initialiser rosdep

Avant de pouvoir utiliser de nombreux outils ROS, vous devez initialiser rosdep. rosdep vous permet d&#39;installer facilement les dépendances système pour la source que vous souhaitez compiler et est requis pour exécuter certains composants de base dans ROS.

Faire:

sudo apt install python-rosdep

sudo rosdep init

rosdep update

# CREER UN ESPACE DE TRAVAIL ROS

Faire (Figure 11) :

mkdir -p ~/catkin\_ws/src

cd ~/catkin\_ws/src

Dans /catkin\_ws/src faire :

catkin\_init\_workspace

Dans /catkin\_ws/src faire :

cd ..

![](RackMultipart20200423-4-1knxp9x_html_2c5acba0a9a31eae.png)

_Figure 11: Creation espace de travail ROS_

Dans /catkin\_ws faire (Figure 12):

catkin\_make

![](RackMultipart20200423-4-1knxp9x_html_b2d215d664a7d07.png) ![](RackMultipart20200423-4-1knxp9x_html_ed8d6684d242a665.png)

_Figure 12: catkin\_make_

## Dépannage

Il peut y avoir une difficulté si des messages apparaissent mentionnant python3.

[http://wiki.ros.org/indigo/Installation/Arch#User\_configuration](http://wiki.ros.org/indigo/Installation/Arch#User_configuration)

Si c&#39;est le cas il peut être nécessaire d&#39;ajouter des flag python2 :

catkin\_make -DPYTHON\_EXECUTABLE=/usr/bin/python2

5