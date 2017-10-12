C'est l'outil de base du développeur collaboratif ! 👍 Git est un *système de contrôle de version* (en anglais *version control system* ou VCS). Il permet à plusieurs développeurs de travailler *en même temps* sur un projet et de maintenir un historique des modifications apportées (ajout, modification ou suppression de fichiers) ! 🎉

### Git, à quoi ça sert ?

Git se révèle utile pour :

- 📖 Maintenir un historique des modifications apportées à votre projet ;
- 🌐 Mettre en ligne vos modifications pour qu'elles soient accessibles à tous, et réciproquement récupérer les modifications faites par d'autres développeurs ;
- 👥 Collaborer à plusieurs sur un projet ;
- 🕐 Récupérer une ancienne version de votre projet ou de certains fichiers grâce à l'historique.

## Comment utiliser Git ?

Git est principalement utilisé par la ligne de commande (Terminal sous Linux ou macOS, cmd ou PowerShell sous Windows). Si vous ne savez pas comment utiliser cet outil… vous allez apprendre ! :) Il existe cependant des interfaces graphiques. Je ne suis pas fan mais c'est à vous de voir !

Pour tirer pleinement profit des possibilités de Git (hint : partager votre code par la magie des internets !), il vous faut avoir un compte sur un hébergeur Git tel que GitHub. Créez donc votre compte sur GitHub si ce n'est pas encore fait :
https://www.github.com

## Le Git pratique

D'un point de vue conceptuel, Git vous permet de maintenir un graphe d'instantanés de votre projet, un peu comme un système de checkpoints dans un jeu vidéo. Ces instantanés (appelés "commits" dans le vocabulaire Git) sont organisés en séries appelées *branches*. Une branche n'est rien d'autre qu'une suite de commits mis les uns derrière les autres.

**Recommandation** : utiliser le système de branche pour travailler sur des fonctionnalités séparées ou indépendantes. Par exemple, si vous développez une fonctionnalité consistant à afficher un flux de tweets sur la page d'accueil d'un site, vous pourriez (devriez ?) le faire dans une branche appelée `home-tweets`.

## Ressources en ligne

Le [tutoriel de SitePoint](https://www.sitepoint.com/git-for-beginners/) qui vous explique les bases de Git, et notamment comment 

[Git - petit guide](http://rogerdudler.github.io/git-guide/index.fr.html) : Un mini-guide (labelisé "No deep shit" ^^) qui liste les principales fonctionnalités de Git.

[The Git Parable](http://tom.preston-werner.com/2009/05/19/the-git-parable.html) : un article qui vous explique le *pourquoi* de Git au travers d'une mise en situation.