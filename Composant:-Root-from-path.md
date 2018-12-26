Extrait une valeur selon son chemin.

### Exemple

Si l'on passe cet objet au composant, avec `data` comme valeur pour le champ "Chemin vers la valeur à récupérer et la mettre à la racine" :

```
{
  "success": true,
  "data": {
    "content": "Hello world !"
  }
}
```

On obtiendra ce résultat:

```
{
  "content": "Hello world !"
}
```

### Extraire un array

Pour extraire le contenu de `data` pour une array de ce type:

```
{
  [{
    "success": true,
    "data": {
      "content": "Hello world !"
    }
  }]
}
```

Utiliser `0.data` comme valeur du champ du composant.