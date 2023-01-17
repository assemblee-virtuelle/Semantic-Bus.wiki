_Ne fonctionne pas? Voir la documentation de [Transformation](https://github.com/assemblee-virtuelle/Semantic-Bus/wiki/Composant:-Transform)_

# Informations sur la récursivité : 

## Quand en a-t-on besoin?

Quand on a besoin d'extraire toutes les données provenant d'une API qui ne renvoie qu'une partie limitée des données dans une url du type https://test.com/offset/500/page/1.
Cette APi sera appelée API source.
Nous allons donc trouver un moyen de parcourir toutes les "pages" différentes de données.
Pour ce faire il faut : 
1. Trouver une condition d'arrêt 
2. Mettre en place une boucle pour la récursivité ! 

## Composants utilisés  

![composants_bus](https://user-images.githubusercontent.com/63355855/212877468-5d09baa2-d0cc-4cdb-8912-c55bf00e05ba.png)

- 1er Http consumer : Get sur {£.body.urlNext} qui sera notre url de l'API source.

### Boucle partie du bas : 

- JS evaluation + transform : renvoient une url utilisée par 1er Http consumer. 
![image](https://user-images.githubusercontent.com/63355855/212878590-d5d2009d-9268-4967-b70b-e2a0af5c2df1.png)
- 2ème Http consumer : Post sur url API grappe de récursivité avec deeper focus activé
- Root from path : vers l'endroit où sont les données, ici le body de la requête
- Flat : avoir toutes les données à plat

### Boucle partie haut : 

- Root from path + keytoarray + flat : récupération des données de l'API source 

### Boucle fin : 

- Aggregate : permet de créer la récursivité en attendant qu'un tableau vide soit donné pour arrêter la boucle récursive. Permet de compiler toutes les données.
- Http provider : Api grappe.io 

### Suite : 

En général, il faudra créer une partie spécifique à la première initialisation avec l'url de l'API source contenant les premières données. Ici nous l'avons fait en dessous, avec un transformer donnant la première url et un http consumer en post sur l'API grappe.io

## Conseil

Pour un meilleur débuggage il est conseillé d'utiliser l'onglet paramétrer (pour augmenter le nombre de flux visibles) et l'onglet consulter (pour voir les flux sur lesquels on travaille).