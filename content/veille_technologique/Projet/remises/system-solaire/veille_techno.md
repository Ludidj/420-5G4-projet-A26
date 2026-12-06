+++
title = "Veille technologique"
weight = 1
+++

Les actions entreprises pour votre veille technologique.

Premisers prompts et reponses avec un LLM

choix de LLM: chat gpt

-requete envoy/e:

 "Quelles tâches peut-on automatiser dans Blender à l'aide de Python ? Quelles sont les nouveautés récentes concernant Python et son utilisation dans Blender ? Enfin, quels éléments seraient pertinents à explorer pour réaliser un système solaire automatisé avec Python dans Blender ?"

 reponse de chatGPT:

 "Recherche : l'automatisation de Blender avec Python

Blender est un logiciel de création 3D qui intègre Python afin de permettre aux utilisateurs d'automatiser certaines tâches. Grâce à son API Python, notamment le module bpy, il est possible de contrôler plusieurs fonctionnalités du logiciel sans devoir effectuer chaque action manuellement.
1. Quelles tâches peut-on automatiser avec Python dans Blender ?
Python permet d'automatiser plusieurs opérations :
Tâche	Exemple d'automatisation
Création d'objets	Créer des sphères, des cubes et d'autres formes 3D.
Positionnement	Placer automatiquement des objets dans une scène.
Matériaux	Attribuer des couleurs, des textures et des propriétés aux objets.
Animation	Programmer les déplacements et les rotations des objets.
Éclairage	Ajouter des lumières et modifier leurs propriétés.
Caméra	Positionner et orienter automatiquement une caméra.
Organisation	Créer des collections et classer les objets.
Rendu	Configurer et lancer automatiquement le rendu d'une scène.

Par exemple, au lieu de créer manuellement dix sphères, un script Python peut les générer automatiquement, leur attribuer des tailles différentes et les placer à des positions précises.
2. Les nouveautés récentes de Python dans Blender
Les nouveautés concernent principalement l'évolution de l'API Python et les possibilités offertes aux développeurs.

Blender 5.3, publié le 10 novembre 2026, apporte plusieurs améliorations à son API Python : 
Blender+1

- Gestion des couleurs : ajout d'identifiants standardisés pour améliorer la compatibilité entre les espaces colorimétriques.
- Nouveaux modules Python : OpenEXR et opentimelineio sont désormais disponibles comme modules intégrés.
- Bibliothèques de ressources : possibilité de créer et de consulter des bibliothèques de ressources définies par des extensions.
- Animation : ajout d'une fonction permettant de convertir les modes de rotation des objets et des os animés.
- Mathématiques : amélioration de certaines fonctions de mathutils, notamment les arbres KD en deux dimensions.
Blender 5.2 LTS a également apporté un changement important pour les scripts qui utilisent les Geometry Nodes : la manière d'accéder à certaines propriétés des modificateurs a été modifiée. Les anciens scripts peuvent donc nécessiter des adaptations. 
Blender+1


Il est important de comprendre que ces nouveautés ne rendent pas automatiquement la création d'un système solaire plus facile. Elles améliorent surtout les outils disponibles pour programmer et automatiser Blender.
3. Quels éléments explorer pour créer un système solaire automatisé ?
Pour ton projet, certains concepts de l'API Python sont particulièrement intéressants.


1. Création des planètes

Utiliser bpy pour générer automatiquement des sphères représentant le Soleil et les planètes, puis modifier leurs dimensions.


2. Positionnement et orbites

Utiliser les coordonnées et les fonctions mathématiques pour placer les planètes autour du Soleil et dessiner leurs trajectoires.


3. Matériaux et textures

Créer des matériaux différents pour représenter les couleurs et l'apparence des planètes.



4. Animation

Programmer la rotation des planètes sur elles-mêmes et leur déplacement autour du Soleil.



5. Caméra, éclairage et rendu

Configurer automatiquement la caméra, ajouter une lumière représentant le Soleil et générer une image finale.



4. Conclusion de la recherche
Pour réaliser ce projet, les éléments les plus pertinents à approfondir sont bpy, la création d'objets 3D, les matériaux, les coordonnées mathématiques et l'animation.

Python permettra d'automatiser la création et le positionnement des planètes plutôt que de devoir les ajouter une par une dans Blender. La partie visuelle, comme le choix des textures, de l'éclairage et de la caméra, pourra ensuite être ajustée directement dans le logiciel.

Il faudra toutefois distinguer une représentation visuelle d'une simulation astronomique réaliste : les distances, les tailles et les vitesses des planètes pourront être simplifiées pour rendre le système solaire plus facile à observer.
5. Sources à conserver
Voici les sources officielles utilisées pour cette recherche :
1. Documentation de l'API Python de Blender — référence principale pour apprendre à utiliser bpy.
2. Nouveautés de l'API Python de Blender 5.3 — changements récents de l'API.
3. Présentation de Blender 5.3 — nouveautés générales du logiciel.
4. Blender 5.2 LTS — changements et améliorations de la version à soutien prolongé.
5. Compatibilité des versions de Blender — changements pouvant affecter les anciens scripts."



requete enoyee:
comment controler des objet blender dans python

reponse:
u peux contrôler des objets dans Blender avec Python grâce à l'API intégrée de Blender appelée bpy.

L'idée est simple : tu crées tes objets dans Blender, puis tu utilises Python pour modifier leurs propriétés ou les faire bouger automatiquement.
1. Comment Python communique avec Blender
x.com
Blender possède déjà Python. Tu n'as donc pas besoin d'installer Python séparément pour contrôler les objets dans Blender.

Tu peux utiliser Python pour :
- Créer des planètes et des sphères.
- Modifier la taille et la position des objets.
- Faire tourner les objets.
- Modifier les couleurs et les matériaux.
- Créer des animations.
- Contrôler les mouvements selon des calculs mathématiques.
2. Exemple : contrôler un objet
Dans Blender :
1. Ouvre l'onglet Scripting.
2. Crée un nouveau script.
3. Écris ce code.
4. Clique sur Run Script.
import bpy# Récupérer le cubecube = bpy.data.objects["Cube"]# Modifier sa positioncube.location = (3, 0, 0)# Modifier sa taillecube.scale = (2, 2, 2)# Modifier sa rotationcube.rotation_euler[2] = 1.57
Résultat : ton cube se déplace, devient deux fois plus grand et tourne.
3. Exemple : faire tourner une planète
foro3d.com
Pour ton projet de système solaire, Python peut calculer la position des planètes.

Par exemple :
import bpyimport mathplanete = bpy.data.objects["Terre"]# Position de la planèteangle = math.radians(45)distance = 10planete.location.x = math.cos(angle) * distanceplanete.location.y = math.sin(angle) * distance
Ici :
- angle représente la position de la planète sur son orbite.
- distance représente sa distance du Soleil.
- cos et sin calculent sa position en 3D.
En changeant progressivement l'angle, tu peux faire tourner la planète autour du Soleil.
4. Qu'est-ce que tu dois faire toi-même et qu'est-ce que Python peut faire ?
Pour ton projet, tu pourrais répartir le travail comme ceci :
Travail	Réalisation
Créer les formes des planètes	Blender
Choisir les couleurs et textures	Blender
Placer le Soleil	Blender ou Python
Calculer les orbites	Python
Déplacer les planètes	Python
Faire tourner les planètes	Python
Animer le système solaire	Python
Important : Python ne remplace pas Blender. Il donne des instructions à Blender pour automatiser certaines actions.
5. Comment les deux fonctionnent ensemble ?
Python
Calcule les positions, les distances et les rotations.
Blender (bpy)
Reçoit les instructions et modifie les objets 3D.
sketchfab.com
Système solaire animé
Pour ton cours 420-5G4, je te conseillerais de commencer par apprendre à récupérer un objet déjà créé dans Blender et à le déplacer avec Python, avant de passer aux calculs des orbites.

Tu n'as pas besoin de maîtriser tout Python pour commencer.



Analyse de la reponse:

La reponses semble fiable car les sources cites proviennent du site officiele de blender, elle aborde les sujet pertinent que je vais devoir apprendre durant le developpement de mon projet, mais ne montre pas dexemple de code les explication ne sont pas assez detaillee.Les reponses de ce LLM comporte plusieurs index ce qui rend cela plus facile


Ressources et comparaison des resultats

1er source fournis par le LLM:

API Python de Blender
Blender Python API — Quickstart
-Le LLM  m'a fournis une source directement a partir du site web de blender , elle explique comment utiliser lAPI  et avoir acc'es au objets avec un fichier bpy.context

-Blender 5.3 — Python API Release Notes: c est une source qui prouve la gestion des module, couleur, 'a laide de bibliotheque de ressource , elle provient de site officiele de blender aussi

donc finalement, oui les artciles original sont bien resum/ et non extrapoler

comparaison methodologique

-Avec chat gpt, jai pue avoir une reponses rapide et que se trouve a etre fiable puisque le LLM cite les ces sources.Cela a peris d'avoir une vue d'ensemble sur les actions possible dans blender avec python et explique 'a sa facon comment ces deux interface agissent ensemble mais la recherche manuelle, est plus personaliser car elle contient different fonctionalite possible dans blender avec differente section expliquant chaque points
Par exemple, il explique comment utilsier blender dans une ligne de commande, ils contient des template afin de sinspirer ou etudier un travail deja complete afin de le reproduire, et aussi faire du python scripting


Source pivot

La ressource principale que je retient est celle du site officielle de lAPI python de blender : https://docs.blender.org/api/current/ .Elle montre comment python est utiliser pour automatiser les tache comme cr/eer une sphere modifier une scene et les animations.Elle contient beaucoup plus d explication technique des exemple et des template que lon peut utiliser. 


Le corpus pour les notes de cours

1.https://docs.blender.org/api/current/

raison: tout simplement parce que cest le site officiel de ou se passsera la majorite de la composition de mon projet, tout y est inscrit et il contient meme des template et exemple de code. puisque blender utilise des cle se toruvant sur le clavier pour coder, les combinaison de code des cles  pour exemple zoomer, modifier etc.. se trouve aussi sur ce site web ce que le rend tres pratique et utile au developpement de mon application.

2. video youtube: https://youtu.be/wNa3HuYTGNc?si=bCLgeGDayxN4vC_L

raison: cest une video qui demontre comment faire un systeme solaire 3D dans blender.Cette video de servirai en partie comme reverence pour ajouter des planete a mon systeme solaire ou m'y referer lorsque joublie quelle touche execute quelle actions dans blender  .Puisque quelle demontre comment faire un vrai systeme solaire dans blender elle em sera tres utilie a mon projet aussi.

3.https://youtu.be/TwTiCJNg2Cg?si=KjrtgPI8NUyy7ImQ

raison: c est une video qui montre comment scritpter du python dans blender, comment creer un object a laide de code et comment lanimer aussi

4. https://docs.blender.org/manual/en/latest/advanced/scripting/introduction.html?utm_source=chatgpt.com documenation manuelle de blender

5.https://docs.python.org/3/?utm_source=chatgpt.com documentation officiel de python
raison: apprendre les bases du languages


reseau sociaux et communinaute:
1.forum blender artist: https://blenderartists.org/?utm_source=chatgpt.com

2.chaine youtube officiele de blender : https://www.youtube.com/@Blender?utm_source=chatgpt.com


