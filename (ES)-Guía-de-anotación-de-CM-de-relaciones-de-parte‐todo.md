# **Guía de anotación**

## Presentación

Esta guía fue desarrollada como parte de una memoria de investigación del segundo año de master titulada "Constitución de una lista de marcadores de meronimia y relaciones de causa en español". Este proyecto tiene como objetivo construir una base de datos de marcadores de relaciones específicos de la lengua española para relaciones parte-todo y causa-efecto. Esta constitución se hizo sobre la base del recurso MarRel que enumeraba los marcadores en francés y sus subrelaciones.

Esta guía describe la tarea de anotación que consiste en anotar candidatos a marcadores parte-todo –CM- en frases del “Corpus Tècnic” de IULA (en adelante, CT-IULA). Un CM es una estructura lingüística que podría utilizarse para facilitar la identificación de relaciones semánticas entre términos. Por ejemplo :

- **_español_** _: La espalda_ **_forma parte de_** _la superficie dorsal_
- **francés** _: Le dos_ **_fait partie de_** _la surface dorsale_

Cada fila incluye las siguientes columnas:

* __relation__ [relación]: la relación esperada en el CM,
* __sousrelation [subrelación]__: la subrelación esperada en el CM,
* __domaine [área]__: el área de conocimiento del CM,
* __contexte [contexto]__: el contexto al que pertenece la oración (alrededor de 12 palabras a cada lado del CM),
* __CM__: el marcador candidato a anotar,
* __relation_présente [relación presente]__: columna destinada a anotar la presencia o ausencia de la relación CM,
* __sousrelation_présente [subrelación presente]__: columna destinada a anotar la presencia o ausencia de la sub-relación del CM,
* __autre_sousrelation [otra subrelación]__: en los casos en que se identifique otra subrelación diferente a la indicada en la columna “sousrelation_présente”, esta columna contendrá la anotación de esa otra subrelación.
* __commentaire [comentario]__: columna que permite añadir un comentario relativo a la anotación realizada.

## Instrucciones

Antes de comenzar, debe leer atentamente esta guía de anotaciones. Es posible practicar con la anotación de las cinco CM disponibles para descargar en [este enlace](https://docs.google.com/spreadsheets/d/1GjkGaYffswxRk2XHVkd3f8zuqw7WVfoHPrr5YUHEWjk/edit?usp=drive_link) o directamente usando los datos que se le compatieron. Posteriormente, abra el documento con los datos en un software que permita la lectura y edición de archivos en formato .xls (Microsoft Excel, Calc Office, etc.).

1. lea un CM que encuentrará en la columna « CM »,
2. lea el contexto en la columna « Contexte » para tener una idea del entorno sintáctico del « CM »,
3. relea el CM e identifique la parte y el todo (si corresponde),
4. vaya a la columna « relation_présente », seleccione la flecha y añada la anotación correspondiente a la relación del CM,
5. vaya a la columna « sousrelation_présente », seleccione la flecha y añada la anotación correspondiente a la subrelación del CM,

![DibujoAnnotation](https://github.com/musasinsabor/MarRelEs/assets/31738651/9b944e46-50e1-4a12-abd4-1f3c5ab936cb)

**Figura 1.** Ilustración del proceso de anotación de un CM

**Nota:** Al final de cada sesión de anotación, guarde todos los cambios realizados en el documento. Vaya a Archivo > Guardar.

## Tipos de subrelaciones parte-todo

Se pueden añadir varios tipos de información dependiendo de la expresión léxico-semántica elegida. Según la taxonomía disponible en MAR-REL se pueden identificar 8 subrelaciones parte-todo.

### Partes del mismo género

La relación involucra las partes de un objeto, considerando que estas partes son del mismo tipo (homeómeros). Como por ejemplo, en la relación entre una _asa_ y una _taza_, un _árbol_ y un _bosque_ o un _trozo_ y un _pastel_.

- **francés** : _La chaîne des Puys_ **_regroupe_** _une centaine de volcans dans un axe nord-sud._ (Volcanologie, vulgarisation)
- **español** : _la exposición_ **_reúne_** _los libros dedicados por escritores como Azorín, Pérez Galdós, Gómez_de_la_Serna_ \[...\] (CTIULA, general)

### Partes de género diferente

La relación involucra las partes de un objeto, considerando que estas partes son de diferentes tipos (no homeoméricas). Como por ejemplo, en la relación entre el _acero_ y la _bicicleta_, _pagar_ y _comprar_ o entre un _oasis_ y un _desierto_.

- **francés** : _Gaz et laves_ **_sont intimement mélangés dans_** _un liquide plus ou moins cristallisé._ (Volcanologie, vulgarisation)

### Enlace entre las partes

Esta subrelación aborda las diferentes formas en que las partes de un objeto pueden relacionarse entre sí (aproximación, unión compacta, unión, fusión, inclusión).

- **francés** : _Les bulles_ **_s’agglomèrent_** _en mousse sous le toit_ **_pour s’organiser en_** _poche de gaz._ (Volcanologie, vulgarisation)
- **francés** : _Cette croûte qui_ **_incorpore_** _des sédiments et des basaltes contenant une certaine proportion d’eau, se déshydrate d’abord._ (Volcanologie, vulgarisation)
- **francés** : _Les cancers_ **_montrant_** _les deux composantes infiltrante et in situ sont classés dans la catégorie des carcinomes infiltrants._ (cancer du sein, scientifique)
- **español** : _El N800_ **_incorpora_** _el navegador Opera , un sistema de mensajería instantánea , puede leer documentos en PDF_ \[...\] (CTIULA, general)
- **español** : **_integración de_**_l factor F en el cromosoma de E._ (CTIULA, médecine)
- **español** : _una frase_ **_está constituida por una cadena de_** _palabras_ (CTIULA, linguistique)
- **español** : _Las quimioquinas CXC_ **_pertenecen a la subfamilia B de_** _pequeñas citoquinas inducibles_ (CTIULA, médecine)

### Partes organizadas

La relación tiene como objetivo identificar cómo encajan las partes dentro del todo total, con una disposición específica de las partes constituyendo un todo.

- **francés** : _Les coulées de lave_ **_construisent sur_** _cette assise une étroite banquette subaérienne._ (Volcanologie, scientifique)
- **español** : _Las neuronas_ **_están organizadas en_** _circuitos._ (CTIULA, médecine)

### Partes no organizadas

La relación pretende identificar la forma en que las partes encajan dentro del todo total, sin organización de las partes que constituyen el todo.

- **francés** : _Les gaz_ **_s’amassent pour donner_** _une nappe gazeuse._ Volcanologie, vulgarisation)

### Descomposición de objetos

La relación tiene como objetivo determinar cómo un objeto puede dividirse en partes más simples.

- **francés** : _Cendres, bombes et blocs_ **_résultent de_** _la fragmentation du magma par les gaz qu’il renferme._ (Volcanologie, vulgarisation)
- **español** : **_división de_** _una hoja_ **_en_** _subhojas_ (CTIULA, computer science)

### Tipos de partes

La relación expresa los tipos de partes que pueden ser constituyentes (que poseen límites naturales), fragmentos de un objeto (que poseen límites arbitrarios) o fases de un fenómeno.

- **francés :** _La lithosphère_ **_est la portion_** _supérieure de l’enveloppe terrestre d’environ 100 km d’épaisseur._ (volcanologie, scientifique).
- **español** : _la cardiología_ **_es una parte de_** _la medicina_ (CTIULA, linguistique)
- **español** : _Los pulmones_ **_son los órganos de_** _la respiración_ (CTIULA, médecine)

### Expresión de partes locativas o temporales

La relación proporciona detalles sobre la ubicación o temporalidad de entidades en el contexto de merónimos.

- **francés** : _Les basaltes sombres_ **_renferment_** _des olivines vertes, des pyroxènes noirs, des oxydes de fer-titane noirs._ (volcanologie, vulgarisation)
- **español** : _El museo_ **_está en_** _una localidad peculiar, Abano Terme_ (CTIULA, general)
- **español** : _los orgánulos_ **_delimitados por_** _una membrana_ (CTIULA, médecine)

## Descripción de la tarea de anotación de relación parte-todo

Las relaciones parte-todo nos permiten expresar una relación entre dos términos, donde uno de ellos representa una parte o elemento de la entidad designada por el otro término (el todo). Anotar la relación permite indicar la presencia, ausencia o incertidumbre por parte del anotador. Sólo se esperará una etiqueta para la anotación de la relación parte-todo.

![Captura de pantalla de 2024-05-04 08-48-40](https://github.com/musasinsabor/MarRelEs/assets/31738651/4a049728-ce2b-4b1b-9863-b331301491f1)

**Figura 2.** Posibles etiquetas para anotación de la relación

## Etiquetas para la anotación de la relación parte-todo

Para la identificación de la relación parte-todo, la paráfrasis **X “es parte de” Y** en sustitución del CM ayuda en la anotación de la relación.

**español** : **_integración de_** _España en la Comunidad Europea_ (CTIULA, general)

En este caso, la relación parte-todo se puede inferir del hecho de que España es efectivamente parte de la Comunidad Europea.

### OUI [sí]

Asigne la etiqueta « OUI »  a un CM en el que hay dos elementos en una relación parte-todo.

**español** : _Los rayos X_ **_son parte del_** _espectro de radiación electromagnética_ (CTIULA, médecine)

### NON [no]

Anote « NON » en uno de los siguientes casos:

-En los casos en que el CM esté presente en superficie, pero no exista vínculo conceptual entre los elementos relacionados.

**español** : _Los biólogos estructurales se afanan en_ **_agrupar_** _las proteínas._ (CTIULA, médecine)

**español** : los responsables consulares se **reúnan** el lunes con Alvarado (CTIULA, général)

- En los casos en que el CM exprese otra relación.

**español** : **_la formación de_** _una célula Hfr por la integración al factor F en el cromosoma de E. coli ._ (CTIULA, general)

### INCERTAINE [incierto]

Dé la etiqueta « INCERTAINE »  a todos los casos en los que no tenga los medios para hacer una anotación precisa o casos en los que la interpretación sea más difícil, por falta de pistas lingüísticas o desconocimiento del dominio.

**español :** _El hapteno_ **_une_** _las moléculas de anticuerpo en forma de Y_ (CTIULA, médecine)

En el ejemplo anterior, “hapteno” es un término de campo especializado que aparece en relación a “moléculas anticuerpo”. Como no conocemos la naturaleza de la relación representada, la anotación es « INCERTAINE ». 

## Descripción de la tarea de anotación de subrelación

Anotar la subrelación permite indicar si el CM corresponde a la subrelación que se ha asignado en la columna « sousrelation » de los datos. Sólo se esperará una anotación por cada CM.

![Captura de pantalla de 2024-05-04 08-59-32](https://github.com/musasinsabor/MarRelEs/assets/31738651/293f3355-16f5-43ee-8654-2e54af96761c)

**Figura 3.** Posibles etiquetas para la anotación de subrelación

## Etiquetas para anotar subrelaciones parte-todo

Esta anotación nos permitirá profundizar nuestra comprensión de las relaciones semánticas en español.

### NE S'APPLIQUE PAS (NA) [No se aplica]

Asigne « NA » si su anotación de la relación fue « NON » o « INCERTAINE ». Es decir, si en la anotación de la relación no has asignado « OUI ». El siguiente ejemplo corresponde a un CM anotado como NO en la relación, por lo que asignaremos « NA » en la anotación de la subrelación.

**español** : _la bomba_ **_estaba conectada con_** _la pancarta_ (CTIULA, computer science)

### OUI [sí]

Asigne la etiqueta « OUI » si el CM corresponde a la subrelación esperada y es la única posible.

**español** : **_división de_** _una hoja_ **_en_** _subhojas_ (CTIULA, computer science)

En este ejemplo, la única subrelación posible entre parte y todo es la de descomposición del objeto.

### OUI + [sí+]

Anote « OUI + » si el CM corresponde a la subrelación esperada, pero otras subrelaciones de la lista también son posibles para su interpretación. En este caso, especifique esta relación en la columna llamada « autre_sousrelation ». Algunos ejemplos son los siguientes :

- Expresión de partes locativas o temporales **&** enlace entre las partes

**español** : _El edificio_ **_alberga_** _las delegaciones de los 16 estados federados alemanes_ (CTIULA, general)

- Expresión de partes locativas o temporales **&** descomposición de objetos

**español** : _los FS_ **_contienen_** _componentes bioactivos (polifenoles , fitoesteroles)_ (CTIULA, medecine)

### AUTRE [otra]

Asigne la etiqueta « AUTRE » si en el CM identifica otra suberelación de parte-todo, pero este no coincide con la subrelación esperada (la que encontrará en la columna « sousrelation »). En este caso, por favor especifique esta relación en la columna con el nombre « autre_sousrelation ».

### INCERTAINE [incierto]

Ponga la etiqueta « INCERTAINE » a todos los casos en los que no tenga los medios para hacer una anotación precisa o casos en los que la interpretación sea más difícil, por falta de pistas lingüísticas o por desconocimiento del dominio:

**español** : _las células_ **_dispuestas en_** _masas mucilaginosas de forma arborescente_ (CTIULA, médecine).

La subrelación esperada de este ejemplo es la expresión de lugar, pero también se puede considerar una vacilación entre una subrelación vinculada a la no organización, lo que resulta en una anotación incierta.

## A ser considerado en el proceso

- En determinados contextos, un ser humano puede aparecer como N1 o N2, y rara vez tiene una relación meronímica con el otro elemento de la oración.

**español:** _« los obispos_ **_reunidos_** _en el sínodo »_ (CTIULA, général).

- Ciertos contextos pueden corresponder a expresiones que presentan perífrasis verbales (conjunto de palabras que funcionan como el verbo de la oración).

**español** : « _el portero_ **_reúne las condiciones_** _de un líder_ » (CTIULA, général).

En este ejemplo, la expresión verbal 'reunir las condiciones' evoca más bien una noción de caracterización, pero no existe una relación de meronimia.

- Ciertos contextos pueden pertenecer a las ocurrencias pronominales de verbos (reunirse - encontrarse; agruparse - reagrupar) en un sentido no meronímico.

**español:** _“sus seguidores_ **_se reunían_** _los domingos en la plaza de Yoyogi_de_Harajuku”_ (CTIULA, général).

- Algunas apariciones verbales en participio pasado pueden funcionar como atributos que complementan al sustantivo anterior y no necesariamente sirven para marcar relaciones parte-todo.

**español** “_los_ **_Estados federados_**” o “_el_ **_valor agregado_**" (CTIULA, général).

- Algunos contextos pueden carecer de separadores explícitos, como signos de puntuación, pero en realidad corresponden a oraciones diferentes. Este es un problema diferente al de detectar meronimia, pero que pudiera afectar en la anotación. Leer el contexto completo puede ayudar:

**CM** : “_conectados a Internet Los secretos de INTERNIC_" (CTIULA, computer science).

**contexto** : “Un universo de ficheros le espera en los ordenadores conectados a Internet Los secretos de INTERNIC Existe alguna lógica en Internet ?”

En este caso, la segunda parte de la ocurrencia identificada (_Los secretos de INTERNIC_) no corresponde a la misma frase.

- Ciertos sintagmas nominales (N1 o N2) pueden aparecer incompletos en la columna “**CM**”:

**CM** : _la entidad fusionada en Vitoria_

En este caso, N1 es una locución preposicional “_de la entidad_”, por lo que será importante una observación del contexto a la hora de realizar la anotación:

**contexto** : _se ha barajado sobre la posible ubicación de la sede central de la entidad_ **_fusionada en_** _Vitoria le supone a el partido un argumento de peso_