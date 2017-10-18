Vous souhaitez apporter des changements et améliorations au Wiki ? Superbe ! Voici comment procéder.

## Table des matières

- [Markdown](#markdown)
- [Modifier les pages du Wiki](#modifier-les-pages-du-wiki)
- [La navigation](#la-navigation)
- [Trucs et astuces](#trucs-et-astuces)

## Markdown

Markdown est un langage de balisage léger, très utilisé pour la rédaction de contenu éditorial à destination du web car il propose un formatage simple, facile à apprendre et à comprendre, et est de plus aisément transposable en HTML. GitHub utilise beaucoup Markdown et notamment pour les pages des Wiki !

Si vous ne connaissez pas Markdown ou avez besoin de vous rafraîchir la mémoire, jetez un oeil au [guide de GitHub sur Markdown](https://guides.github.com/features/mastering-markdown/) qui vous explique les bases de Markdown en 3 minutes chrono !

> Si vous avez [installé Atom](Installer-un-éditeur-de-texte), Atom vous permet d'éditer et de visualiser des documents Markdown avec [`markdown-preview`](https://atom.io/packages/markdown-preview).

## Modifier les pages du Wiki

### Par GitHub.com

La solution la plus simple consiste à passer par l'onglet Wiki du dépôt, là où vous vous situez probablement lorsque vous lisez ces lignes. Vous pouvez éditer les pages du Wiki si vous avez accès au dépôt en push (c'est le cas si vous faites partie de l'équipe `website`).

En revanche, cette solution est limitée car vous ne pourrez par exemple pas ajouter d'images à vos pages (voir [Ajouter des images](#ajouter-des-images)).

### En clonant le dépôt du Wiki

En réalité, Les pages du Wiki sont stockées par GitHub dans un dépôt tout-à-fait classique. Vous trouverez le lien de clonage dans la barre latérale du Wiki.

![Lien de clonage Wiki](media/clone-wiki-link.png)

#### Cloner le dépôt

```
$ git clone https://github.com/oser-cs/oser-website.wiki.git
```

Ceci créera un dossier `oser-website.wiki` dans le répertoire courant.

Vous pouvez maintenant faire vos modifications comme bon vous semble, créer des commits, etc, comme pour un dépôt local classique !

#### Envoyer les modifications

GitHub ne disposant pas de fonctionnalité de Pull Request pour les Wikis, vous ne pouvez envoyer vos modifications au dépôt distant que si vous avez accès au dépôt `oser-website` en push. C'est le cas si vous êtes propriétaire, administrateur ou membre de l'équipe `website`.

## La navigation

Comme vous avez pu le constater, une table des matières est disponible sur la page d'accueil et dans une barre latérale du Wiki. Celle-ci n'est pas générée automatiquement. Autrement dit : **il faut la garder à jour !** Si vous constatez un lien mort (GitHub vous proposera de créer la page si le lien est mal configuré), n'hésitez pas à faire la modification vous-même ! :wink:

### Faire référence à une page

Dans les pages Markdown du Wiki, on peut faire référence à une page grâce à un lien relatif au nom de la page, en convertissant les espaces du titre en tirets. Très concrètement, imaginez que vous ayez une page dont le titre est "Ma super page". Vous pouvez y faire référence de la façon suivante :

```
[Cliquez ici](Ma-super-page)
```

Notez que les accents sont également gardés dans l'URL relative. Ainsi une page appelée "Mon titre accentué" devient `Mon-titre-accentué` dans une référence.

## Trucs et astuces

### Ajouter des images

Pour illustrer vos pages, vous pourriez avoir envie d'ajouter des images. Sur le dépôt, un dossier spécial `media/` existe pour cela. Mettez-y vos images et référencez-les dans les pages grâce à un lien relatif.

Par exemple, si vous souhaitez ajouter une image `oiseau.png`, ajoutez l'image au dossier `media/` et dans le Markdown de la page, écrivez par exemple :

```
![Une image de volatile](media/oiseau.png)
```

C'est vraiment tout simple, en fait ! :wink:

> Il vous faudra bien sûr faire un `git commit` puis `git push` pour que les modifications apparaissent sur le Wiki du site (qui est basé sur le dépôt distant).