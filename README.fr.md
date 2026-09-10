# Enigma Cube

**[English ↗](README.md)**

![Enigma Cube](https://f.cloud.github.com/assets/4077369/492751/e9cdff50-bae5-11e2-9402-00c6e70b44a7.jpg)

RPG d'exploration et d'énigmes en WebGL, dans un monde entièrement fait de cubes.
On résout des énigmes pour progresser, on discute avec les habitants, on relève de
petits défis pour marquer des points et figurer au top 10 de l'accueil.

Le dépôt contient le jeu **et** son back-office, dont l'éditeur de cartes 3D qui
permet de construire les niveaux à la souris et d'y poser des modules de gameplay.

> **Archive.** Le développement s'est arrêté à la **r12, le 25 mai 2013**. Le code
> vise PHP 5.2+ et le Three.js de l'époque : il est publié comme témoin de projet,
> pas comme base à déployer en production (`index.php` force `display_errors`, et
> les dépendances ont dix ans de failles derrière elles). Les liens d'origine
> (`enigmacube.com`, `openrpg.fr`, la vidéo de présentation) ne sont plus actifs :
> le domaine a été revendu, le site communautaire et la vidéo ont disparu.

## Architecture

Deux applications [Kohana](http://kohanaframework.org/) 2.3 côte à côte sur le même
noyau `system/`, et un moteur de jeu en JavaScript côté navigateur.

```
index.php          → jeu (redirige vers install/ tant que la base n'est pas configurée)
application/       → app Kohana du jeu : controllers, views, config, routes
admin/             → app Kohana du back-office, avec l'éditeur de cartes 3D
modules/plugins/   → modules de gameplay, un dossier par comportement
system/            → noyau Kohana 2.3 (vendored)
js/                → moteur de jeu Three.js
obj/               → 42 objets 3D (.blend) + leurs exports Three.js et vignettes
audios/            → 24 pistes : ambiances, pas, tirs, cris, orage
install/           → installateur web (schéma MySQL dans install/sql/)
```

### Le moteur de jeu

`js/class/` découpe le runtime en classes autonomes, chargées par `js/map.js`
(le jeu) et `js/editor.js` (l'éditeur) :

| Classe | Rôle |
| --- | --- |
| `Three.Map` | construction du monde en cubes, dégradation et cycle jour/nuit |
| `Three.Hero` | déplacement, saut, agrippement, nage et respiration sous l'eau |
| `Three.Collision` | collisions, y compris marches, petits cubes et blocs transparents |
| `Three.Person` / `Three.Bot` | PNJ : parole, quêtes, déplacement, montée de marches |
| `Three.Bears` / `Three.Dog` | animaux hostiles et leur IA d'attaque |
| `Three.Battle` | combats, tirs, lumière de coup de feu, dégâts |
| `Three.Item` | objets à ramasser sur la carte |
| `Three.Sound` | audio positionnel et ambiances |
| `Three.Overlay` / `Three.Inspector` | interface de jeu et outils de debug |
| `Three.Loader` / `Three.User` | chargement des ressources et session du joueur |

### Les modules de gameplay

Chaque module de `modules/plugins/` fournit son écran d'administration, son
comportement en jeu et ses libellés `fr_FR` : `article` (dialogue et réponse),
`checkpoint`, `move` (changement de carte), `quete`, `gameover` (piège mortel),
`html`, plus les éditeurs `map`, `item`, `light` et `sound`. Poser un module sur
une case de la carte depuis l'éditeur suffit à l'activer.

## Installation

Prérequis : **PHP ≥ 5.2**, **MySQL**, un serveur web servant la racine du dépôt.

1. Cloner le dépôt à la racine servie.
2. Vérifier que `system/config/database.php` est **absent** (ou vide) — sinon le
   supprimer, sa présence court-circuite l'installateur.
3. Ouvrir `index.php` : la redirection vers `install/` prend le relais et écrit la
   configuration ainsi que le schéma (`install/sql/creermonjeu.sql`).

Un serveur Node pour le mode multijoueur était en cours d'écriture ; il n'a jamais
été terminé.

## Ressources 3D

Les objets de `obj/` sont livrés en source `.blend` avec leur export JSON pour
Three.js et une vignette pour l'éditeur. La banque d'assets plus large de laquelle
ils viennent est dans le dépôt [Elements-3D](https://github.com/pasquelin/Elements-3D),
qui documente la provenance et la licence de chaque élément.

## Licence

Le code de ce dépôt est sous licence [MIT](LICENSE).

Cela ne couvre pas les composants tiers embarqués, qui restent sous la licence de
leurs auteurs : le noyau **Kohana 2.3** (`system/`, BSD), **Three.js**, **jQuery**,
**stats.js** et **facebox** (`js/lib/`), ainsi que les modèles 3D, textures et
pistes audio, dont plusieurs viennent de banques externes. Vérifiez la licence
d'un élément avant de le réutiliser ailleurs.

## Journal des versions
25 mai 2013 - **r12**

* Mise à jour des vignettes
* Ajout de nouveaux objets
* Respiration sous l'eau est prise en compte
* Amélioration déplacement dans l'eau
* Mise en place des skybox
* Mise en place du soleil (lumière)
* Image du sol prise en compte
* Correction bug couleur background
* Nettoyage panorama par skybox
* Correction Mysql
* Couleur ambience editable
* Correction far camera


20 mai 2013 - **r11**

* Gestion des bloc d'eau (On peut nager + audio)
* Affichage des objets ajouté manuellement sur l'éditeur de map
* Gestion de block transparent pour empecher un user de passer
* Ajout des objets 3D de blender
* Amélioration suppression geometry memory
* Possibilité d'éditer un objet et de le sauvegarder
* Mise a jour base de données
* Correction CSS GUI
* Retrait des zone
* Ajout de petit cube
* Base de donnée modifié
* Gestion des collision avec petit cube
* Image de chargement
* Ajout d'une classe qui gère les collisions
* Correctif bot, ils savent monter les marches
* Correction et prise en charge de l'environnement pour les PNJ pour l'attaque
* Correction PNJ déplacement
* Correction tire sur PNJ a travers décor
* Optimisation images
* Correction texte alerte
* Création vignette objet 3D
* Admin retrait regenerate map
* Ajout du profil
* Ajout du module de game over avec un nouvelle objet piège a pointe
* Amélioration UI mapping
* Mise a jour des objets (de nouveaux)


10 mai 2013 - **r10**

* Refonte de la partie audio, correction du bug lors de la premiere lecture et purge des fichiers inutiles
* Ajout de la parole sur les PNJ
* Amélioration sonore
* Retrait du clique continu dans l'admin de carte Issue #21
* Correction du déplacement d'un PNJ Issue #18
* Correction wireframe Ray en cas d'éloignement...
* Amélioration AI des PNJ pour les attaques
* Correction collision PNJ
* Correction performance PNJ non visible
* Mise à jour de la base de donnée voir dossier install/SQL
* Supprimer un PNJ mort de la scène au bout de X cycle
* Optimisation squelette PNJ
* Changement de homepage login
* Audio homepage
* Correction image template
* Correction bug sur les items.
* Module de son avec sauvegarde lors du passage
* Gestion des lumières
* Ajout de la dégradation de map et de sa fréquence
* Effet de jour/nuit Issue #23
* Ajout de la possibilité de personnaliser le JS via l'administration
* Correction administration
* Correction langues


05 mai 2013 - **r9**

* Correction avec les bloc à position Y
* Ajout de la capture d'écran avec la touche P sur toutes les cartes dans ladministration et le jeu.
* Touche G pour afficher ou masquer la grille dans ladministration.
* Correction clique continu sur les modules
* Correction supprimer élément dans l'admin
* Ajout d'images
* Prise en charge es caractère en HD
* Correction transparence
* Correction selection class animal
* Mise a jour data
* Mise en place d'une lumière pour les coups de feu
* Amélioration admin bot (choix entre person, ours ou chien) Issue #16
* Gestion des items a ramasser sur la map
* Mise en place de nouveau sons
* Correction option quête - possibilité de rajouter un humain sur une quête


26 avril 2013 - **r8**

* Ajout du clique continu pour l'éditeur admin/public
* Admin + editor du jeu amélioré et prise en charge du bouton ESC pour déplacement de caméra
* Prise en compte de module uniquement pour placer les bots (fini le aléatoire)
* Ajout d'un champ réponse dans la partie article
* Amélioration visuel et éditorial
* Correctif de lien


22 avril 2013 - **r7**

* Read Me
* Mise en place d'un nouvelle position du personnage quand t'il s'agrippe.
* Correctif du grab
* Correctif de l'affichage


21 avril 2013 - **r6**

* Correction bug JUMP
* Correction déplacement
* Calcul différent pour collision entre bots


21 avril 2013 - **r5**

* Variables avec Math.PI
* Loader
* Retrait du gamepad car inutile à mon gout pour le moment (evite de polluer le code)
* Mise à jour SQL
* Correction wording


20 avril 2013 - **r4**

* Correction UI
* Score UI
* Gestion des scores
* Mise à jour des commentaires dans le code


19 avril 2013 - **r3**

* Mise a jour login et browser + mise en place de JQuery 2


17 avril 2013 - **r2**

* Refonte global de la page de login
* optimisation variables


8 avril 2013 - **r1**

* Refonte changement carte
* Réorganisation des fichiers


** Mise en ligne **