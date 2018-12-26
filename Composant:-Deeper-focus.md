Début de traitement d'un niveau de profondeur du flux.

Envoie les données une par une au composant suivant (B). Lorsque le traitement est terminé, envoie l'ensemble des données traitées au composant d'après (C). Ce composant devrait être utilisé en particulier avant les composants qui demandent un traitement lourd, comme le Geocoding, mais même avec tout type de composant de transformation. pour éviter des problèmes de mémoire.

### Paramètres

- **Chemin à inspecter pour les traitements qui suivent**: Si vide, l'objet entier sera envoyé. Si un chemin est spécifié (voir le composant [Deeper-focus](https://github.com/assemblee-virtuelle/Semantic-Bus/wiki/Composant:-deeper-focus) pour la syntaxe), seule cette partie du composant sera transmise pour traitement au composant suivant (B). Cependant, le composant C recevra les objets en entier.

- **Nombre de traitements parallèles**: Par défaut 1. Nombre d'objets à envoyer en même temps au composant suivant.

