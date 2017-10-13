# Installer un éditeur de texte

Auteur : Florimond Manca

Vous voulez programmer ? Excellente nouvelle ! Pour ça, il va vous falloir un éditeur de texte. Oubliez le Notepad ou TextEdit, et laissez-moi vous présenter mon éditeur préféré : Atom !

> Il existe pléthore d'éditeurs de texte tels que Notepad++ (Windows), TextWrangler (Mac), Sublime Text (multiplateforme)... Je vous conseille Atom parce que c'est un éditeur agréable à utiliser, open source, extrêmement flexible et avec une très bonne communauté. Vous êtes libre de choisir et de développer votre *workflow* comme bon vous semble !

## Qu'est-ce qu'Atom ?

Atom un éditeur de texte open source développé par les équipes de GitHub. Il est "pensé pour les besoins du développeur du 21ème siècle". Atom est flexible, hautement personnalisable et disponible pour Windows, macOS et Linux. C'est un éditeur assez récent mais il y a déjà pléthore de packages et de plugins disponibles, souvent de très bonne qualité, afin de vous permettre de programmer toujours plus efficacement !

![Aperçu d'Atom](https://i.github-camo.com/74ab6e10d2ee7f653156773afa9d7becd47139b3/687474703a2f2f692e696d6775722e636f6d2f636f4f6c426e372e6769663f31)

## Installer Atom

1. Allez sur le site d'Atom : https://atom.io
2. Téléchargez Atom
3. Installez Atom en suivant les instructions
4. Enjoy !

## Atom et Git

Atom inclut par défaut des packages vous permettant d'intégrer Git à l'éditeur. Par exemple, le package [git-diff](https://atom.io/packages/git-diff) vous indique en temps réel l'état de votre repo local, en affichant les lignes ajoutées, modifiées ou supprimées dans la gouttière de l'éditeur. Le package [github](https://atom.io/packages/github) vous permet d'avoir une interface vers `git` (l'outil en ligne de commande) et de réaliser des opérations comme `git add`

## Les packages utiles

Quand vous installez Atom, un certain nombre de packages sont disponibles. Voici une liste d'autres packages qui peuvent vous être (très) utiles. N'hésitez pas à en suggérer d'autres !

### Général

Ces packages peuvent être déjà intégrés à Atom, mais je les indique tout de même car ils sont vraiment pratiques.

- [File icons](https://atom.io/packages/file-icons) : package tout simple qui associe une image et une couleur à chaque fichier afin de mieux les identifier dans Atom.
- [Highlight Selected](https://atom.io/packages/highlight-selected) : il vous permet de sélectionner toutes les occurrences d'un nom dans un fichier, simplement en double-cliquant dessus !
- [Merge Conflicts](https://atom.io/packages/merge-conflicts) : lorsque vous gérez des conflits suite à un merge sur Git, il n'est pas toujours facile de s'y retrouver. Ce package vous facilite la vie en rendant le processus beaucoup plus visuel.
- [Linter](https://atom.io/packages/linter) : ce package fait gagner un temps fou ! Il permet de détecter automatiquement des erreurs telles que les erreurs de syntaxe, les variables non-déclarées, etc... sans avoir besoin d'exécuter le code ! Cependant, Linter est le package de base, tout seul il ne fait pas grand chose : il faudra l'agrémenter d'un package par langage (voir l'exemple pour Python).

### Pour le développement en Python

- [autocomplete-python](https://atom.io/packages/autocomplete-python) : des autocomplétions pour Python
- [atom-django-templates](https://github.com/benjohnson/atom-django-templates) : ajoute le support du langage de templates de Django, avec des autocomplétions bien pratiques !
- [linter-flake8](https://github.com/AtomLinter/linter-flake8) : la version pour Python du linter de base (voir §Général). Avec ce package, les erreurs de syntaxe Python s'affiche directement dans l'éditeur, sans avoir besoin d'exécuter le code ! 🎉 Comme indiqué dans la documentation du package, `linter-flake8` suppose que vous ayez installé le package Python `flake8` (avec `pip` : `pip install flake8`). Évidemment, vous devez avoir installé le package Linter pour que celui-ci fonctionne.
- [python-autopep8](https://github.com/markbaas/atom-python-autopep8) : ce package formate automatiquement votre code afin qu'il respecte les conventions [PEP8](https://www.python.org/dev/peps/pep-0008/). En activant l'option "Format On Save" du package, vous pouvez rendre votre code plus "PEP8-compliant" en un clin d'œil ! Il suppose que vous ayez installé le package Python `autopep8` (avec `pip` : `pip install autopep8`).

### Pour le développement web (HTML/CSS/JS)

- [atom-bootstrap4](https://github.com/mdegoo/atom-bootstrap4) : un snippet qui peut générer un template Bootstrap4 avec `htmlb4 + Tab` et bien d'autres choses !
- [Pigments](https://atom.io/packages/pigments) : ce package vous montre les couleurs qu'il trouve dans vos fichiers directement dans l'éditeur ! Très pratique lorsqu'on veut avoir un aperçu d'une palette de couleurs, dans un fichier CSS par exemple.
- [Color picker](https://atom.io/packages/color-picker) : dans le même genre, ce package vous permet de sélectionner une couleur et inclut un nuancier intégré ! Cliquez droit sur un texte comme `rgb(126, 145, 233` et choisissez "Color Picker" pour afficher le nuancier.

## Customisez Atom avec les thèmes et les colorations syntaxiques

Vous pouvez customiser l'apparence d'Atom en installant des thèmes (qui gèrent l'apparence globale de l'interface) et des colorations syntaxiques (qui gèrent uniquement le panneau d'édition et colorent le code pour le rendre plus lisible).

Pour cela, ouvrez les préférences Atom et allez dans l'onglet Themes. Vous y trouverez une barre de recherche pour installer de nouveaux thèmes ou colorations ainsi que de quoi modifier le thème et la coloration actuelle. N'hésitez pas à [faire quelques recherches](https://atom.io/themes/) pour découvrir les thèmes les plus sympas !

Personnellement, j'utilise le thème de base [One Dark](https://atom.io/themes/one-dark-ui) et la coloration [GruvBox Plus](https://atom.io/themes/gruvbox-plus-syntax).

![Aperçu One Dark + GruvBoxPlus](media/wiki/installer-editeur/onedark-gruvboxplus.png)