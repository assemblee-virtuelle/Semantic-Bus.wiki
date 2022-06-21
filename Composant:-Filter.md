Filtre les données. Seules les données qui passent le filtres seront passées au composant suivant.

### Exemples

Pour ajouter des objets ou des tableaux, lorsque vous appuyez sur le petit carré en haut à droite à l'intérieur du carré bleu, appuyer sur la flèche à droite du bouton "Append" et précisez Array pour tableau, Object pour objet et String pour affecter une valeur à un champs.
Dans l'exemple ci-dessous seuls les objets dont le `champ_1` vaut "Oui" mais le `champ_2` ne vaut pas "Oui" passeront le filtre.

$eq signifie égal à et $ne n'est pas égal à, $ exists interroge sur l'existence d'un champs.

```
{
  "$and": [
    {
      "champ_1": {
        "$eq": "Oui"
      }
    },
    {
      "champ_2": {
        "$ne": "Oui"
      }
    }
  ]
}
```

Pour avoir plusieurs conditions de filtrage, il faut utiliser un objet "$or" ou "$and" qui se décompose en un tableau de 2 ou plusieurs éléments.
"$and" permettra d'accumuler les filtres alors que "$or" permettra de choisir les données correspondantes à un des filtres.

Voici un autre exemple spécifiant que les objet error de l'objet address.lat ou adress.long ne doivent pas exister

```
{
 $or [
  {
    adress.lat {
     error {
       $exists : false
    }
   }
  }

  {
    adress.long {
     error {
       $exists : false
    }
   }
  }

 ]
}
```

Lorsqu'il n'y a qu'un seul champs à filtrer on peut procéder de cette manière : 

```
{
 addressString {
  $ne : adresse
 }
}
```

On peut également utiliser la clause `$where`
Ici par exemple on vérifie qu'un champs n'est pas non défini à l'aide du mot clé `this` : 

```
{
 $where : this.mail != undefined
}
```

### Fonctionnement technique

Utilise la syntaxe de la librairie Sift (https://github.com/crcn/sift.js) pour déterminer les conditions.

#### Branches

Il est possible d'utiliser deux composants Filter pour appliquer un traitement différent à des objets.

<table>
  <tr>
    <td rowspan="3">Input =></td>
    <td>Filter #1 =></td>
    <td>Output #1</td>
  </tr>
  <tr>
    <td>Filter #2 =></td>
    <td>Output #2</td>
  </tr>
</table>
