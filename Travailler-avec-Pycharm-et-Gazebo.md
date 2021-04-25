# Update projet dans Pycharm

Click droit en bas à droite de la fenêtre Pycharm. Sélectionner la branche à récupérer dans le menu déroulant, puis faire "checkout" : 

![select_branch_turbobsn](https://user-images.githubusercontent.com/11695651/111967195-0aa46300-8af8-11eb-8683-bd4a3ff15718.PNG)


Dans la barre d'outils Git, sélectionner la flèche bleue "Update project"

![Git_update_pycharm](https://user-images.githubusercontent.com/11695651/111967930-e8f7ab80-8af8-11eb-9aed-68555241c956.PNG)

Ou bien, dans le menu Git faire "Pull".

Si des imports de packages ont été rajoutés dans le code : clicker sur l'aide contextuelle (ampoule) pour les importer.

# Lancer Gazebo depuis Pycharm

Lancer `roscore `depuis la fenêtre terminal de Pycharm: 

![run_roscore](https://user-images.githubusercontent.com/11695651/113863988-a5fd2f80-97aa-11eb-9a03-aed3c76462cf.PNG)

Lancer Gasebo depuis la fenêtre terminal de Pycharm: 

![roslaunch](https://user-images.githubusercontent.com/11695651/113864483-3b002880-97ab-11eb-8bbb-77c72f56261d.PNG)

# Ouvrir le modèle world Gazebo

Placer le modèle dans `~/catkin_ws/src/trutlebot3_simulations/turtlebot3_gazeob/models`. Par exemple "La_Maisonnette" :

![la_maisonnette](https://user-images.githubusercontent.com/11695651/112011789-e44aeb80-8b28-11eb-8dc4-c9355f294a7e.PNG)

Dans Gazebo, onglet Insert, ouvrir le modèle: 

![gazebo_la_maisonnette](https://user-images.githubusercontent.com/11695651/112011854-f462cb00-8b28-11eb-8c8b-f40ad53bff72.PNG)

Pour bouger la caméra dans gazébo:
* Click gauche et déplacer: translation
* Click droit et déplacer: zoom
* Click molette et déplacer: rotation

## Debugger: 

Attention si on clique sur "Add Path", ca ouvre une fenêtre "Open directory" à laquelle on ne peut pas toujours accéder. La fermer à partir de l'icone Gazebo sur la droite. 

![Open_directory](https://user-images.githubusercontent.com/11695651/112012529-91bdff00-8b29-11eb-8489-7aac5878b09a.PNG)