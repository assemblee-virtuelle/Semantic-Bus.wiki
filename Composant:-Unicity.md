_à compléter_

Structure les données en vérifiant l'unicité par champs et répartit les données à la source.

### Exemple

Si on prend ces données : 

```js
{
 "bio",
 "écologie",
 "bio",
 "nourrir",
 "com",
 "énergie",
 "nourrir"
}
```

Après être passées par le composant d'unicité en mettant "key" en champs d'unicité, on aura

```js
{
 key {
  key : "bio",
  data {}
 },
 key {
  key : "écologie",
  data {}
 },
 key {
  key : "nourrir",
  data {}
 },
 key {
  key : "com",
  data {}
 },
 key {
  key : "énergie",
  data {}
 }
}
```

Comme on peut le voir, tous les doublons ont disparu! Il suffit ensuite de passer par le composant Root from path pour récupérer les valeurs de l'objet key.key et le tour est joué! 
Le composant peut également servir à supprimer des données qui aurait le même ID par exemple.

### Paramètres 

- **Champs de source**: Non obligatoire. 
- **Champs d'unicité**: Champs choisi sur lequel réaliser l'unicité. Il peut y en avoir un ou plusieurs.