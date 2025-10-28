# ATTENTION ANGULAR 20
Dans angular 20 Google on rendu moins clair le nommage par défaut des classes generé par angular cli.
Ce n'est pas très grave mais pour continuer de respecté les normes de clean code il faut reconfigurer votre projet pour garder un code clair et organiser.

Dans `angular.json` vous avez un champs `schematics` vide qui défini le comportement de angular CLI
```
"schematics": {
  
}
```
Ajoutez la configuration suivantes pour placer les composants, services et guards dans un dossier séparé ET ajouter explicitement le nom de la classe dans le nom du fichier et de la classe.
```
"schematics": {
  "@schematics/angular:component": {
    "path": "src/components",
    "type": "component"
  },
  "@schematics/angular:service": {
    "path": "src/services",
    "type": "service"
  },
  "@schematics/angular:guard": {
    "path": "src/guards",
    "typeSeparator": "."
  }
}
```
Un composant App redevient AppComponent.

C'est primordiale pour éviter de confondre composants et services, sans ça on va confondre : 
- UserComponent
- UserService

Sans oublié la complexité de l'import dans le cas ou deux classes on le meme nom alors que l'une et un service et l'autre un composant !
