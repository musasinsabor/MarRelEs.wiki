# Guide d'annotation minimaliste (CM partie-tout)

## Présentation 

Ce guide décrit la tâche d'annotation qui consiste à annoter les candidats-marqueurs – CM – de partie-tout dans des phrases provenant du « Corpus Tècnic » (désormais, CT-IULA) de l'IULA. Un CM est une structure linguistique qui pourrait être utilisé pour faciliter l'identification des relations sémantiques entre des termes. Par exemple :

- **_espagnol_** _: La espalda_ **_forma parte de_** _la superficie dorsal_
- **_français_** _: Le dos_ **_fait partie de_** _la surface dorsale_

Annoter le CM d'une phrase revient à identifier la présence ou l’absence des relations de partie-tout, ainsi comme de la sous-relation possible, à l’aide d’un continuum, une échelle de valeurs qui tient compte des nuances du langage spécialisé.

Chaque ligne comprend les colonnes suivantes :

* __relation__ : la relation attendue dans le CM,
* __sous-relation__ : la sous-relation attendue dans le CM,
* __domaine__ : le domaine du CM,
* __contexte__ : le contexte auquel appartient la phrase (environ 12 mots de chaque côté du CM),
* __CM__ : le candidat-marqueur à annoter,
* __relation_présente__ : colonne destinée à annoter la présence ou absence de la relation du CM,
* __sous-relation_présente__ : colonne destinée à annoter la présence ou absence de la sous-relation du CM,
* __autre_sousrelation__ : dans les cas où une autre sous-relation différente de celle indiquée dans la colonne « sous-relation_présente » est identifiée, cette colonne contiendra l'annotation de cette autre sous-relation.
* __commentaire__ : colonne permettant d'ajouter un commentaire relatif à l'annotation effectuée.


## Instructions

Avant de commencer, il faut lire attentivement le présent guide d'annotation (de préférence dans sa version [complète](https://github.com/musasinsabor/MarRelEs/wiki/(FR)-Guide-d'annotation-CM-de-relations-de-partie%E2%80%90tout)). Il est possible de s'entraîner avec l’annotation des cinq phrases disponibles sur [ce lien](https://docs.google.com/spreadsheets/d/1GjkGaYffswxRk2XHVkd3f8zuqw7WVfoHPrr5YUHEWjk/edit?usp=drive_link). Postérieurement, ouvrir le document avec les données dans un logiciel permettant la lecture et l’édition de fichiers au format .xls (Microsoft Excel, Calc Office…). Pour chaque annotation, les étapes à suivre sont les suivantes :

1. lire la phrase qui se trouve dans la colonne « CM »,
2. lire la colonne « Contexte » pour avoir une idée de son contexte proche,
3. relire le CM et identifier la partie et le tout (si c’est pertinent). Il n'est pas nécessaire de faire aucune action supplémentaire à cette étape. Le simple fait d'identifier les éléments sera utile pour les étapes ultérieures,
4. aller vers la colonne « relation_présente », sélectionner la flèche et cocher l’annotation correspondant à la relation dans le CM,
5. aller vers la colonne « sousrelation_présente », sélectionner la flèche et cocher l’annotation correspondant à la sous-relation dans le CM,

![DibujoAnnotation](https://github.com/musasinsabor/MarRelEs/assets/31738651/9b944e46-50e1-4a12-abd4-1f3c5ab936cb)


**Figure 1.** Illustration du processus d’annotation d’un CM

**Note :** À la fin de chaque session d'annotation, veuillez sauvegarder toutes les modifications apportées au document. Allez vers File > Sauvegarder. 

## Description de la tâche d’annotation de la relation de partie-tout

Les relations partie-tout permettent d’exprimer une relation entre deux termes, où l'un d'eux représente une partie ou un élément de l'entité désignée par l'autre terme (le tout). L’annotation de la relation permet d'indiquer la présence, l’absence ou l’incertitude de la part de l’annotateur. Une seule annotation sera attendue pour chaque phrase.

![Captura de pantalla de 2024-05-04 08-48-40](https://github.com/musasinsabor/MarRelEs/assets/31738651/4a049728-ce2b-4b1b-9863-b331301491f1)

**Figure 2.** Étiquettes possibles pour l’annotation de la relation

| **Étiquette** | **Définition** | **Exemple** |
| --- | --- | --- |
| non | a) Dans les cas où le CM est présent en surface, mais il n’y a pas de lien conceptuel entre les éléments en relation; b) Dans les cas où le CM exprime une autre relation. | _Los biólogos estructurales se afanan en_ **_agrupar_** _las proteínas._ (CTIULA, médecine) ; **_la formación de_** _una célula Hfr por la integración al factor F en el cromosoma de E. coli ._ (CTIULA, general) |
| incertaine | a) Dans les cas où vous n'avez pas les moyens pour faire une annotation précise; b) Dans les cas où l’interprétation est plus délicate, à cause du manque d’indices linguistiques ou du manque de connaissances sur le domaine. | _El hapteno_ **_une_** _las moléculas de anticuerpo en forma de Y_ (CTIULA, médecine) |
| oui | Assignez l'étiquette « OUI » à une phrase dans laquelle il y a deux éléments en relation de partie-tout. | _Los rayos X_ **_son parte del_** _espectro de radiación electromagnética_ (CTIULA, médecine) |

## Description de la tâche d’annotation des sous-relations

L'annotation de la sous-relation permet d'indiquer si la phrase correspond bien à la sous-relation qui a été attribuée dans la colonne « sousrelation » des données. Une seule annotation sera attendue pour chaque phrase.

![Captura de pantalla de 2024-05-04 08-59-32](https://github.com/musasinsabor/MarRelEs/assets/31738651/293f3355-16f5-43ee-8654-2e54af96761c)

**Figure 3.** Étiquettes possibles pour l’annotation de la sous-relation

| **Étiquette** | **Définition** | **Exemple** |
| --- | --- | --- |
| NA | Assignez « NA » si votre annotation de la relation a été « NON » ou « INCERTAINE ». C’est-à-dire, si dans l’annotation de la relation, vous n’avez pas assigné « OUI ». | _la bomba_ **_estaba conectada con_** _la pancarta_ (CTIULA, computer science) |
| incertaine | Donnez l'étiquette « INCERTAINE » à tous les cas où vous n'avez pas les moyens pour faire une annotation précise ou les cas où l’interprétation est plus délicate, à cause du manque d’indices linguistiques ou du manque de connaissances sur le domaine | _las células_ **_dispuestas en_** _masas mucilaginosas de forma arborescente_ (CTIULA, médecine). |
| autre | Assignez l'étiquette « AUTRE » si la phrase ne correspond pas à la sous-relation attendue (celle qui vous trouverez dans la colonne « sousrelation »), mais une relation de partie-tout a été identifiée. Dans ce cas, précisez cette relation dans la dernière colonne « autre_sousrelation ». |  | 
| oui | Assignez l'étiquette « OUI » si la phrase correspond à la sous-relation attendue et elle est la seule possible. | **_división de_** _una hoja_ **_en_** _subhojas_ (CTIULA, computer science) |
| oui+ | Annotez « OUI + » si la phrase correspond à la sous-relation attendue, mais d'autres sous-relations de la liste sont également possibles à l’interprétation. Dans ce cas, précisez cette relation dans la dernière colonne « autre_sousrelation ». |


## Liste des sous-relations partie-tout

| **Sous-relation** | **Définition** | **Exemple** |
| --- | --- | --- |
| parties du genre identique | La relation implique les parties d’un objet, en considérant que ces parties sont du genre identique (homéomères). | _la exposición_ **_reúne_** _los libros dedicados por escritores como Azorín, Pérez Galdós, Gómez_de_la_Serna_ (CTIULA, general) |
| parties du genre différent | La relation implique les parties d’un objet, en considérant que ces parties sont du genre différent (non homéomères). | _Gaz et laves_ **_sont intimement mélangés dans_** _un liquide plus ou moins cristallisé._ (Volcanologie, vulgarisation) |
| liaison entre les parties | La relation aborde les différentes manières dont les parties d’un objet peuvent être liées les unes aux autres (rapprochement, réunion compacte, jonction, fusion, inclusion). | _El N800_ **_incorpora_** _el navegador Opera , un sistema de mensajería instantánea , puede leer documentos en PDF_ (CTIULA, general), _una frase_ **_está constituida por una cadena de_** _palabras_ (CTIULA, linguistique), _Las quimioquinas CXC_ **_pertenecen a la subfamilia B de_** _pequeñas citoquinas inducibles_ (CTIULA, médecine) |
| parties organisées | La relation vise à identifier la manière dont les parties s’agencent au sein de l’ensemble total, avec un arrangement spécifique des parties constituant un tout. | _Las neuronas_ **_están organizadas en_** _circuitos._ (CTIULA, médecine) |
| parties non organisées | La relation vise à identifier la manière dont les parties s’agencent au sein de l’ensemble total, avec un manque d'organisation des parties constituant un tout. |  _Les gaz_ **_s’amassent pour donner_** _une nappe gazeuse._ Volcanologie, vulgarisation) |
| décomposition d’objets | La relation vise à déterminer la manière dont un objet peut être décomposé en éléments plus simples. | **_división de_** _una hoja_ **_en_** _subhojas_ (CTIULA, computer science) |
| types de parties | La relation exprime les types de parties qui peuvent être des constituants (possédant des frontières naturelles), des fragments d'un objet (possédant des frontières arbitraires) ou des phases d'un phénomène. | _la cardiología_ **_es una parte de_** _la medicina_ (CTIULA, linguistique) |
| expression des parties locatives ou temporelles | La relation fournit des détails sur la localisation ou la temporalité des entités dans le contexte des méronymes. | _El museo_ **_está en_** _una localidad peculiar, Abano Terme_ (CTIULA, general) |
