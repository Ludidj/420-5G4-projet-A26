+++
title = "Notes de cours"
weight = 2
+++

Notes de cours sur votre sujet.

# 1. Introduction à Blender

## a) Qu'est-ce que Blender ?

Blender est un logiciel gratuit et open source qui permet de créer des animations 3D. Dans ce logiciel, on peut créer des visualisations 3D, comme des images, des animations ou même éditer des vidéos.

Blender est utilisé dans plusieurs domaines tels que le cinéma, les jeux vidéo, le design et aussi l'architecture. Ses nombreux paramètres de modification et fonctionnalités, par exemple, la possibilité d'animer des objets pour leur donner du mouvement au fil du temps, permettent à ses utilisateurs de laisser déborder leur imagination et de réaliser une vaste variété de projets.

Ce logiciel permet aussi de créer des scènes. Une scène, dans Blender, est comme un plateau de tournage virtuel contenant des objets (dans ce concept, nos objets sont nos planètes), l'éclairage et la position de la caméra (le point de vue de l'écran).

## b) Les composantes d'une scène dans Blender

**Les objets :**

Les objets sont des éléments que l'on place dans notre scène. Ils peuvent être sous forme de cube, de cercle ou selon la forme que vous désirez (niveau complexe). Dans ce projet de système solaire, nous utilisons principalement des sphères.

**Les lumières :**

Les lumières sont utilisées pour éclairer les objets et ajouter de la vie dans la scène pour la rendre plus réaliste.

**La notion de coordonnées :**

Dans un environnement 3D, les coordonnées sont divisées en 3 axes:

- X : horizontal
- Y : profondeur
- Z : vertical

Elles sont utilisées pour placer un objet à un endroit précis.

## c) Rotation, Location et Scale

Blender possède 3 propriétés de transformation fondamentales qui désignent la façon d'exister d'un objet dans un environnement 3D selon les trois axes mentionnés précédemment.

**La position (Location) :**

C'est l'emplacement de l'objet.

**La rotation (Rotation) :**

Cette propriété permet à l'objet de faire un 360 sur lui-même ou de changer d'orientation.

**L'échelle (Scale) :**

Modification de la taille de l'objet.

**La caméra :**

Elle expose le point de vue de la scène. On peut la voir du haut, de côté ou de plein d'autres côtés. On peut aussi décider de zoomer, de bouger la scène du côté droit ou du côté gauche.

---

# 2. API Python de Blender

Saviez-vous que Blender détient un interpréteur Python ? L'interpréteur Python exécute du code lorsque vous placez ou modifiez un objet, ou que vous faites différentes autres modifications dans le studio Blender. Ce document d'extension `.blend` est mis à jour. Il est aussi possible de le modifier manuellement. C'est l'outil de programmation principal qui sera utilisé dans ce projet.

L'intégration d'une API Python dans Blender est un concept qui rend plus facile l'automatisation des tâches qui sont toutes effectuées manuellement dans l'interface de Blender. De plus, on peut y développer des fonctionnalités personnalisées pour combler les besoins de notre projet.

Dans ce contexte, on utilisera l'API Python de Blender pour l'animation de notre système solaire, l'animation des trajectoires de nos 10 planètes et contrôler les différents paramètres de la fenêtre Tkinter.

**Le module bpy :**

Le module `bpy` permet d'accéder à nos objets Blender afin de modifier et manipuler les éléments d'une scène.Il sera notre outil principale puisque lon essaye d,integrer du python dans notre projet.

Les fonctionalit/ de ce module sont :


Cr/er et supprimer des objet 

**Creation d'une Sphere en python dans blender :**

voici une fonciton qui permet de creer une sphere :

```python
import bpy

# Creer une sphere
bpy.ops.mesh.primitive_uv_sphere_add(
    radius=1,
    location=(0, 0, 0)
)
```
voici le resultat si on change le rayon pour 5:
<img src="/420-5G4/images/Sphere.png" alt="Création d'une sphère avec Python dans Blender">
Notre sphere s'agrandit

quelques note: 

**ops**: nous odnne lacces aux operation qui son tpossible deffecuter dans blender 

**mesh**: indique que l,on travaille avec un objet  3d

**primitive_uv_sphere_add**: est la fonction qui genere une sphere selon les parametre radius et location(0,0,0) . // les 3 parametre de al focntion radius represente les 3 axes XYZ.

par exemple: si on regle els parametre de la fonction location pour location(3,0,0) la sphere sera deplacer de 3 unite par la droite sur laxe des X

suppression de la sphere:


```python

import bpy

bpy.ops.object.select_all(action='DESELECT')
bpy.data.objects.remove(bpy.data.objects["Sphere"], do_unlike=True)

```

ici, 

Objects: indique le type de l,operation. Dans ce cas si, ca concerne le sobjets

select_all : fonction qui permet de selectionner ou deselectionner les objets presents dans la scene

bpy.data.objects: donne acces a la liste des object disponible:

dans blender, on retrouve la liste avec le nom de chauqe objet dans longlet **scene collection**

<img src="/420-5G4/images/tutoriel.png" alt="onglet scene">

dans ce cas, le nom de lobjet a supprimer est "Sphere". cet action sera effectuee avec remove()

do_unlink=True: avec cette fonction il est retirer de toute les collection dont il fait partie


**ajout de camera et de lumiere**


# 3. Controler une scene avec tkinter

En tant qEtudiants en informatiques, je ne penses pas que vous avez besoi9n un introduction a tkinter mais laisser moi vous faire un petit rapelle: Cest une bibliotheque qui se charge des interface graphique dans python. Comme blender fait lusage unique de sa bibliotheque bpy, il est donc necessaire de faire communiquer les deux programmes .Dans ce projet, nous allons donc utiliser un fichier json en intermediaire.

Tkinter enregistras les commande et les parametre faite dans le fichier bpy , a laide du fichier json afin que ces composantes puissent communiquer ensemble. Cela fera en sorte que les commande seront appliquer a la scene

fonctionalit/es du projet dans tkinter

