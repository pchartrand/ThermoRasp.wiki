# Interface utilisateur

J'ai choisi de faire une interface VVMM avec [Vue.js](https://vuejs.org). Trois actions sont possibles : 

- passer du mode mode manuel au mode automatique (et vice-versa), via une case à cocher
- changer la température cible (en mode manuel), via un champs d'entrée de nombre
- demander la température actuelle, via un bouton

![automatique](mode-automatique.png)

![manuel](mode-manuel.png)

La communication entre le composant et le serveur se fait en _REST_ via la librairie [axios](https://github.com/axios/axios).