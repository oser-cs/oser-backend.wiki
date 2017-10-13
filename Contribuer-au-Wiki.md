Vous souhaitez apporter des changements et améliorations au Wiki ? Superbe ! Voici comment procéder.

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

## Trucs et astuces

### Markdown

Les pages du Wiki sont écrites dans des fichiers `.md` (Markdown). Si vous ne connaissez pas Markdown ou avez besoin de vous rafraîchir la mémoire, jetez un oeil au [guide GitHub sur Markdown](https://guides.github.com/features/mastering-markdown/) qui vous explique les bases de Markdown en 3 minutes top chrono !

### Ajouter des images

Pour illustrer vos pages, vous pourriez avoir envie d'ajouter des images. Sur le dépôt, un dossier spécial `media/` existe pour cela. Mettez-y vos images et référencez-les dans les pages grâce à un lien relatif.

Par exemple, si vous souhaitez ajouter une image `oiseau.png`, ajoutez l'image au dossier `media/` et dans le Markdown de la page, écrivez par exemple :

```
![Une image de volatile](media/oiseau.png)
```

C'est vraiment tout simple, en fait ! :wink:
