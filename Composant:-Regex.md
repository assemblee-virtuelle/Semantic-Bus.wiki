/!\ Disclaimer /!\  
Je ne suis pas la personne qui a codé ce composant.   
Je documente ici ce que j'ai compris du fonctionnement mais peut-être qu'il y a des erreurs  

Ce composant renvoie le résultat de la méthode javascript matchAll avec l'expression régulière donnée en paramètre
* Précisez la regex dans l'onglet général   
* Précisez le chemin de la propriété dans l'onglet DeeperFocus

Vous devez utiliser des parenthèses pour spécifier les éléments à capturer parmi ceux qui matchent l'expression régulière

Exemples : 
![image](https://github.com/user-attachments/assets/933b8b15-18cb-40c0-94d0-5fe1088dd37d)

![image](https://github.com/user-attachments/assets/6e7b32e3-cbb0-4242-aedd-4862a14c8993)

La regex `(.*)@.*` avec le chemin `slug` et l'objet suivant :  
`
{"slug":"email@provider"}  
` 
renvoie : `{"slug": [["email"]] }`  



La regex `(.*)@(.*)` avec le chemin `slug` et l'objet suivant :  
`
{"slug":"email@provider"}  
` 
renvoie : `{"slug": [["email", "provider"]] }`  


Vous pouvez alors utiliser les chemins `$.slug.0.0` et `$.slug.0.1` pour obtenir respectivement `"email"` et `"provider"`  



