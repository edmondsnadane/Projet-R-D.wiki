Le dépôt github est organisé en différentes parties : 

 - Ancienne Version : contient l'ensemble de l'ancienne version de VTAgenda (consultation) que l'on peut lancer en local

 - Bdd : contient le script d'import de la base de données

 - Docs : contient la documentation relative au projet VT2

 - Recherche : contient l'ensemble des POCs des différentes librairies que l'on souhaitait utiliser dans le projet

 - Site : contient la nouvelle version de VTAgenda et est organisée de la manière suivante : 
     * API : ensemble des librairies utilisées dans le projet
     * config : fichiers de configuration du projet et d'accès à la BDD
     * css : tout les fichiers css
     * ics : fichier de VT2bis permettant la synchronisation avec les calendriers mobiles
     * img : images utilisées dans le site
     * js : tout les fichiers javascript du projet
     * script : tout les scripts php en liaison avec la BDD
     * template : ensemble des vues de l'application 
     * index.php : fichier php permettant de relier les pages entre elles et de récupérer les données via les scripts pour les insérer dans les templates de vues.