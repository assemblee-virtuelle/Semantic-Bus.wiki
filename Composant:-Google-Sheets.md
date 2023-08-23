```diff
- ATTENTION, Ce composant n'est plus supporté. La librairie sheetrock utilisée n'est plus compatible avec les derniere version de linux alpine utilisé par le Bus Sémantique. Pour récupérer des données d'un sheet google 2 soultions sont possibles:
dfs
fsdfdsfsdf

- - passer par un intermédiare comme nocodeAPI ou un instance n8n
- - utliser l'API V4 de google avec une apikey. L'API V3 n'est plus disponible.
```
## utilisation de l'API V4

## Ancienne documentation obsolète

Interroge une feuille de calcul Google Sheets qui fournit un flux JSON.
La requête utilise ce langage : https://developers.google.com/chart/interactive/docs/querylanguage .

### Exemple 

Si votre url de Google Sheet est https://docs.google.com/spreadsheets/d/1snqE6leDkZlL61qQ4g-vUmiFjizJyN1OCVAhwWWKSm4/edit#gid=2024304766 et que vous souhaitez récupérer les données de la colonne A et B en commençant à la 5ème ligne.
Il faudra entrer `1snqE6leDkZlL61qQ4g-vUmiFjizJyN1OCVAhwWWKSm4/edit#gid=2024304766` en clé, "select A, B" dans "Sélectionner les colonnes du Google Sheets" et "5" dans "Commencer à partir de la ligne :".

### Paramètres 

- **Insérer la clé du Google Sheet**: La clé présente dans l'url du Google Sheets après `https://docs.google.com/spreadsheets/d` jusqu'à la fin.
- **Sélectionner les colonnes du Google Sheets**: Il faut y mettre le mot clé "select" puis la ou les lettres des colonnes (séparées par des virgules si il y en a plusieurs). Si rien n'est sélectionné, toutes les colonnes du Google Sheet sont récupérées.
- **Commencer à partir de la ligne (Offset)**: Numéro de la ligne à partir de laquelle commencer le traitement des données. Il me semble que les lignes figées sur les Google Sheets ne comptent pas dans le nombre des lignes comptabilisées.

