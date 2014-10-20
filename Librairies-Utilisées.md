**# 1. Twitter Bootstrap** 
L'objectif principal du projet est de faire une interface simple et responsive. Dans cette logique, nous avons décidé d'utiliser la librairie Twitter Bootstrap nous permettant de modifier l'interface à l'aide de classes CSS issues de la librairie. 

**# 2. Jquery**
JQuery est une bibliotèque JS permettant de faciliter l'écriture de script JS. Il permet notamment : 
* Parcours et modification du DOM (y compris le support des sélecteurs CSS 1 à 3 et un support basique de XPath) ;
Événements ;
* Effets visuels et animations ;
* Manipulations des feuilles de style en cascade (ajout/suppression des classes, d'attributs…) ;
* Ajax ;
* Plugins ;
* Utilitaires (version du navigateur web…).

**# 3. Smarty**
Smarty est un moteur de template PHP permettant de structurer notre projet et ainsi d'améliorer la visibilité du code. Ainsi, celui-ci sera facilement compréhensible par les autres intervenants.

**# 4. Datatables**
DataTables est un plugin jQuery permettant de générer des tableaux en HTML. D'après une source (json, script externe...) ces tableaux peuvent être facilement triés, ordonnés, paramétrés...

**# 5. Twitter Bootstrap calendar**
En analysant l’existant, nous avons remarqué que le calendrier était fait en dessin (rectangle, cercle, ligne) ce qui donnait un rendu vieillissant et un code très lourd. Aujourd'hui, avec l'arrivée de bibliothèques et API, il n'est plus nécessaire de tout développer par soi-même. Nous avons donc utiliser un plugin bootstrap nous permettant l'accès à un système de calendrier personnalisable. Ainsi, avec un modèle json, nos événements sont chargés automatiquement dans le calendrier et à la bonne date.

**# 6. Google Charts API**
En observant l'ancien projet, nous nous sommes rendu compte que dans certaines vues, des diagrammes devront être affichés. Nous avons donc décidé d'utiliser Google Charts qui est une API permettant de réaliser des diagrammes de différents types (camembert, courbe, barres, nuages de points etc.)
