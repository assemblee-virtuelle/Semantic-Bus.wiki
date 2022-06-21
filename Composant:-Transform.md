Transforme un objet par mapping grâce à un objet transformation.

### Exemple 

Prenons cette donnée en exemple : 
`{ id : "2", fields { city : "Dar es salaam", contact : "biobuutz@gmail.com" } }`

Si l'on souhaite que les champs city et contact soient renommés en "addressLocality" et en "email", il suffit d'appuyer à droite dans le carré bleu, sur "append" deux fois et de rentrer ceci : 
```json
id : $.id
email : $.fields.Contact
addressLocality : $.fields.City
```

Vous noterez que pour accéder à un champs il suffit de faire `$.champs`.
Et pour accéder à un objet au sein de notre donnée, il suffit de mettre son nom après un signe "$" et de mettre le nom du champs recherché par la suite : `$.objet.champs`.

Ce qui donnera comme résultat : 
`{ id : "2", email : "biobuutz@gmail.com", addressLocality : "Dar es salaam" }`

Si l'on souhaite mettre le champs adressLocality dans un objet address, il suffit d'appuyer à droite du Bouton Append et de selectionner un objet.
On pourra par la suite y ajouter des champs comme on l'a fait précédemment.

```json
id : $.id
email : $.fields.Contact
address {
 addressLocality : $.fields.City
}
```

donnera donc : 
`{ id : "2", email : "biobuutz@gmail.com", address { addressLocality : "Dar es salaam" } }`

Prenons également cette donnée en exemple : 
`{ id : "3" , city : "Villenave d'Ornon" }`

### Fonctionnement technique 

Ce composant est capable de transformer la structure des données. Il se paramètre grâce à un objet de transformation qui décrit comment transformer la structure.
Il est basé sur cette librairie : https://www.npmjs.com/package/jsonpath-object-transform

### Paramètres

- **Détail des évaluations**: 
- **Conserver les champs de la source**: Permet de conserver les anciens champs de la source de données.
- **Version du Transformer**: V1 ou V2, les transformers agissent de manières différentes, la V2 étant la plus récente.