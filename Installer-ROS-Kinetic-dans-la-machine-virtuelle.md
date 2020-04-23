# INSTALLER ROS-KINETIC

A l'intérieur de la machine virtuelle créée précédemment, ouvir la page [http://wiki.ros.org/kinetic/Installation/Ubuntu](http://wiki.ros.org/kinetic/Installation/Ubuntu) pour copier les instructions.

## Configurez votre source.list

Faire :

`sudo sh -c &#39;echo &quot;deb [http://packages.ros.org/ros/ubuntu](http://packages.ros.org/ros/ubuntu) $(lsb\_release -sc) main&quot; \&gt; /etc/apt/sources.list.d/ros-latest.lis`

## Configurez vos clés

Faire :

`sudo apt-key adv --keyserver &#39;hkp://keyserver.ubuntu.com:80&#39; --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654`

## Installer ROS.

Faire :

`sudo apt-get update`
`sudo apt-get install ros-kinetic-desktop-full`

## Configuration de l'environnement

C'est pratique si les variables d'environnement ROS sont automatiquement ajoutées à votre session bash chaque fois qu'un nouveau shell est lancé. Faire :

`echo &quot;source /opt/ros/kinetic/setup.bash&quot; \&gt;\&gt; ~/.bashrc

source ~/.bashrc`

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