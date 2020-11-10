Cette page reprend la procédure de la page [1 Installer une machine virtuelle Ubuntu](https://github.com/UCLy/INIT/wiki/1-Installer-une-machine-virtuelle-Ubuntu) mais avec les changements suivants: 

# Installation Ubuntu 18.04

## Télécharger Ubuntu 18.4

Télécharger **Ubuntu 18.04** depuis la page http://releases.ubuntu.com/18.04/

Prendre **ubuntu-18.04.5-desktop-amd64.iso**

## Installation

Suivre la procédure d'installation comme pour 16.04

A la fin de la procédure quand on obtient le message "Please remove the intallation medium, then press ESNTER", il n'y a rien de spécial à faire. Juste appuyer sur ENTER.

## Installation des mises à jour

S'il propose "Upgrade to version 20.04", décliner afin de bien rester en 18.4.

Par contre faire les mises à jour de la version 18.04

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install update-manager-core
```
Vérifier que le fichier release-upgrades a bien la dernière ligne `Prompt=lts` en tapant: 

```
cat /etc/update-manager/release-upgrades 
```
Lancer Software updater. Pour cela cliquer sur l'icone en haut à gauche et taper "updater" dans le champ de recherche.  

Dans la fenêtre "Software updater" cliquer sur "Install now".

# Installation ROS Melodic
(Procédure ici http://wiki.ros.org/melodic/Installation/Ubuntu)

Toujours dans "Sofware updater", aller dans l'onglet "Ubuntu software" et vérifier que "restricted", "universe" et "multiverse" sont cochés. 

