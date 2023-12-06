# How to modify ?

1. Be sure you have jekyll installed. If is not the case you can follow this tutorial : [https://jekyllrb.com/docs/](https://jekyllrb.com/docs/)
2. Clone this repo
3. Be sure you have the rights to modify the repo
4. Follow the following instructions

# ALL PAGES

Toutes les pages du site on été automatisé. Ainsi, vous pouvez ajouter des éléments ou des informations de manières simples et efficace, sans avoir à mettre le nez dans le code, en suivant les informations suivantes. 

## ABOUT
Pour cette page, vous pouvez ajouter des contributors super facilement. Pour faire ça, il vous suffit de vous rentre dans le dossier "_data" et dans contributors.yml.

Dans ce fichier vous allez trouver tous les contributors déjà présents sur le site sous forme de liste. Pour ajouter de nouveau contributor, il vous suffit de créer un nouvel item de cette liste en suivant la nomenclature suivante :
- pseudo: Pseudo du nouveau contributor
  image: 'lien vers l'image du contributor'
  url: lien vers l'url que l'utilisateur souhaite fournir

l'image n'est pas obligatoire et elle peut être un lien interne ou externe au projet. Si celle-ci est interne, pour garder une cohérence, veuiller la ranger dans le dossier asset>img>contributors>pseudo-du-contributor.jpg


## BLOG

## RESEARCH
Pour cette page, vous pouvez ajouter des research super facilement. Pour faire ça, il vous suffit de vous rentre dans le dossier "_data" et dans research.yml.

Dans ce fichier vous allez trouver toutes research déjà présentes sur le site sous forme de liste. Pour ajouter de nouvelles research, il vous suffit de créer un nouvel item de cette liste en suivant la nomenclature suivante :
- date: date de publication de la research
  title: title de la research
  authors: auteur de la research
  venue-journal: "venue de la research"
  url: lien vers la possibilité de lire la research

## HARDWARE
Pour cette page, vous pouvez ajouter des contributors super facilement. Pour faire ça, il vous suffit de vous rentre dans le dossier "_data" et dans contributors.yml.

Dans ce fichier vous allez trouver tous les contributors déjà présents sur le site sous forme de liste. Pour ajouter de nouveau contributor, il vous suffit de créer un nouvel item de cette liste en suivant la nomenclature suivante :

- title : baby Keycube
  description : The "Baby KeyCube" is a compact and portable version of the original cubic keyboard, designed for users on the go or those with limited desk space. It maintains the same innovative cubic design but in a smaller form factor.
  key-features : Compact size, wireless connectivity, customizable LED lighting, ideal for travel and small workspaces.
  git-link : https://github.com/keycube
  image : "../assets/img/post1.jpg"

## SOFTWARE

- title : 3D Typing Simulator
  description : Typing practice software that uses the cubic dimension to create an immersive experience. Users can practice typing on different faces of the cube.
  key-features : Compact size, wireless connectivity, customizable LED lighting, ideal for travel and small workspaces.
  category: game
  link : https://github.com/keycube
  image : "../assets/img/keyboardcustomization.png"
