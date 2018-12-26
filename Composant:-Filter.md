Filtre les données. Seules les données qui passent le filtres seront passées au composant suivant.

Utilise la syntaxe de la librairie Sift (https://github.com/crcn/sift.js) pour déterminer les conditions.

### Exemple

Dans l'exemple ci-dessous seuls les objets dont le `champ_1` vaut "Oui" mais le `champ_2` ne vaut pas "Oui" passeront le filtre.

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

### Branches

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