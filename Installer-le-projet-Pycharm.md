Cette page explique comment installer PyCharm dans ubuntu.

# Téléchargement et installation

Installer la version gratuite de pycharm: 
```
sudo snap install pycharm-community --classic
```

Pour info, il existe aussi 
`sudo snap install pycharm-professional --classic`
(version professionnelle sous licence)
OU
`sudo snap install pycharm-educational --classic`
(version étudiants sous licence)

![Screenshot_1](https://user-images.githubusercontent.com/11695651/98682990-d3ad8c00-2364-11eb-92cd-ce8e3be374d5.png)
_Figure 1: Installation de pycharm-community_

Ouvrir PyCharm depuis le terminal et configurer

```
pycharm-community
```
OU
`pycharm-professional`
OU
`pycharm-educational`

![Ouverture de PyCharm](https://prnt.sc/upxemy)

Acceptez les conditions et cliquez sur "continue".
![Conditions d'utilisation](https://prnt.sc/upxf34)

Cliquez sur "Don't send".

Appliquez le thème sombre "Darcula" et cliquez sur "Next: Featured plugins".
![Dark mode](https://prnt.sc/upxfv8)

Ne changez aucun paramètres et cliquez sur "Start using PyCharm".
![Featured Plugins](https://prnt.sc/upxh5v)


_sources : [linuxconfig.org](https://linuxconfig.org/how-to-install-pycharm-on-ubuntu-20-04-linux-desktop)_

# Récupération du projet depuis Github

Au lancement de Pycharm, sélectionner "Get from version control".

Dans la fenêtre "Get from version control", donner l'url : `https://github.com/UCLy/INIT.git`

Cela lance le clonage du repository sur votre machine et la configuration du projet Pycharm.

# Installer l'environnement de simulation

Faire la même procédure que [3 Installer le simulateur Turtlebot dans Gazebo](https://github.com/UCLy/INIT/wiki/3.-Installer-la-simulation-Turtlebot-dans-Gazebo).

# Configurer Pycharm pour executer les interactions

## Installer rospkg dans Pycharm

Dans Pycharm, ouvrir la fenêtre settings (Figure 2) en suivant les menus :
```
File > Settings > Project: INIT > Python Interpreter 
```
![Install rospkg](https://user-images.githubusercontent.com/11695651/99514964-a2e4dc80-298c-11eb-9a1e-86f7d92861d6.PNG)
_Figure 2 Settings Project: INIT Python Interpreter_

Si le lien `Install packaging tools` est présent en bas de de la liste des packages, cliquer dessus.

Cliquer sur le bouton `+` en haut à droite de la liste des packages (Figure 2) pour ouvrir la fenêtre _Available Packages_.
Dans cette fenêtre, saisir `rospkg`.

## Préciser le chemin des librairies ROS

Revenir dans la fenêtre _Settings Project: INIT Python Interpreter_ (Figure 2).

Cliquer sur ⚙️ (à droite du champ _Python interpreter_) puis `Show All` dans le menu déroulant pour ouvrir la fenêtre _Python interpreters_.
Sur la droite de cette fenêtre, cliquer sur le bouton représentant une arborescence de répertoires. 

Cliquer sur `+` puis saisir `/opt/ros/melodic/lib/python2.7/dist-packages`.

# Exécuter les interactions

Lancer le simulateur Gazebo depuis un terminal s'il n'est pas déjà lancé :

```
roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch
```

Lancer les programmes pythons exécutables depuis le terminal Pycharm. Par exemple: 

```
./teleopNode.py
```
ou

Lancer run dans Pycharm

![Pycharm](https://user-images.githubusercontent.com/11695651/98710289-bd62f880-2383-11eb-9be8-096c5e6ca937.PNG)

