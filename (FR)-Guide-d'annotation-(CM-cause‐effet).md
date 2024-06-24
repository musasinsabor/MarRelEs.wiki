## <a name="h.u1gbkcmo01xz"></a>**Présentation**
Ce guide a été élaboré dans le cadre d'un mémoire de recherche de la deuxième année du master intitulé « Constitution d’une liste de marqueurs de relation de méronymie et de cause en espagnol » . Ce projet a pour objectif de constituer une base de marqueurs de relation spécifiques à la langue espagnole pour les relations de partie-tout et de la cause-effet. Cette constitution s’est faite sur la base de la ressource MarRel qui a répertorié des marqueurs en français et les sous-relations. 

Ce guide décrit la tâche d'annotation qui consiste à annoter les candidats-marqueurs – CM – de partie-tout dans des phrases provenant du « Corpus Tècnic » (désormais, CT-IULA) de l'IULA. Un CM est une structure linguistique qui pourrait être utilisé pour faciliter l'identification des relations sémantiques entre des termes. Par exemple  :

- ***espagnol :** la enfermedad **es causada por** la operación simultánea de múltiples factores genéticos*
- ***français :** la maladie **est causée par** l’action simultanée de multiples facteurs génétiques*

Annoter le CM d'une phrase revient à identifier la présence ou l’absence des relations de partie-tout (soit partie-tout, soit cause-effet, selon le cas), ainsi comme de la sous-relation possible, à l’aide d’un continuum, une échelle de valeurs qui tient compte des nuances du langage spécialisé. 

Chaque ligne contient la relation, la sousrelation attendue, le domaine de la phrase, le contexte dont appartient la phrase (environ 12 mots à chaque côté de la phrase), une colonne pour annoter la relation et une autre colonne pour annoter la sousrelation. 
## <a name="h.nuvh4hdq0dtc"></a>**Instructions**
Avant de commencer, il faut lire attentivement le présent guide d'annotation. Il est possible de s'entraîner avec l’annotation des cinq phrases disponibles pour son téléchargement sur ce lien. Postérieurement, ouvrir le document avec les données dans un logiciel permettant la lecture et l’édition de fichiers au format .xls (Microsoft Excel, Calc Office…).

1. lire une phrase à la fois que vous trouverez dans la colonne « phrase » et lire son contexte dans la colonne « Contexte »
1. relire la phrase et identifier la partie et le tout (si c’est pertinent)
1. aller vers la colonne « relation\_présente », sélectionner la flèche et cocher l’annotation correspondant à la relation dans cette phrase,
1. aller vers la colonne « sousrelation\_présente », sélectionner la flèche et cocher l’annotation correspondant à la sousrelation dans cette phrase,

![Aspose Words 6e923f40-be25-4dc9-8e82-46494746cce4 002](https://github.com/musasinsabor/MarRelEs/assets/31738651/01701218-6bec-4e19-a200-c1e8faaf6c37)

**Figure 1.** Illustration du processus d’annotation d’une phrase

**Note :** À la fin de chaque session d'annotation, veuillez sauvegarder toutes les modifications apportées au document[^1]. 
## <a name="h.r3p9r4fwacen"></a>**Description de la tâche d’annotation de la relation de cause-effet**
Les relations cause-effet sont [compléter]

L’annotation de la relation permet d'indiquer la présence, l’absence ou l’incertitude de la part de l’annotateur. Une seule annotation sera attendue pour chaque phrase.

|NON|INCERTAINE|OUI|
| - | - | - |

**Figure 2.** Étiquettes possibles pour l’annotation de la relation
## <a name="h.r9v7ntpte1r8"></a>**Étiquettes pour l’annotation de la relation cause-effet**
Pour l’identification de la relation cause-effet, la paraphrase **X « est la cause de » Y** à la substitution du CM permet d’aider l’annotation de la relation. 

**Exemple** :  ***implicación** del cromosoma 2 en la formación de translocaciones* (CTIULA, general)

Dans ce cas, la relation cause-effet peut être déduite du fait que la présence du cromosome 2 permet la création des translocations. 
### <a name="h.hy7b2l4ogfi8"></a>**OUI** 
Assignez l'étiquette « OUI » à une phrase dans laquelle il y a deux éléments en relation de partie-tout.

**Exemple** :  *la enfermedad **es causada por** una toxina proteica* (CTIULA, médecine)
### <a name="h.ske4tv6mmfm0"></a>**NON**
Annotez « NON » dans un des deux cas suivants :

- Dans les cas où le CM est présent en surface, mais il n’y a pas de lien conceptuel entre les éléments en relation. 

**Exemple** : *los Estados miembros **creen** instrumentos.* (CTIULA, médecine)

**Exemple** : *el paciente a **participar** en el estudio Pacientes de ambos sexos* (CTIULA, général)

- Dans les cas où le CM exprime une autre relation. 

**Exemple** : *La célula **contiene** genes homólogos a los oncogenes retrovirales.* (CTIULA, médecine)
### <a name="h.i538119q1cvj"></a>**INCERTAINE**
Donnez l'étiquette « INCERTAINE » à tous les cas où vous n'avez pas les moyens pour faire une annotation précise ou les cas où l’interprétation est plus délicate, à cause du manque d’indices linguistiques ou du manque de connaissances sur le domaine.

**Exemple :** ***contribución** de los individuos xxx a el conjunto de gametos* (CTIULA, médecine)

Dans l'exemple précédent, « xxx » est un terme spécialisé du domaine qui apparaît en relation avec « las moléculas de anticuerpo ». Puisque nous ne connaissons pas la nature de la liaison que représente l’utilisation du « une », l'annotation est « INCERTAINE ».
## <a name="h.qkdkkn6cz76d"></a>**Types de sous-relations de cause-effet**
Divers types d’informations peuvent-être ajoutées selon l’expression lexico-sémantique choisie. D’après la taxonomie disponible dans MAR-REL, 13 sens de cause-effet peuvent être identifiées, selon leur catégories:
1. ### <a name="h.5nd4d1rk41uk"></a>**/contribuer à/**
X est une des causes de la situation Y

- **français** : *« les feux souterrains **ont contribué à** la formation des montagnes » (vulcanologie, vulgarisation)*
- **espagnol** : *Las materias comunes de el bachillerato **contribuirán** a la formación general de el alumnado.* (general)

1. ### <a name="h.1vilcebt4r9"></a>**/pousser à/**
X cause une tendance à la création de la situation Y

Exemple :

- **français** :  *« les modifications du sein **peuvent inciter** les femmes à consulter un médecin » (cancer du sein, vulgarisation)* 
- **espagnol** : *La piratería también empuja al lanzamiento simultaneo*. (general)

1. ### <a name="h.f435j293qsmy"></a>**/créer/  [ESTOS SON LOS UNICOS QUE HAY QUE ANOTAR]**
X cause que la situation Y ait lieu 

Exemples :

- **français** : *« les laves basiques engendrent des maars » (vulcanologie, scientifique)*
- **espagnol** : *el humo del tabaco causa cáncer a los fumadores pasivos*. (médecine)

1. ### <a name="h.gh5x3yeucbdo"></a>**/entretenir/**
X maintient la situation Y

Exemple :

- **français** : *« la séquence IA puis tamoxifène est celle qui permet de maintenir l’hormonothérapie le plus longtemps  » (cancer du sein, scientifique)* 
- **espagnol** :  *El citoesqueleto estabiliza la forma de la célula.* (médecine)

1. ### <a name="h.jdnhxn9ox5ge"></a>**/arrêter d’entretenir/** 
X cause l’abandon, l’arrêt du maintien de la situation Y

Exemple :

- **français** : *« Les plaquettes permettent au sang de former un caillot lors d'une blessure et d’arrêter de couler » (cancer du sein, vulgarisation)* 

1. ### <a name="h.xq1s1ezadalu"></a>**/s’opposer à/** 
X cause une tendance à l’annihilation de la situation Y 

Exemple :

- **français** : *« un vent de face contrarie la progression de l’appareil » (vulcanologie, vulgarisation)*

1. ### <a name="h.ji7cfn9un0wx"></a>**/annihiler/** 
X cause l’annihilation, la fin de la situation Y

- **français :** *« cette technique abolit le risque de lymphoedème » (cancer du sein, scientifique)* 
- **espagnol** : *Los desarenadores eliminan partículas de arena u otras materias inorgánicas más pesadas que el agua.* (environment) 

1. ### <a name="h.o41uu8du8mq"></a>**/bloquer/**
X cause le maintien de la non-réalisation de la situation Y 

- **français** :  *« la neutralisation du VEGF bloque le développement des cellules endothéliales » (cancer du sein, scientifique)* 
- **espagnol** : *la perfusión de leptina frena la hiperfagia* (médecine)

1. ### <a name="h.3hp4245y4qlo"></a>**/débloquer/** 
X cause l’arrêt du blocage de la situation Y 

- français :« Les États souhaitent débloquer la situation en Syrie » (construit à partir d’Internet) 
- espagnol : El deshielo libera el petróleo vertido el año pasado en la tundra rusa (environment)

1. ### <a name="h.s8dddtqtjcu2"></a>**/empêcher/** 
X cause que Y n’ait pas lieu (X rend impossible la réalisation de la situation Y)

- français  : « certains caractères géochimiques interdisent une relation co-génétique entre cette lignée et les laves basiques du volcan de base » (vulcanologie, scientifique) 
- espagnol :  La proteína RegA impide la traducción de los ARNm de estos genes (médecine)

1. ### <a name="h.bj4vv18qrixa"></a>**/gêner/** 
X cause que Y soit moins/ait moins lieu / X cause une gêne sur Y 

- français  :  « les associations minéralogiques sont fréquemment affectées par des variations spatiales » (vulcanologie, scientifique)
- espagnol : Las mutaciones alteran la morfología de las células transformadas

1. ### <a name="h.y7hpaps0w1ah"></a>**/laisser faire/** 
X rend possible la réalisation de la situation Y 

- français : « La technique récemment développée des tissue microarrays (TMA) autorise la fabrication d’un profil d’expression moléculaire sur des échantillons cliniques » (cancer du sein, scientifique)
- espagnol : La centrifugación de equilibrio permite la separación de partículas (médecine)

1. ### <a name="h.9fy1orvt4g0s"></a>**/faciliter/** 
X cause que Y soit plus/ait plus lieu

- français  :  « Ces médicaments améliorent la symptomatologie fonctionnelle, par une diminution du syndrome carcinoïde et des diarrhées » (cancer du sein, vulgarisation) 
- espagnol :  la saliva de los herbívoros estimula el rebrote de la vegetación. (environment)

1. ### <a name="h.4jenfytnr08k"></a>**/influencer/** 
X cause une modification sur Y (modification non spécifiée)

- français  :   « les œstrogènes endogènes ou exogènes pourraient moduler le risque génétique » (cancer du sein, scientifique) 
## <a name="h.44sinio"></a>**Description de la tâche d’annotation des sous-relations**
L'annotation de la sous-relation permet d'indiquer si la phrase correspond bien à la sous-relation qui a été attribuée en français. Une seule annotation sera attendue pour chaque phrase.

|NA|NON|INCERTAINE|OUI|OUI +|
| - | - | - | - | - |

**Figure 3.** Étiquettes possibles pour l’annotation de la sous-relation
## <a name="h.c09ujc7xivxe"></a>**Étiquettes pour l’annotation des sous-relations de cause-effet**
Cette annotation permettra d'approfondir la compréhension des relations sémantiques cibles en espagnol en nous appuyant sur les descriptions fournies précédemment pour le français. 
#####
### <a name="h.hox4n5j2h44b"></a><a name="h.6od2m2a28xva"></a>**NE S'APPLIQUE PAS (NA)**

Assignez « NA » si votre annotation de la relation a été « NON » ou « INCERTAINE ». C’est-à-dire, si dans l’annotation de la relation, vous n’avez pas assigné « OUI ». L’exemple suivant correspond à une phrase annotée comme NON dans la relation, alors nous allons assigner « NE S'APPLIQUE PAS » dans l’annotation de la sous-relation.

**Exemple** :  *la invitación para **intervenir** en la Sorbona.*  (CTIULA, général)
### <a name="h.j787gf7w3ryo"></a>**OUI** 
Assignez l'étiquette « OUI » si la phrase correspond à la sous-relation attendue et elle est la seule possible. 

**Exemple** : *los microtúbulos **están implicados en** el transporte intracelular de vesículas y partículas proteicas* (CTIULA, computer science)

Dans cet exemple, la seule sous-relation de cause-effet possible est celle liée au lemma */contribuer à/*.
### <a name="h.t30m9awxqp1"></a>**OUI +**
Annotez « OUI + » si la phrase correspond à la sous-relation attendue, mais d'autres sous-relations de la liste sont également possibles à l’interprétation. Dans ce cas, précisez cette relation dans la dernière colonne « autre\_sousrelation ». Quelques exemples sont les suivantes  :

- **exemples**
### <a name="h.n4q18geh64yn"></a>**AUTRE** 
Assignez l'étiquette « AUTRE » si la phrase ne correspond pas à la sous-relation attendue, mais une relation de partie-tout a été identifiée. Dans ce cas, précisez cette relation dans la dernière colonne « autre\_sousrelation ».

`	`**Exemple** : *El hipotálamo **libera** la hormona liberadora de hormona luteinizante* (médécine).

Dans cet exemple, la relation attendue est celle liée au lemma « arrêter d’entretenir », cependant le CM répond plutôt à un sens de « créer ».  
### <a name="h.qxqq9zsr4xup"></a>**INCERTAINE**
Donnez l'étiquette « INCERTAINE » à tous les cas où vous n'avez pas les moyens pour faire une annotation précise ou les cas où l’interprétation est plus délicate, à cause du manque d’indices linguistiques ou du manque de connaissances sur le domaine  :

**Exemple** : **ajouter**

La sous-relation attendue de cet exemple est l’expression du lieu, mais une hésitation entre une sous-relation liés à la non-organisation peut-être envisagée également, résultant dans une annotation incertaine. 