# **Guide d’annotation** 


Index 

[**Présentation**](#_u1gbkcmo01xz)

[**Instructions**](#_nuvh4hdq0dtc)

[**Types de sous-relations de partie-tout**](#_qkdkkn6cz76d)

1. [Parties de genre identique](#_5nd4d1rk41uk)
2. [Parties de genre différent](#_1vilcebt4r9)
3. [Liaison entre les parties](#_f435j293qsmy)
4. [Parties organisées](#_gh5x3yeucbdo)
5. [Parties non organisées](#_jdnhxn9ox5ge)
6. [Décomposition d’objets](#_xq1s1ezadalu)
7. [Types de parties](#_ji7cfn9un0wx)
8. [Expression des parties locatives ou temporelles](#_o41uu8du8mq)

[**Description de la tâche d’annotation de la relation de partie-tout**](#_r3p9r4fwacen)

[**Étiquettes pour l’annotation de la relation partie-tout**](#_r9v7ntpte1r8)

* [OUI](#_hy7b2l4ogfi8)
* [NON](#_ske4tv6mmfm0)
* [INCERTAINE](#_i538119q1cvj)

[**Description de la tâche d’annotation des sous-relations**](#_44sinio)

[**Étiquettes pour l’annotation des sous-relations de partie-tout**](#_c09ujc7xivxe)

* [NE S'APPLIQUE PAS (NA)](#_6od2m2a28xva)
* [OUI](#_j787gf7w3ryo)
* [OUI +](#_t30m9awxqp1)
* [AUTRE](#_n4q18geh64yn)
* [INCERTAINE](#_qxqq9zsr4xup)

[**À prendre en considération dans le processus**](#_vexxq3h2x9ez)

[Annexe : Mémento des sous-relations de partie-tout](#_l0xs51qkfez9)

***

## Présentation

Ce guide a été élaboré dans le cadre d'un mémoire de recherche de la deuxième année du master intitulé « Constitution d’une liste de marqueurs de relation de méronymie et de cause en espagnol » . Ce projet a pour objectif de constituer une base de marqueurs de relation spécifiques à la langue espagnole pour les relations de partie-tout et de la cause-effet. Cette constitution s’est faite sur la base de la ressource MarRel qui a répertorié des marqueurs en français et les sous-relations.

Ce guide décrit la tâche d'annotation qui consiste à annoter les candidats-marqueurs – CM – de partie-tout dans des phrases provenant du « Corpus Tècnic » (désormais, CT-IULA) de l'IULA. Un CM est une structure linguistique qui pourrait être utilisé pour faciliter l'identification des relations sémantiques entre des termes. Par exemple :

- **_espagnol_** _: La espalda_ **_forma parte de_** _la superficie dorsal_
- **_français_** _: Le dos_ **_fait partie de_** _la surface dorsale_

Annoter le CM d'une phrase revient à identifier la présence ou l’absence des relations de partie-tout, ainsi comme de la sous-relation possible, à l’aide d’un continuum, une échelle de valeurs qui tient compte des nuances du langage spécialisé.

Chaque ligne contient la relation, la sousrelation attendue, le domaine de la phrase, le contexte dont appartient la phrase (environ 12 mots à chaque côté de la phrase), une colonne pour annoter la relation et une autre colonne pour annoter la sousrelation.

## Instructions

Avant de commencer, il faut lire attentivement le présent guide d'annotation. Il est possible de s'entraîner avec l’annotation des cinq phrases disponibles pour son téléchargement sur ce lien. Postérieurement, ouvrir le document avec les données dans un logiciel permettant la lecture et l’édition de fichiers au format .xls (Microsoft Excel, Calc Office…).

1. lire une phrase à la fois que vous trouverez dans la colonne « CM »,
2. lire le contexte dans la colonne « Contexte » pour avoir une idée de l’entourage syntactique du « CM »,
3. relire le CM et identifier la partie et le tout (si c’est pertinent),
4. aller vers la colonne « relation_présente », sélectionner la flèche et cocher l’annotation correspondant à la relation dans le CM,
5. aller vers la colonne « sousrelation_présente », sélectionner la flèche et cocher l’annotation correspondant à la sousrelation dans le CM,

![DibujoAnnotation](https://github.com/musasinsabor/MarRelEs/assets/31738651/9b944e46-50e1-4a12-abd4-1f3c5ab936cb)


**Figure 1.** Illustration du processus d’annotation d’un CM

**Note :** À la fin de chaque session d'annotation, veuillez sauvegarder toutes les modifications apportées au document. Allez vers File > Sauvegarder. 

## Types de sous-relations de partie-tout

Divers types d’informations peuvent-être ajoutées selon l’expression lexico-sémantique choisie. D’après la taxonomie disponible dans MAR-REL, 8 sous-relations de partie-tout peuvent être identifiées.

### Parties de genre identique

La relation implique les parties d’un objet, en considérant que ces parties sont du genre identique (homéomères).

- **français** : _La chaîne des Puys_ **_regroupe_** _une centaine de volcans dans un axe nord-sud._ (Volcanologie, vulgarisation)
- **espagnol** : _la exposición_ **_reúne_** _los libros dedicados por escritores como Azorín, Pérez Galdós, Gómez_de_la_Serna_ \[...\] (CTIULA, general)

### Parties de genre différent

La relation implique les parties d’un objet, en considérant que ces parties sont de genre différent (non homéomères).

- **français** : _Gaz et laves_ **_sont intimement mélangés dans_** _un liquide plus ou moins cristallisé._ (Volcanologie, vulgarisation)

### Liaison entre les parties

Cette sous-relation aborde les différentes manières dont les parties d’un objet peuvent être liées les unes aux autres (rapprochement, réunion compacte, jonction, fusion, inclusion).

- **français** : _Les bulles_ **_s’agglomèrent_** _en mousse sous le toit_ **_pour s’organiser en_** _poche de gaz._ (Volcanologie, vulgarisation)
- **français** : _Cette croûte qui_ **_incorpore_** _des sédiments et des basaltes contenant une certaine proportion d’eau, se déshydrate d’abord._ (Volcanologie, vulgarisation)
- **français** : _Les cancers_ **_montrant_** _les deux composantes infiltrante et in situ sont classés dans la catégorie des carcinomes infiltrants._ (cancer du sein, scientifique)
- **espagnol** : _El N800_ **_incorpora_** _el navegador Opera , un sistema de mensajería instantánea , puede leer documentos en PDF_ \[...\] (CTIULA, general)
- **espagnol** : **_integración de_**_l factor F en el cromosoma de E._ (CTIULA, médecine)
- **espagnol** : _una frase_ **_está constituida por una cadena de_** _palabras_ (CTIULA, linguistique)
- **espagnol** : _Las quimioquinas CXC_ **_pertenecen a la subfamilia B de_** _pequeñas citoquinas inducibles_ (CTIULA, médecine)

### Parties organisées

La relation vise à identifier la manière dont les parties s’agencent au sein de l’ensemble total, avec un arrangement spécifique des parties constituant un tout.

- **français** : _Les coulées de lave_ **_construisent sur_** _cette assise une étroite banquette subaérienne._ (Volcanologie, scientifique)
- **espagnol** : _Las neuronas_ **_están organizadas en_** _circuitos._ (CTIULA, médecine)

### Parties non organisées

La relation vise à identifier la manière dont les parties s’agencent au sein de l’ensemble total, sans organisation des parties constituant le tout.

- **français** : _Les gaz_ **_s’amassent pour donner_** _une nappe gazeuse._ Volcanologie, vulgarisation)

### Décomposition d’objets

La relation vise à déterminer la manière dont un objet peut être décomposé en éléments plus simples.

- **français** : _Cendres, bombes et blocs_ **_résultent de_** _la fragmentation du magma par les gaz qu’il renferme._ (Volcanologie, vulgarisation)
- **espagnol** : **_división de_** _una hoja_ **_en_** _subhojas_ (CTIULA, computer science)

### Types de parties

La relation exprime les types de parties qui peuvent être des constituants (possédant des frontières naturelles), des fragments d'un objet (possédant des frontières arbitraires) ou des phases d'un phénomène.

- **français :** _La lithosphère_ **_est la portion_** _supérieure de l’enveloppe terrestre d’environ 100 km d’épaisseur._ (volcanologie, scientifique).
- **espagnol** : _la cardiología_ **_es una parte de_** _la medicina_ (CTIULA, linguistique)
- **espagnol** : _Los pulmones_ **_son los órganos de_** _la respiración_ (CTIULA, médecine)

### Expression des parties locatives ou temporelles

La relation fournit des détails sur la localisation ou la temporalité des entités dans le contexte des méronymes.

- **français** : _Les basaltes sombres_ **_renferment_** _des olivines vertes, des pyroxènes noirs, des oxydes de fer-titane noirs._ (volcanologie, vulgarisation)
- **espagnol** : _El museo_ **_está en_** _una localidad peculiar, Abano Terme_ (CTIULA, general)
- **espagnol** : _los orgánulos_ **_delimitados por_** _una membrana_ (CTIULA, médecine)

## Description de la tâche d’annotation de la relation de partie-tout

Les relations partie-tout permettent d’exprimer une relation entre deux termes, où l'un d'eux représente une partie ou un élément de l'entité désignée par l'autre terme (le tout). L’annotation de la relation permet d'indiquer la présence, l’absence ou l’incertitude de la part de l’annotateur. Une seule annotation sera attendue pour chaque phrase.

![Captura de pantalla de 2024-05-04 08-48-40](https://github.com/musasinsabor/MarRelEs/assets/31738651/4a049728-ce2b-4b1b-9863-b331301491f1)

**Figure 2.** Étiquettes possibles pour l’annotation de la relation

## Étiquettes pour l’annotation de la relation partie-tout

Pour l’identification de la relation partie-tout, la paraphrase **X « est une partie de » Y** à la substitution du CM permet d’aider l’annotation de la relation.

**espagnol** : **_integración de_** _España en la Comunidad Europea_ (CTIULA, general)

Dans ce cas, la relation partie-tout peut être déduite du fait que l’Espagne fait effectivement partie de la Communauté européenne.

### OUI

Assignez l'étiquette « OUI » à une phrase dans laquelle il y a deux éléments en relation de partie-tout.

**espagnol** : _Los rayos X_ **_son parte del_** _espectro de radiación electromagnética_ (CTIULA, médecine)

### NON

Annotez « NON » dans un des deux cas suivants :

- Dans les cas où le CM est présent en surface, mais il n’y a pas de lien conceptuel entre les éléments en relation.

**espagnol** : _Los biólogos estructurales se afanan en_ **_agrupar_** _las proteínas._ (CTIULA, médecine)

**espagnol** : los responsables consulares se **reúnan** el lunes con Alvarado (CTIULA, général)

- Dans les cas où le CM exprime une autre relation.

**espagnol** : **_la formación de_** _una célula Hfr por la integración al factor F en el cromosoma de E. coli ._ (CTIULA, general)

### INCERTAINE

Donnez l'étiquette « INCERTAINE » à tous les cas où vous n'avez pas les moyens pour faire une annotation précise ou les cas où l’interprétation est plus délicate, à cause du manque d’indices linguistiques ou du manque de connaissances sur le domaine.

**espagnol :** _El hapteno_ **_une_** _las moléculas de anticuerpo en forma de Y_ (CTIULA, médecine)

Dans l'exemple précédent, « hapteno » est un terme spécialisé du domaine qui apparaît en relation avec « las moléculas de anticuerpo ». Puisque nous ne connaissons pas la nature de la liaison que représente l’utilisation du « une », l'annotation est « INCERTAINE ».

## Description de la tâche d’annotation des sous-relations

L'annotation de la sous-relation permet d'indiquer si la phrase correspond bien à la sous-relation qui a été attribuée dans la colonne « sousrelation » des données. Une seule annotation sera attendue pour chaque phrase.

![Captura de pantalla de 2024-05-04 08-59-32](https://github.com/musasinsabor/MarRelEs/assets/31738651/293f3355-16f5-43ee-8654-2e54af96761c)

**Figure 3.** Étiquettes possibles pour l’annotation de la sous-relation

## Étiquettes pour l’annotation des sous-relations de partie-tout

Cette annotation permettra d'approfondir la compréhension des relations sémantiques cibles en espagnol en nous appuyant sur les descriptions fournies précédemment pour le français.

#####

### NE S'APPLIQUE PAS (NA)

Assignez « NA » si votre annotation de la relation a été « NON » ou « INCERTAINE ». C’est-à-dire, si dans l’annotation de la relation, vous n’avez pas assigné « OUI ». L’exemple suivant correspond à une phrase annotée comme NON dans la relation, alors nous allons assigner « NE S'APPLIQUE PAS » dans l’annotation de la sous-relation.

**espagnol** : _la bomba_ **_estaba conectada con_** _la pancarta_ (CTIULA, computer science)

### OUI

Assignez l'étiquette « OUI » si la phrase correspond à la sous-relation attendue et elle est la seule possible.

**espagnol** : **_división de_** _una hoja_ **_en_** _subhojas_ (CTIULA, computer science)

Dans cet exemple, la seule sous-relation de partie-tout possible est celle de la décomposition d’objets.

### OUI +

Annotez « OUI + » si la phrase correspond à la sous-relation attendue, mais d'autres sous-relations de la liste sont également possibles à l’interprétation. Dans ce cas, précisez cette relation dans la dernière colonne « autre_sousrelation ». Quelques exemples sont les suivantes :

- Expression des parties locatives ou temporelles **&** liaison entre les parties

**espagnol** : _El edificio_ **_alberga_** _las delegaciones de los 16 estados federados alemanes_ (CTIULA, general)

- Expression des parties locatives ou temporelles **&** décomposition d’objets

**espagnol** : _los FS_ **_contienen_** _componentes bioactivos (polifenoles , fitoesteroles)_ (CTIULA, medecine)

### AUTRE

Assignez l'étiquette « AUTRE » si la phrase ne correspond pas à la sous-relation attendue (celle qui vous trouverez dans la colonne « sousrelation »), mais une relation de partie-tout a été identifiée. Dans ce cas, précisez cette relation dans la dernière colonne « autre_sousrelation ».

### INCERTAINE

Donnez l'étiquette « INCERTAINE » à tous les cas où vous n'avez pas les moyens pour faire une annotation précise ou les cas où l’interprétation est plus délicate, à cause du manque d’indices linguistiques ou du manque de connaissances sur le domaine :

**espagnol** : _las células_ **_dispuestas en_** _masas mucilaginosas de forma arborescente_ (CTIULA, médecine).

La sous-relation attendue de cet exemple est l’expression du lieu, mais une hésitation entre une sous-relation liés à la non-organisation peut-être envisagée également, résultant dans une annotation incertaine.

## À prendre en considération dans le processus

- Dans certains contextes, un être humain peut apparaitre comme N1 ou N2, et rarement est en relation de méronymie avec l'autre élément de la phrase.

**espagnol:** _« los obispos_ **_reunidos_** _en el sínodo »_ (CTIULA, général).

- Certains contextes peuvent correspondre à des expressions présentant des locutions verbales (ensemble des mots qui fonctionnent comme le verbe de la phrase).

**espagnol** : « _el portero_ **_reúne las condiciones_** _de un líder_ » (CTIULA, général).

Dans cet exemple, l'expression verbale 'reunir las condiciones' évoque plutôt une notion de caractérisation, mais il n'y a pas de relation de méronymie.

- Certains contextes peuvent appartenir aux occurrences pronominales des verbes (reunirse - rencontrer ; agruparse - regrouper) dans un sens non méronymique.

**espagnol:** _“sus seguidores_ **_se reunían_** _los domingos en la plaza de Yoyogi_de_Harajuku”_ (CTIULA, général).

- Quelques occurrences verbales à la forme de participe passé peuvent fonctionner comme des attributs complémentant le nom précédent et ne servent pas nécessairement au marquage de relations de partie-tout.

**espagnol** “_los_ **_Estados federados_**” o “_el_ **_valor agregado_**" (CTIULA, général).

- Certains contextes peuvent manquer de séparateurs explicites tels que des signes de ponctuation, mais en fait correspondent à des phrases différentes. Cela est un problème différent de celui du repérage de la méronymie, mais la lecture du contexte entière peut aider :

**phrase** : “_conectados a Internet Los secretos de INTERNIC_" (CTIULA, computer science).

**contexte** : “Un universo de ficheros le espera en los ordenadores conectados a Internet Los secretos de INTERNIC Existe alguna lógica en Internet ?”

Dans ce cas-là, la deuxième partie de l’occurrence repérée (_Los secretos de INTERNIC_) ne correspond pas à la même phrase.

- Certains syntagmes nominaux (N1 ou N2) peuvent apparaître incomplets dans la colonne de “**phrase**" :

**phrase** : _la entidad fusionada en Vitoria_

Dans ce cas, N1 est un syntagme prépositionnel « _de la entidad_ », ainsi qu’une observation du contexte sera importante au moment de l'annotation :

**contexte** : _se ha barajado sobre la posible ubicación de la sede central de la entidad_ **_fusionada en_** _Vitoria le supone a el partido un argumento de peso_

