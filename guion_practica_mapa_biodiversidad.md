# Cuantificación y representación espacial de la diversidad biológica


> + **_Tipo de material_**: <span style="display: inline-block; font-size: 12px; color: white; background-color: #029BF9; border-radius: 5px; padding: 5px; font-weight: bold;"> Teoría</span> <span style="display: inline-block; font-size: 12px; color: white; background-color: #4caf50; border-radius: 5px; padding: 5px; font-weight: bold;"> Prácticas</span> 
> + **_Versión_**: 2026-2027 
> + **_Asignatura_** : SIG II (Máster GEOFOREST). 
> + **_Autor_**: Curro Bonet-García (fjbonet@uco.es)
> + **_Duración_**: 7 horas.

##### ![portada](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/main/imagenes/portada.jpg)



[TOC]



## 1. Objetivos

Esta sesión tiene los siguientes objetivos:

+ Disciplinares:
  + Reconocer el concepto de biodiversidad.
  + Aprender un método para cuantificar la diversidad biológica. Índice de Shannon.
  + Aprender a generar mapas de diversidad biológica. Mapas de distribución del índice de Shannon.
  + Reconocer patrones de distribución de la diversidad en un territorio concreto.
  + Identificar las causas de los patrones anteriores.
  + Reconocer cómo la diversidad biológica cambia su significado al hacerlo la escala espacial. 
+ Instrumentales:
  + Afianzar nuestro conocimiento de SIG.
  + Mejorar nuestro conocimiento de R.
  + Poner en práctica algunos conceptos de las bases de datos relacionales. 
  + Entrenar la habilidad de transferir conocimientos de un ámbito (territorial en este caso) a otro.
  + Entrenar la habilidad de cuestionarse la utilidad de las variables ambientales para conseguir un objetivo concreto. 
  + Cuestionar la forma en la que obtenemos un mapa de distribución de una variable continua a partir de datos tomados de forma discreta.



Estos objetivos se abordarán de manera casi simultanea durante la sesión. Se manifiestan como planos o dimensiones diferentes. El plano más evidente, es el temático. Implica mejorar nuestra comprensión de un concepto muy relevante en ecología: la diversidad. El seguno plano implica proyectar ese concepto teórico en el espacio. Analizaremos cómo se distribuye la diversidad biológica en el territorio. La tercera dimensión nos llevará a analizar los patrones espaciales que surgen cuando observamos la distribución espacial de la diversidad. También estudiaremos cómo podrían cambiar esos patrones si lo hacen las fuerzas que los generan (clima, fundamentalmente). Después, en otro plano o dimensión, cambiaremos la escala y mediremos la diversidad con las mismas herramientas matemáticas pero a otra escala espacial. Esto nos permitirá inferir la necesidad de ampliar la definición de diversidad biológica. La última dimensión es la instrumental. Se refiere a las herramientas digitales que usaremos en la sesión. Aquí hay dos herramientas. La primera es R. La segunda es la IA generativa. 

Que estas dimensiones se solapen durante la sesión exige un esfuerzo particular. No basta con atender a lo que se explica. Hay que prestar atención también a cómo encaja cada idea con lo que ya se sabe. Este ejercicio tiene nombre: **metacognición**, es decir, la reflexión sobre la forma en que uno aprende, sobre cómo las ideas se relacionan entre sí y se integran en lo que ya conocemos. Probablemente sea el mayor esfuerzo que exige la sesión: integrar lo que se expone y, por tanto, cuestionarlo cuando no encaje con lo que cada cual piensa.

La dimensión temática es la más sencilla, porque casi todo el alumnado del máster ha estudiado alguna vez el concepto de diversidad. Aparece aquí por dos razones. La primera es que la diversidad es uno de los conceptos más importantes de la ecología, y esta sesión forma parte de la asignatura SIG II, que se ocupa de su dimensión espacial. La segunda tiene que ver con el propio máster. Su plan de estudios tiene un sesgo marcado hacia las cuestiones instrumentales, hacia el manejo de herramientas digitales. Aprender a usar herramientas es valioso, pero ese énfasis tiende a descuidar los conceptos teóricos. Esta sesión pretende hacer de contrapeso y reforzarlos. Por último, la diversidad es una de las múltiples variables que intervienen en el caso temático que sirve de hilo argumental a la asignatura y al ejercicio que se propone en ella.

La dimensión espacial consiste en partir de un concepto teórico y abstracto, cuantificarlo y generar un mapa que muestre cómo se distribuye en el territorio. Es una tarea muy frecuente, y precisamente por eso conviene hacer explícito por qué y cómo se hace. El mapa de diversidad es solo uno de los muchos ejemplos posibles. Pensemos en un mapa de la tasa de desempleo de un país o de una región: el desempleo se mide en un lugar y a una escala determinados, y hay que decidir cómo espacializar esa medida. El proceso que lleva de una variable no espacializada a un mapa implica una serie de pasos que, en el caso de la diversidad, recorreremos despacio.

La dimensión de los patrones consiste en interpretar esa distribución espacial. Los humanos somos muy buenos identificando patrones espaciales: distinguimos sin pensarlo el negro de una camiseta del negro de un ratón que está sobre la mesa. Esa misma habilidad nos juega a veces malas pasadas, como muestran muchas ilusiones ópticas. Ver un patrón no es lo mismo que explicarlo. Una cosa es observar en un mapa que en el sur de España hay más desempleo que en el norte, y otra muy distinta inferir a qué se debe. Hay métodos para hacerlo, y aplicarlos mal puede llevar a errores graves, algunos rozando lo inmoral, **como concluir que donde hay más desempleo es porque la gente es más vaga**.

La dimensión de la escala añade una complicación. La diversidad biológica es una variable caprichosa: su significado cambia según la escala espacial a la que se observe, como ocurre con muchas variables ambientales. Esto nos lleva a un problema geográfico complejo, el llamado problema de la unidad de área modificable (MAUP, por sus siglas en inglés). Se refiere a cómo hay algunas variables cuyo significado varía al hacerlo la escala a la que las calculamos. Para abordarlo repetiremos el proceso de cálculo con una escala espacial diferente y compararemos los resultados.

En cuanto a la dimensión instrumental, trabajaremos con R, pero R no será el núcleo de la sesión. El script que se usa es sencillo y se entiende con facilidad. Manejar R es fundamental, pero no es el objetivo de esta sesión. Sí dedicaremos un tiempo a usar la IA generativa como herramienta para aprender.





## 2. La teoría: El concepto de diversidad biológica

Para maximizar el aprendizaje en esta sesión es importante que tengamos claro en qué consiste la diversidad biológica. La diversidad es un atributo de las comunidades ecológicas. En esta sección analizaremos también cuáles son las variables que explican los cambios de diversidad que observamos en el territorio.

Usaremos la siguiente presentación para explicar estos conceptos y para generar un punto de partida común entre todos los estudiantes.

<iframe src="https://prezi.com/p/embed/eqpamiFSqaEAshSvUFAg/" id="iframe_container" frameborder="0" webkitallowfullscreen="" mozallowfullscreen="" allowfullscreen="" allow="autoplay; fullscreen" height="415" width="560"></iframe>

Esta presentación se puede descargar [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/heads/main/presentacion/0_introduccion_diversidad.exe.zip) para Windows, [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/heads/main/presentacion/0_introduccion_diversidad.zip) para Mac y [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/heads/main/presentacion/10_introduccion_diversidad.exe.pdf) en formato pdf. 

Una **comunidad ecológica** es el conjunto de poblaciones de distintas especies que coexisten en un espacio y un tiempo determinados e interactúan entre sí. Es una definición sencilla y muy conocida. Pero los conceptos tan sencillos tienen lagunas, porque en ellos cabe casi todo. Además, son tan teóricos que cuesta aterrizarlos en el territorio. Para quien se ha formado en gestión forestal, por ejemplo, la idea de comunidad parece muy alejada de conceptos como la ordenación de montes o el cantón. En realidad están conectados, aunque la relación no sea evidente. Incorporar la componente espacial ayuda a verla.

Imaginemos un territorio cualquiera [Figura: dibujo esquemático de un territorio con un lago y varias manchas de vegetación]. En ese territorio no hay una delimitación explícita de dónde empieza y dónde acaba una comunidad. Como mucho, estaríamos dispuestos a admitir que el sistema acuático (el lago) es una comunidad distinta del sistema terrestre que lo rodea. Pero podríamos trazar otras divisiones, más finas o más gruesas. La decisión es arbitraria. **Arbitrario** quiere decir aquí que depende del criterio de quien decide, no que se decida sin criterio. La diferencia es importante: sin criterio, la decisión es simplemente caprichosa. Siempre que trabajemos con este tipo de conceptos tendremos que definir un criterio, que dependerá de las necesidades del trabajo, de la escala de la información disponible o de las limitaciones de cálculo, entre otras cosas. Y ese criterio debe quedar siempre anotado, para poder contárselo a otros.

Esto es especialmente importante porque la idea de comunidad cambia con la escala. Para la astrobiología, el planeta Tierra entero es la única comunidad ecológica conocida. Aquí estamos estirando mucho el concepto. Un organismo que vive en Alaska y otro que vive en Tierra del Fuego cumplen la definición por los pelos: las interacciones directas entre ellos son prácticamente inexistentes. Nadie estudia el planeta como una comunidad, pero el ejemplo ayuda a conectar el concepto teórico con la componente espacial. En el extremo opuesto, el conjunto de microorganismos que vive en el rumen de un herbívoro también es una comunidad ecológica. El concepto de comunidad, tan bien definido en los libros de texto, tiene límites muy porosos. Eso no significa que sea falso.

Las comunidades no existen en el sentido de que no nos las encontramos en el campo. Nadie entra en un monte y piensa «aquí empieza una comunidad», igual que nadie ve un ecosistema. En el territorio vemos individuos: árboles, plantas, animales. No vemos el resto de niveles jerárquicos, pero existen. El sistema global es un conjunto de subsistemas encajados unos dentro de otros, como muñecas rusas. Ser conscientes de esto evita errores muy grandes, como creer que deforestar un trozo de selva no tiene importancia porque todavía queda mucha. Muchos de los problemas que generamos se deben a no entender que los subsistemas cercanos están conectados en un nivel superior. La fragmentación del territorio es un ejemplo clásico: surge de no comprender que los distintos fragmentos están ensamblados en una unidad mayor.

En el trabajo profesional, y en un trabajo fin de máster, la escala de la comunidad será casi siempre la de un bosque, un monte público o un espacio protegido, y raramente la de un continente o el planeta. En cualquier caso, hay que saber qué criterios se han usado para delimitarla. A efectos prácticos, el concepto de comunidad es muy parecido al de ecosistema.

Para caracterizar las comunidades usamos descriptores o atributos. Caracterizar no es lo mismo que definir. Los atributos sirven para distinguir una comunidad de otra. Un ser humano puede definirse como un organismo bípedo del orden de los primates, del género *Homo*, con el telencéfalo muy desarrollado. Pero esa definición no permite distinguir a unas personas de otras. Para eso usamos otros atributos. La altura es uno de ellos y permite separarnos en grupos grandes. El nombre es otro, y también lo son el color de los ojos, la longitud del fémur o la del pelo. Con las comunidades pasa lo mismo: inventamos atributos para caracterizarlas. Y hay tantos como científicos dedicados a estudiarlas, porque lo que hacemos en realidad es inventar cómo describir la naturaleza.

Esta idea de inventar la naturaleza da título a un libro muy recomendable sobre Alexander von Humboldt [Referencia: Andrea Wulf, *La invención de la naturaleza*]. Humboldt fue un expedicionario prusiano que viajó por América entre 1799 y 1804 para conocer el mundo y que inventó conceptos para describir lo que veía. Es uno de los primeros ecólogos y de los más relevantes.

En el caso de las comunidades, los descriptores están bastante estandarizados. Hay distintas formas de medirlos, pero son casi siempre los mismos, porque la comunidad es un concepto nuclear de la ecología: casi ningún ecólogo niega que existan. El más evidente es la **riqueza de especies**, el número de especies que hay en la comunidad. Ahora bien, ¿es la riqueza un buen descriptor? Consideremos dos comunidades con cuatro especies cada una [Figura: dos comunidades con las mismas cuatro especies y distinto número de individuos de cada una]. Según la riqueza son iguales, pero a simple vista no lo son, porque la abundancia relativa de cada especie es distinta. Usar solo la riqueza es como distinguir a las personas solo por su altura: separa algunos grupos, pero no permite distinguir individuos. La riqueza es importante, pero le falta algo.

Lo que le falta es la abundancia relativa. La **abundancia relativa** de una especie es el número de individuos de esa especie dividido entre el número total de individuos de todas las especies de la comunidad. El concepto que reúne la riqueza y la abundancia relativa es la **diversidad**: alude a cuántas especies tiene una comunidad o un ecosistema y a la abundancia relativa de cada una de ellas. Es uno de los conceptos más importantes de la ecología y uno de los que tiene una conexión más profunda con el funcionamiento de los sistemas ecológicos.

Tres comunidades con el mismo número de especies pero distintas abundancias relativas lo ilustran bien [Figura: tres comunidades A, B y C con la misma riqueza; en A las abundancias relativas son muy parecidas y en C muy desiguales]. Las tres son iguales en riqueza, pero diferentes en diversidad. En la primera la diversidad es muy alta, porque las abundancias relativas son muy parecidas. Hacia la tercera la diversidad baja, porque las abundancias están muy polarizadas. La diversidad se ha definido de forma que es mayor cuanto mayor es el número de especies y cuanto más parecidas son sus abundancias relativas.

Supongamos ahora que una plaga afecta a una de las especies, la representada en rojo. ¿Cuál de las tres comunidades la resistiría mejor? La respuesta intuitiva es la más diversa, pero decir que resiste mejor porque es más diversa no explica nada: repite el concepto. La explicación es mecánica. En la comunidad dominada por la especie roja, su desaparición afecta a gran parte de la comunidad. En la comunidad más diversa, además de pesar menos la especie roja, sus individuos están más separados entre sí, así que la probabilidad de que la enfermedad pase de uno a otro es menor. Dejaremos esta idea abierta para ver si tiene rango de ley.

La diversidad es un descriptor muy robusto porque incide directamente en cómo funcionan los sistemas biológicos. Desde un punto de vista termodinámico, los ecosistemas pueden entenderse como sistemas que procesan la energía solar y reciclan nutrientes. La analogía de un motor ayuda a verlo: un motor quema gasolina disipando poca energía en forma de calor y produciendo mucho movimiento. Algunas hipótesis proponen que los ecosistemas tienden a maximizar la disipación de energía. Eso supone que la biomasa se recicle lo más rápido posible, que pase de los productores primarios a los herbívoros, de estos a los carnívoros y luego a los descomponedores, y que los fotones que llegan del Sol atraviesen el sistema con rapidez. Sabemos que, para que esto funcione bien, tiene que haber mucha diversidad. Cuanta más diversidad, mejor funciona la maquinaria. Es como si la existencia de muchas especies con una distribución muy equitativa engrasara la máquina: hay más tipos de entidades que hacen cosas ligeramente distintas y que cubren los resquicios por los que se escaparía la energía del sistema. Lo decisivo, por tanto, no es tanto el número de especies como su **diversidad funcional**, es decir, la variedad de funciones que desempeñan en la comunidad. Por eso la relación no crece sin límite. Cuando varias especies hacen lo mismo son funcionalmente redundantes, y a partir de cierto número, añadir especies parecidas apenas mejora el funcionamiento.

Cuando un sistema funciona mejor y tiene más diversidad, surgen dos propiedades muy importantes: la resistencia y la resiliencia. Junto con el propio funcionamiento, son lo que llamamos propiedades emergentes del sistema. Una **propiedad emergente** es una propiedad que tiene un sistema pero que no tienen los elementos que lo constituyen. El cerebro humano es el mejor ejemplo. Está formado por neuronas que, aisladas, se limitan a intercambiar impulsos. Sin embargo, la combinación de miles de millones de neuronas genera algo que llamamos conciencia, y con ella el amor, el odio o la curiosidad. Odiar el pepino es una propiedad emergente del cerebro: ninguna neurona odia el pepino. El cerebro es probablemente la máquina del universo que genera las propiedades emergentes más complejas, pero los ecosistemas también las tienen.

La **resistencia** es la capacidad de un sistema para aguantar una perturbación sin que se alteren sus características internas. La **resiliencia** es su capacidad para recuperarse cuando la perturbación sí ha cambiado su estructura. Ninguna de las dos está en los elementos del sistema. Si se mata un conejo, no se regenera; si se le corta una pata, no le vuelve a crecer. En cambio, un bosque quemado puede recuperarse, según cómo haya sido la perturbación. Y si una especie invasora llega a un bosque, puede que, según cómo sea ese bosque, no llegue a establecerse. Ninguna de las piezas del sistema sabe luchar contra la especie invasora ni tiene instrucciones en su genoma para recuperarse tras una perturbación, pero el conjunto sí. La resistencia y la resiliencia surgen de las innumerables interacciones entre los elementos del ecosistema: organismos que se comen unos a otros, que se facilitan, que entran en simbiosis o que se infectan sin llegar a matarse. Todo ello forma una red que hace que los sistemas más diversos resistan mejor las perturbaciones y se recuperen mejor de ellas.

Sabemos que hay una relación muy clara, aunque no absoluta, entre diversidad, resistencia y resiliencia: los sistemas más diversos suelen ser más resistentes y más resilientes. Esta relación ha sido uno de los debates clásicos de la ecología, y conviene matizarla. La diversidad tiende a estabilizar las propiedades agregadas de la comunidad, como la biomasa o la productividad, pero no necesariamente las poblaciones de cada especie, y el efecto depende de la estructura de las interacciones. La consecuencia para la gestión es directa. Conviene que los sistemas forestales sean más diversos, porque eso supone una gran ventaja.

Una vez descrito el concepto, podemos proyectarlo en otra dimensión, la fenomenológica, que estudia de qué depende la diversidad. En la Tierra la diversidad no es homogénea: hay lugares con más y lugares con menos. Esto vale para los sistemas forestales y naturales, pero también para otras comunidades, como la microbiota intestinal, que varía de una persona a otra según muchos factores. Los factores que determinan la diversidad nos servirán más adelante para interpretar los mapas: ante una zona con más o menos diversidad, podremos proponer a qué se debe.

El primer factor es el tiempo. Cuanto más tiempo ha pasado desde que un sistema recibió la última perturbación, más diversidad acumula. Si arrasamos un bosque, al principio apenas hay diversidad, pero a lo largo de doscientos años la va acumulando. Esto es la sucesión ecológica.

Antes de definirla conviene detenerse en cómo se define un concepto. Lo primero es preguntarse qué tipo de cosa es. La sucesión no es un objeto tangible, sino un proceso. Un proceso implica cambio en el dominio del tiempo. Falta otro ingrediente: qué lo desencadena. En este caso, una perturbación. Con estas piezas la definición sale casi sola. A menudo creemos tener una idea clara en la cabeza, pero no somos conscientes de si la entendemos hasta que la expresamos. Hablar y escribir no ayudan a pensar: hablar y escribir es pensar.

La **sucesión ecológica** es el proceso por el cual, después de una perturbación, un ecosistema o una comunidad experimenta una recuperación durante la que se van acumulando especies y biomasa. La sucesión es también una propiedad emergente. Si se secuenciaran los genes de todos los organismos de un bosque, en ninguno aparecería una instrucción del tipo «cuando haya un fuego, vuelve a crecer». Ocurre de forma espontánea, de manera tan inevitable como la ley de la gravedad. La vida ocupa el espacio disponible, se expande. Algunas hipótesis proponen que las razones son termodinámicas: desde ese punto de vista, la vida sería inevitable, porque es el invento que mejor contribuye a disipar la energía, como exigen las leyes de la física. Es una idea sugerente, pero no un resultado establecido.

En general, la diversidad aumenta a medida que avanza la sucesión, aunque en muchos sistemas alcanza su máximo en etapas intermedias y disminuye después. Por tanto, si encontramos un territorio que acaba de sufrir un incendio, sabemos, sin necesidad de contar especies, que hay menos de las que podría haber en ese lugar.

El segundo factor es la estabilidad, muy relacionado con el anterior. Cuanto más estable es un territorio, más diversidad tiene. Estable significa que las variables ambientales no cambian en el dominio del tiempo: el suelo mantiene sus características, el clima es parecido y no hay terremotos que conviertan una solana en una umbría. La razón es que la vida tiende a ocuparlo todo hasta donde lo permiten las condiciones ambientales. Donde las condiciones son buenas para la vida hay mucha vida, y donde son peores hay menos; en una selva tropical hay más vida que en la cumbre de una montaña. Cuanto más tiempo de estabilidad haya para que la vida lo ocupe todo, más diversidad habrá. Si las condiciones cambian, por ejemplo de un clima tropical a uno semiárido, sobra biomasa: no puede sostenerse el mismo bosque con menos agua y menos recursos. La diversidad cae y el sistema tiene que reestructurarse. Esa reestructuración ocurre a una escala temporal lenta, y por eso los cambios climáticos bruscos son tan perjudiciales.

El tercer factor es, en el fondo, el anterior visto al revés: cuanto más duro es el medio, menos diversidad hay. La dureza puede deberse a condiciones ambientales poco favorables (poca agua, mucho frío o mucho calor, contaminación) o a que esas condiciones cambien mucho, de modo que la vida no tenga margen para adaptarse. En ambos casos hay menos recursos y menos «inventos» biológicos capaces de vivir allí. En la alta montaña hace mucho frío y, aunque hay agua, durante buena parte del año está en forma de nieve y no es accesible para los seres vivos. Eso hace que apenas haya suelo, y todo junto deja espacio para muy pocas soluciones biológicas. En una selva tropical ocurre lo contrario: el clima es estable, sin estaciones marcadas y con temperaturas casi constantes y benignas. Casi cualquier resquicio de una hoja es un microhábitat adecuado para alguna especie, y la vida tiene muchas posibilidades de expandirse.

El último factor es la productividad: cuanto más productivo es un sistema, más diversidad tiene. Este factor es un poco circular, porque un sistema es productivo, en parte, porque es diverso. Además, la relación no siempre es creciente: a escala local es frecuente que la diversidad alcance su máximo con productividades intermedias y disminuya en los sistemas más productivos. Es el que menos usaremos en lo que sigue.

> **Pregunta del aula.** ¿La resiliencia es directamente proporcional a la sucesión?
>
> **Respuesta.** La pregunta es más compleja de lo que parece, porque compara dos cosas de distinta naturaleza. La sucesión es un proceso y la resiliencia es un atributo o propiedad. Un paralelismo ayuda a verlo. El crecimiento de una persona desde que nace hasta la edad adulta es un proceso; a lo largo de ese proceso cambian sus atributos físicos y psicológicos, como la altura o la capacidad cognitiva. La resiliencia sería el equivalente a la altura: un atributo que puede medirse en distintos momentos del proceso. La pregunta correcta es, entonces, cómo cambia la resiliencia a lo largo de la sucesión. Y la respuesta más extendida es que tiende a hacerse más intensa, porque a medida que el ecosistema acumula especies se va trenzando una red de interrelaciones que le da más capacidad para recuperarse de las perturbaciones. Es, sin embargo, una tendencia discutida, y en este punto conviene distinguir entre resistencia y resiliencia: las comunidades de las primeras etapas de la sucesión suelen recuperarse más rápido tras una perturbación, mientras que las maduras tienden a ser más resistentes. En los humanos ocurre algo parecido: la capacidad de recuperarse mejora al hacernos mayores y, a partir de cierto momento, vuelve a disminuir.

Con estos factores podemos interpretar los patrones de cambio de la diversidad que se observan en los mapas. Un primer ejemplo es un mapa de riqueza de aves paseriformes [Figura: mapa de riqueza de especies de paseriformes con un fuerte gradiente desde el ecuador]. Lo primero que se aprecia es que hay más especies en el ecuador que en el resto del territorio. El mapa no muestra abundancias, sino solo riqueza: no permite decir que en el norte haya mucha abundancia de una sola especie, sino que hay mucho territorio con pocas especies.

Ese mismo mapa sugiere otro patrón: parece haber más diversidad en el sur que en el norte. En realidad lo que hay es un gradiente: tanto si nos alejamos del ecuador hacia el norte como hacia el sur, las condiciones ambientales se hacen más duras y la diversidad baja. La asimetría aparente se debe a que hay mucha más tierra emergida en el hemisferio norte, con toda Norteamérica y toda Asia, que en el sur, donde solo hay una parte de África y otra de Sudamérica, que además se estrecha hacia el sur. Cada fragmento de tierra emergida tiene una riqueza parecida a la de otro situado a la misma latitud en el hemisferio opuesto.

El mapa encierra otra lección. Lo que muestra no es América, sino África. Basta con que alguien diga que es América para que todos lo aceptemos sin mirar con atención. El error procede de un libro de texto real, que publicó el mapa mal identificado, y se usa aquí deliberadamente para mostrar que nuestro cerebro a veces nos engaña, sobre todo con este tipo de representaciones.

Hay muchos mapas que muestran la distribución de la riqueza o de la diversidad, y todos repiten el mismo patrón. En Norteamérica, la riqueza de especies de invertebrados del suelo es muy baja en el norte y mucho más alta en el sur [Figura: mapa de riqueza de invertebrados del suelo en Norteamérica]. La diversidad de plantas en los ecosistemas forestales es enorme en los trópicos (la Amazonía, la cuenca del Congo e Indonesia) comparada con la del resto de bosques del planeta [Figura: mapa mundial de diversidad de plantas en ecosistemas forestales]. En todos los casos, la riqueza y la diversidad bajan conforme nos alejamos del ecuador. La explicación coincide con los factores vistos. Las condiciones ambientales son más benignas en el cinturón tropical. Además, son zonas que han mantenido condiciones relativamente benignas durante largos periodos, aunque también han experimentado cambios climáticos importantes, como los de las glaciaciones del Pleistoceno. Son, o eran, lugares poco perturbados, y por eso almacenan mucha diversidad. Hay, por otra parte, otras hipótesis que contribuyen a explicar el gradiente latitudinal, como la mayor energía disponible, la mayor superficie de las zonas tropicales o sus tasas de diversificación.

Queda por ver cómo se calcula la diversidad, que es lo que necesitamos para hacer un mapa. Hay muchas formas de hacerlo, porque la diversidad es un concepto muy estudiado. Usaremos una expresión matemática muy aceptada, el **índice de Shannon**. Debe su nombre a Claude Shannon, un inventor revolucionario que trabajó en una empresa de telecomunicaciones de Estados Unidos y que está en el origen de buena parte de la tecnología actual. Sus trabajos sentaron las bases teóricas de la compresión de datos, que hoy usamos constantemente para comprimir imágenes y archivos. Estudió cómo transferir información de un lugar a otro reduciendo el volumen de datos que se transmite, y para ello tuvo que desarrollar expresiones matemáticas que indicaran cuán diversa es una fuente de datos. Una de ellas es la que usamos para medir la diversidad [Referencia: podcast *Kaizen*, episodio dedicado a la biografía de Claude Shannon].

Según este índice, la diversidad de una comunidad es el sumatorio, con signo negativo, del producto de la abundancia relativa de cada especie por el logaritmo en base 2 de esa abundancia relativa, para todas las especies de la comunidad, desde la primera hasta la número S, siendo S la riqueza. Escrito de forma compacta: `H = −Σ pi · log2(pi)`, donde `pi` es la abundancia relativa de la especie i. El índice se conoce también como índice de Shannon-Wiener. Con logaritmos en base 2, como los que usó Shannon y los que usaremos aquí, el índice se expresa en bits. En ecología también es habitual usar el logaritmo neperiano, y entonces el índice se expresa en nats. Conviene indicar siempre la base, porque los valores calculados con una y otra no son directamente comparables.

Un ejemplo sencillo permite ver cómo funciona. Calculemos la diversidad del color de pelo en un aula de siete personas, con dos «especies»: pelo moreno y pelo rubio. Si hay una persona rubia y seis morenas, la abundancia relativa de los rubios es 1/7 y la de los morenos, 6/7. La diversidad será el resultado de sumar 1/7 por el logaritmo en base 2 de 1/7 y 6/7 por el logaritmo en base 2 de 6/7, y cambiar el signo. El resultado es H ≈ 0,59 bits, frente al máximo de 1 bit que tendría un aula con el mismo número de personas morenas y rubias. El signo negativo tiene una razón sencilla. La abundancia relativa es, por definición, un número menor o igual que 1, y el logaritmo de un número menor que 1 es siempre negativo. Si solo hay una especie, su abundancia relativa es 1, su logaritmo es 0 y el índice vale 0, que es su valor mínimo. La suma de muchos términos negativos es negativa, lo que resulta poco intuitivo. El signo negativo delante hace que el índice sea positivo y que un número mayor signifique más diversidad.



## 3. Proyectar la teoría al espacio (y un poco al tiempo): Generación de un mapa de diversidad biológica

Hasta aquí hemos descrito el concepto de diversidad y hemos esbozado cómo se calcula. El paso siguiente es convertir ese cálculo en un mapa. Conviene empezar por cómo se llega a algo así, porque no se llega de una vez.

Lo habitual en la enseñanza es que el profesorado cuente los procesos tal como los hace él. Eso tiene poco valor para el aprendizaje: lo único que se ve es cómo una persona con experiencia repite algo que ha hecho muchas veces. El aprendizaje está en cómo se llega al resultado, en los errores que aparecen y en la forma en que una mente no experta se enfrenta al problema. El script y el mapa que usaremos se obtuvieron mediante un proceso iterativo. **Iterar** es repetir un proceso de manera que en cada repetición haya una mejora. Es un movimiento helicoidal, parecido al de los buitres, que no se lanzan en picado sobre la comida, sino que descienden en círculos hasta aterrizar. No conviene aspirar a llegar directamente al script final. Se llega por aproximaciones sucesivas: primero un esquema en la pizarra, después un esquema en la pantalla y, por último, el ordenador.

En el trabajo profesional y en el trabajo fin de máster rara vez habrá alguien que dedique horas a explicar este recorrido. Lo habitual es que haya que recorrerlo en solitario. Por eso es útil generar diagramas sencillos que sirvan de punto de partida e ir trabajando sobre ellos.

Así que, en esta sección pondremos el foco en el cómo más que en el qué. Trataremos de generar un mapa de diversidad.

¿Cómo podemos generar un mapa de diversidad? Nos hemos preguntado esto en clase. Cada estudiante ha conversado un rato con una IA para tratar de aprender cómo hacer esto. De manera muy resumida, hemos obtenido las siguientes ideas:

- La IA no recomienda usar una base de datos global como GBIF por varias razones:
  - Los datos de GBIF no están bien espacializados. Muchos de ellos tienen distorsiones deliberadas en la georreferenciación para proteger a las poblaciones de especies amenazadas.
  - En otras ocasiones, la georreferenciación se refiere a datos con una resolución espacial muy alta.
  - Los datos de GBIF no responden a un muestreo exhaustivo y constante en el territorio. Hay zonas mucho más muestreadas que otras. Eso implica que el mapa resultante heredaría ese sesgo de muestreo.
  - Los datos de GBIF no muestran abundancia de especies sino datos de presencia de individuos. Emular la abundancia contando cuántos individuos de cada especie hay en un recinto espacial dado, es incorrecto.
- En las conversaciones indicamos que usaremos una malla regular de unos 250 m para emular la delimitación de una comunidad ecológica. Esto tampoco gusta a la IA por las siguientes razones:
  - La diversidad es un concepto cuyo significado cambia con la escala. Esto se aplica a los distintos taxones biológicos. La diversidad de una fracción del suelo, por ejemplo, debe de medirse a una escala diferente que la que usamos en un bosque. Usar una escala constante para todos los grupos taxonómicos es un error conceptual.

Aunque la IA critica nuestra aproximación, acordamos probar con nuestro planteamiento inicial (GBIF y cuadrícula de 250 m) por lo siguiente:

- La zona en la que trabajaremos tiene muchos puntos de presencia de especies. Esto elimina o reduce, en teoría, el sesgo de muestreo. Casi todo el territorio está muy muestreado.
- La georreferenciación de los puntos de presencia es relativamente buena por la msima razón anterior: hay mucha experiencia muestreando este territorio.

Acordamos con la IA (gemini en este caso) compartir con ella los resultados obtenidos para contrastar si nuestra decisión es adecuada o no. [Aquí](https://share.gemini.google/ym940Wq1H17p) está disponible la conversación que mantuve con la IA sobre esto. Si la lees, verás cómo sugiere posibles errores y sesgos de nuestros resultados. Sería interesante analizar estas sugerencias. 





### 3.1 Una propuesta para generar un mapa de diversidad usando información de GBIF

#### 3.1.2 El cálculo con tablas: el primer flujo de trabajo como andamio

Para cuantificar la diversidad biológica se pueden utilizar muchos índices. En nuestro caso usaremos el denominado índice de Shannon-Wiever, que es uno de los más robustos y comunmente utilizados. Para su cálculo se necesita la siguiente información:

+ Delimitación espacial de la comunidad para la que queremos calcular el índice de diversidad.
+ Listado de especies existente en esa comunidad.
+ Abundancia de cada especie en dicha comunidad.

La siguiente presentación muestra de forma muy sencilla en qué consiste este método.



<iframe src="https://prezi.com/p/embed/jLHzHdM6BpTgCUa4WaUt/" id="iframe_container" frameborder="0" webkitallowfullscreen="" mozallowfullscreen="" allowfullscreen="" allow="autoplay; fullscreen" height="415" width="738"></iframe>

Esta presentación se puede descargar [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/heads/main/presentacion/1_mapa_diversidad.exe.zip) para Windows, [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/heads/main/presentacion/1_mapa_diversidad.zip) para Mac y [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/heads/main/presentacion/1_mapa_diversidad.pdf) en formato pdf. 



> **Recuadro.** ¿Qué es una tabla y para qué sirve?
>
> Una **tabla** es una estructura para almacenar datos, probablemente la mejor que hemos inventado, que ordena la información en filas y columnas. Los datos se guardan en las celdas y pueden ser letras, números u otros tipos. Pero lo esencial de una tabla es que es un objeto (físico, en una pizarra o en una servilleta, o digital) que sirve para caracterizar entidades del mismo tipo. Por ejemplo, una tabla llamada «personas» puede caracterizar a las personas de un aula. Sus columnas, también llamadas campos, son los atributos que usamos para caracterizarlas: el nombre, el documento nacional de identidad o un código numérico que actúe como identificador. Cada campo es un atributo, y cada fila es uno de los elementos que se caracterizan. Esto se cumple siempre, de modo que la unidad elemental de una tabla es la fila.
>
> La confusión habitual procede de las hojas de cálculo, cuya unidad de trabajo sí es la celda. Si la unidad elemental de una tabla fuera la celda, podríamos ordenar un campo sin que se ordenaran los demás y acabaríamos asignando a una persona el documento de identidad de otra. Por la misma razón, una tabla de personas no sirve para caracterizar sillas, que no tienen ni nombre ni documento de identidad. Para las sillas hará falta otra tabla con atributos propios: el color, el número de patas, la dureza del respaldo o si tiene ruedas. No entender estas diferencias puede llevar a errores graves, y hay muchos casos documentados de usos desastrosos de las hojas de cálculo por no entender que no son bases de datos.
>
> El mundo digital se basa en tablas, no solo porque pueden tener millones de filas, sino porque pueden relacionarse entre sí. Pensemos en una base de datos para registrar en qué asignaturas está matriculado cada estudiante. Necesitamos una tabla de estudiantes y otra de asignaturas, con atributos propios de cada asignatura, como su nombre o si es obligatoria. El profesorado que la imparte podría parecer un atributo de la asignatura, pero es un atributo de segundo orden, porque puede cambiar, igual que la ropa que lleva una persona no es un atributo suyo. Cada tabla tiene un campo identificador (el identificador de la persona y el de la asignatura). La potencia de una base de datos está en que podemos crear una tercera tabla intermedia, «asignaturas por persona», con esos dos identificadores. Es una entidad menos intuitiva que las otras dos, pero las relaciona: la persona 1 está matriculada en la asignatura 1 y en la 8, la persona 2 en la 8 y en la 1, y así sucesivamente. Las tres tablas se relacionan a través de esos campos.
>
> En las bases de datos relacionales, el campo que identifica de forma única cada fila de una tabla se llama **clave primaria**. Cuando ese mismo campo aparece en otra tabla en virtud de una relación, se llama **clave ajena**. La diferencia fundamental es que los valores de una clave primaria no se repiten, mientras que los de una clave ajena pueden repetirse. En la tabla de asignaturas, la asignatura 3 aparece una sola vez; en la tabla intermedia aparece tantas veces como personas se hayan matriculado en ella.
>
> Este modelo lo propuso en 1970 Edgar F. Codd, un ingeniero que trabajaba en IBM y que murió sin saber que el mundo acabaría girando en torno a su invento. Casi todo lo que hacemos en internet, R, la IA o cualquier búsqueda se apoya en esta estructura. Las bases de datos relacionales tienen asociado un lenguaje propio para operar con ellas, el SQL. Usaremos una parte pequeña de todo esto en el script del mapa de diversidad.



Volvamos a los datos de diversidad. Supongamos que los hemos guardado en una tabla que representa una entidad algo más abstracta que una persona: el número de individuos por especie y por comunidad. Cada fila se caracteriza por la comunidad en la que se tomaron los datos, la especie observada y el número de individuos de esa especie en esa comunidad [Figura: tabla de ejemplo con los campos comunidad, especie y número de individuos para cuatro comunidades].

A partir de esta tabla podemos calcular la diversidad de cada comunidad. El índice de Shannon necesita la abundancia relativa de cada especie, que es el cociente entre el número de individuos de la especie y el número total de individuos de la comunidad. Necesitamos, por tanto, un numerador y un denominador. El numerador ya está en la tabla, porque ya hemos contado cuántos individuos de cada especie hay en cada comunidad. (En los datos con los que trabajaremos después no será así, pero eso lo veremos más adelante).

Para obtener el denominador hay que sumar los valores del campo «número de individuos» agrupando por el campo «comunidad». Dicho así suena rimbombante, pero es muy sencillo. El resultado es una tabla nueva con tantas filas como comunidades. Cuando agrupamos por un campo, la tabla resultante tiene tantas filas como valores distintos tenía ese campo. En el ejemplo, la suma da 20 individuos en la comunidad 1, 10 en la 2, 12 en la 3 y 17 en la 4.

El paso siguiente es unir las dos tablas mediante un campo común, la comunidad. Al unirlas, a cada fila de la tabla con más filas se le añaden los campos de la otra. Todas las filas de la comunidad 1 reciben el valor 20 en el nuevo campo de individuos totales, las de la comunidad 2 el valor 10, y así sucesivamente. A partir de aquí se crean campos nuevos: uno con el cociente de los dos anteriores (la abundancia relativa), otro con su logaritmo en base 2 y otro con el producto de ambos. Por último, se suman los valores de ese último campo agrupando por comunidad y se cambia el signo. La tabla resultante tiene cuatro filas, una por comunidad, con su índice de Shannon.

Esta es toda la complejidad matemática del método. Lo único que hay que entender es que las tablas guardan información sobre un tipo de elemento, que se relacionan entre sí y que podemos operar con ellas agrupando por distintos campos. Después repetiremos esto cientos de miles de veces, pero lo hará el ordenador. Con este esbozo ya tenemos un mapa de manera implícita: si tenemos una tabla con el índice H de cada comunidad y un mapa con la distribución de las comunidades, basta con unirlos.

Para generar un mapa de diversidad necesitamos, por tanto, un conteo de individuos de cada especie en un territorio, que esos datos estén espacializados y operar con tablas mediante procesos de agregación y agrupación. Este primer esquema no es operativo: por mucho que se intente ejecutar en R, no produce nada. Es un esquema conceptual. Pero es un paso necesario para llegar al flujo de trabajo operativo. Funciona como un **andamio**: una estructura provisional que permite construir el aprendizaje y que se deja de lado cuando ya no hace falta. Definir andamios propios es un recurso metacognitivo muy útil.



#### 3.1.3 Flujo de trabajo ejecutable con R

En esta sección integraremos lo aprendido en el andamio anterior para trascenderlo y generar un flujo de trabajo ejecutable por R. Este proceso de pasar de un flujo conceptual a uno ejecutable es muy importante. Cuando terminemos esta sección, el andamio nos resultará prescindible. Pero él es el que nos ha ayudado a llegar hasta aquí.

##### 3.1.3.1 Los datos de presencia de GBIF

[GBIF](https://www.gbif.org/) (*Global Biodiversity Information Facility*) es una infraestructura global que reúne datos de presencia procedentes de colecciones biológicas, observaciones ciudadanas, inventarios y otros proyectos. Una parte de esos datos procede de la digitalización de herbarios y colecciones zoológicas. Los herbarios y las colecciones guardan especímenes de distintas especies, y cada uno tiene una ficha. En un pliego de herbario aparecen la especie, el lugar de recolección (fundamentalmente sus coordenadas) y otras características. La iniciativa está financiada por los países que forman parte del consorcio, que han digitalizado sus colecciones. El resultado es una base de datos de unos 3700 millones de filas, espacializada, gratuita y descargable. Ofrece una posibilidad enorme para acceder a información sobre biodiversidad.

Desde el portal se accede a las ocurrencias, que no son ideas felices, sino datos de presencia de una especie en el territorio. Pueden consultarse como tabla o como mapa. En el mapa se despliegan los puntos de presencia de todo el mundo; al acercarse a España aparecen agrupados en celdas regulares, que responden a la escala de visualización, y al acercarse a Sierra Nevada se ven puntos cada vez más finos. En ese territorio están volcados los datos de los herbarios, de las colecciones faunísticas y de todos los expedicionarios que han registrado allí sus observaciones a lo largo del tiempo.

La gran ventaja de estos datos es su volumen, aunque conviene no sobrestimarla. Tener muchos datos reduce el error aleatorio, pero no corrige por sí solo un sesgo sistemático: si el muestreo se concentra en ciertas zonas, más datos con el mismo sesgo no lo eliminan. Lo que reduce, aunque no elimina, el efecto del sesgo de esfuerzo es que el muestreo sea denso en casi todo el territorio. Sierra Nevada no es un lugar poco visitado, sino un lugar donde se lleva muchos años investigando, y por eso está muy bien muestreado. Además, conocemos bien sus características ecológicas, de modo que el mapa resultante puede validarse con ese conocimiento.

Aun así, hay sesgos. Uno fácil de pasar por alto es un punto muy grueso en la ciudad de Granada, la más cercana a Sierra Nevada. No significa que allí haya mucha diversidad ni muchos registros reales. Son registros georreferenciados al centroide de la localidad, porque muchos pliegos de herbario solo indican «Granada» en el campo de localización. El campo de incertidumbre de las coordenadas que ofrece GBIF permite identificarlos y filtrarlos. En un trabajo profesional habría que depurar estos datos mediante procedimientos de curación de datos. Aquí no lo haremos, porque el objetivo es identificar los patrones espaciales de distribución de la diversidad.

Los datos de GBIF son distintos de los de la tabla que usamos como andamio. La tabla que descargamos no tiene un conteo de individuos ni indica la comunidad a la que pertenece cada registro. Esto no significa que el primer esquema estuviera mal, sino que los datos de las plataformas digitales no se generan pensando en nuestro uso. A GBIF no le importa que queramos hacer un mapa por comunidades. Y si los datos vinieran ya contados por comunidad, perderíamos la ubicación de cada registro.

Esto nos lleva a una idea muy importante. Los **datos brutos** se caracterizan porque permiten hacer muchas cosas distintas con ellos. Son como las células madre, totipotentes: a partir de ellas pueden generarse tipos celulares muy diferentes. En cambio, los datos ya procesados son como células diferenciadas, que en el proceso de diferenciación han perdido capacidades: una neurona no puede contraerse como un músculo. El mapa que generaremos solo servirá, y muy bien, para una cosa: ver cómo se distribuye la diversidad. Con los datos brutos se pueden hacer muchas más. Por eso es importante saber qué grado de diferenciación tienen los datos que usamos y, sobre todo, anotar qué transformaciones aplicamos a los datos brutos para convertirlos en datos derivados. Si no, no sabremos qué ha pasado con ellos.

En su momento accedí al portal de GBIF y descargué toda la información de presencia de especies en Sierra Nevada. Esto nos dará una idea bastante aproximada de cómo se distribuye la diversidad en esta zona. En nuestro caso, GBIF aporta una enorme cantidad de registros de presencia de especies en Sierra Nevada. Durante la práctica visitamos el portal de GBIF y simulamos la descarga. Como este proceso puede tardar unas horas, utilizamos datos que fueron descargados anteriormente por el profesor. Dichos datos de presencia de especies tienen el siguiente "aspecto" cuando son visualizados en QGIS. [Aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/heads/main/geoinfo/csv_gbif_sierra_nevada.zip) puedes descargar la capa con los datos de presencia de especies de Sierra Nevada. Como ves más abajo, son unos cuantos miles de puntos...

![puntos](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/heads/main/imagenes/puntos.png)



##### 3.1.3.2 Los datos de presencia de GBIF

Además de los datos de presencia, el esquema inicial necesitaba la distribución de las comunidades ecológicas. Usaremos como delimitación de la comunidad una cuadrícula de 250 m de lado. Es una delimitación arbitraria, en el sentido que vimos: responde a un criterio, y se ha comprobado que funciona relativamente bien. Con ese tamaño, la mayoría de las cuadrículas contienen muchos puntos de presencia, y las que no tienen ninguno son minoría. La nube de puntos de Sierra Nevada tiene unos 700 000 registros para un territorio de unos 2000 km², que no llega a 100 km de un extremo a otro. Es un volumen de datos considerable.

Aunque los datos de GBIF no indican la comunidad de cada registro, esa información está implícita. Como cada punto está georreferenciado, si sabemos dónde está cada comunidad podemos saber, mediante una operación espacial sencilla, en qué comunidad cae cada punto. Basta con pedir a un SIG que asigne a cada punto el identificador de la cuadrícula en la que se encuentra. Ocurre lo mismo con una dirección postal: quien da su código postal no necesita indicar el municipio, porque ya está contenido en él.

En el ejercicio de evaluación se pedirá generar el mismo mapa con otra delimitación de la comunidad, menos arbitraria que una malla regular. Un mapa de vegetación o de usos del suelo delimita parcelas que, a ojos de quien fotointerpreta, tienen características similares. Eso es, en el fondo, lo que hicimos al dibujar a mano las comunidades del territorio imaginario. Esas parcelas pueden servir como sustitutas de las comunidades ecológicas. De nuevo, no es exacto (nadie encuentra en el campo un cartel que diga «sale usted de una comunidad y entra en otra»), pero sirve.

En la siguiente figura puedes ver la distribución de presencias de especies en unas cuantas comunidades.

![puntos_comunidades](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/heads/main/imagenes/grid.png)



##### 3.1.3.3 El flujo de trabajo en R

Con los datos de GBIF y la cuadrícula de 250 m tenemos los dos elementos clave. El flujo de trabajo operativo que los combina está representado en el diagrama que ves a continuación (Puedes descargar el flujo de trabajo [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/heads/main/presentacion/sierra_nevada_shannon_R.drawio.zip). Se abre con [esta](https://www.diagrams.net/) aplicación).

Conviene compararlo con el esquema inicial. Aquel no era ejecutable, pero nos ayudó a entender lo que queremos hacer; una vez entendido, tendemos a no valorarlo, aunque sin él sería mucho más difícil entender el nuevo. Este sí es operativo: si estuviera perfectamente construido, podría pasarse a R y ejecutarse directamente.

En los diagramas de flujo de trabajo, los rombos suelen indicar operaciones (son como los verbos), los rectángulos representan objetos de datos y los trapecios, en este caso, objetos con una componente espacial, explícita o implícita. No hay un lenguaje estandarizado para estos diagramas, por lo que conviene incluir siempre una leyenda que explique qué significa cada símbolo. Bien hechos, se leen con facilidad: una tabla, una operación que la importa con una función de R, un objeto resultante, y así sucesivamente.

Antes de recorrerlo conviene explicar de dónde sale. Este flujo de trabajo se diseñó hace años, desde un conocimiento previo de los SIG y de las bases de datos relacionales. El primer intento fue hacerlo en QGIS, pero el programa no podía con tantas filas: la unión espacial tardaba días y no llegaba a completarse. El segundo intento fue trasladar a R lo que se sabía de QGIS y de las bases de datos relacionales, con la misma mecánica. Esta no es la forma de hacerlo, sino una de ellas. Los scripts son proyecciones en código de la forma de pensar, el conocimiento y la experiencia de quien los escribe. Lo importante es entender lo que hace el código, pero se puede aplicar uno diferente, en Python o en cualquier otro lenguaje. Una buena práctica es pedir a la IA que proponga un flujo de trabajo alternativo a partir de los conocimientos de cada cual.



<iframe frameborder="0" style="width:100%;height:3090px;" src="https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=sierra_nevada_shannon_QGIS_R.drawio#R7V3rc9s2Ev9rNNPejDV8Pz7Gip32Jr1L4ra59IsGJiGJDUUoJGXL%2FesPAAm%2BAFG0xJcleTy2CFIguLu%2F3cUCu5yos%2FXuQwg2q9%2BQC%2F2JIrm7ifp%2Boig3sqTgf6TlJWkxlLRhGXpu0iTlDQ%2FePzBplFnr1nNhlLYlTTFCfuxtyo0OCgLoxKU2EIbouXzZAvluqWEDlrA0DNLw4AAfcpd99dx4lbRaipm3%2FwK95YrdWTbs5MwjcL4vQ7QN0vtNFPVev9fu0w7XgPWV3jdaARc9F5rUu4k6CxGKk0%2Fr3Qz6hLZlst3vOZuNO4RB3OQLyj3Uvn%2FaWDfOnWp9%2BfD0%2BMfm%2FkZOmRXFL4wg0MX0SQ9RGK%2FQEgXAv8tbb%2BlDQ9KthI%2Fyaz4itMGNMm78G8bxS8pssI0RblrFaz89yw89fZoIbUMnHYcyX1j%2B84sR%2F%2FvH578s8%2BH225d%2FbvRUQkC4hHHNdSn3yLMUbpAS5gNEaxiHL%2FiCEPog9p7KsgBSkVpm1%2BVkxR9Syu6hcs2on4C%2FhUxYKlQH0SaR7oW3I6S93cDQw3eHIW7Dt8BwgJ%2FypiI1ge8tA%2FzZwdSk5zJJI%2BxxQbTKeBVtgOMFy98pn1Tc4K0pPNj%2F9956iZ%2FQ9x7xX%2BAQysxdL8QjQ4QM98%2FwcR7B8AmG0%2Bhpib%2B3QEGcstmkkhFjciIymhvZIndc4JH%2FmQ6UfP7lkAjgvmO4q2UaO6vJ6XdS1aMoKaGfcyCrKalXBQxrUgt8FqJJHQJNmILhy%2F%2FI96c6O%2FyWdkcP3u9KRy%2Fp0fEoNJuiUBkVDE0Ohu9h5OCHALj1w%2B2v9xz3whVaP27xOG6fV14MHzB8yJlnbArLPNiPg85BIJklEKiyzYGACXzrIBBS2Tis7Yjd3PB0ak6PzB8Aj6xPqZ5Oim2U6KTJBkcn7LzwhJKNrijFdFMdpbAu35CPmCixB%2Fwv5JGDJVUcBfETSWeZQFQMPd%2BfIR8RkxKggPQRUx1DTvpwEacfH1Eco3V6EKaUoMoJ82HhU9Oy8lwXBsSkxCH6Dlm32AmS6E8T5taLz2EIpJy0JI6RsipN7eKP2SMAVPXK1lPYys6qZes%2BNjZrvDnZy%2BaUXYd4G2GLysyIlPA6Bl5AfUCZHvs%2B2ERezntn5fnuR%2FCCtjG7DTs6YJM64xsjA7NHCq9mZWuqFn9kgdZVrK74ZnULzyqL3BBtfmeeEmnYII846ndPmPJRWximnVJS6bf4Fwv9jLiDOn6aGT6W82P8Sy4P4xkKMMqxfJE%2BIIjiZxjFRwtKBofDgvJKUejMH9RsThIeHA8%2FprfwnP%2BANexUbYu07sliUMC8dTwrrWNYadqvY13aWU7DV%2FcGfAyjAMTwlkyhIk4esnGeMHOXOBFxoYNny3h6Fiy9eOtehaSpYTD5iYlhtSkzTXrrQ2bkvTKD6XwVmVfNbk1OZsxXmogDeqZBb33ITMdTwatT0nAyyXj%2FWh9F6chH0fnJ5Dv80CD0wHQ6vVBFkqHldAelhm9HOCiV3vpQHBonH2TGNdOuotGyW3K0pDTprQ9J4VehzKl9FZO2XZHjNUqD3vqQkwbx%2B6sr0oMroqnHuSKdrWLzAc%2F7rXPJbkjz2OjZx0n4oCp1Qy7Wvrw6bH4x0RE%2B6Ir1yky%2BCso1JlImjcHHXq%2BOyBCOiKGNyxEx%2BADrJy%2FYRheqQjKcXN0Qtn%2Bn6IbIF%2ByGvEI0LswNMfi4KtZyM34D51VQLt0N4SOsVzdkCDfE4nd3D7o0Y%2FAB1c9bGDrb6HJDIhlYriszBh9HVclMV7%2BKxnVlpkwZPrBKYmftmplzFpSLWZsxrntXx%2BGLyBIvccPGRPiw6hcUXfDijHHdxJrt4ecDqSQr4nKjItetq%2FskhY%2BsEu1rXQXlGhURp%2FaWPBHDj1PSl6TF%2BLFF7MRNRJnyDl%2Bgb3b5OfxpSf5%2FCmEEA8cjKblko7QESWK8ByPyMcB%2FtgE59Q%2Bi%2FyLoQ8fBfAUuYLfHj5OMIOmQE91yvvWBvN79aXBUwNJe5aMl7Pj0qlc6HiwNq%2F2cd4Oj8GgqSIjGm9KhlLsuui6NBA%2BQul4z6gLaJFm2LEW5USTJkFXJ0mTNkjV16kRPp4n8cKnsKouoZeuOgpRPWeBTqZ0VdDCHEO5uCzrUCPtBULCkzPZQkX71E5kCFs2ook%2BVsjRYciUjNBlt%2Bs3TLFwNTQqQ%2B3VNpp4gJERmZipiZucxzC1O0uKxhhACN8HlvkvxAL39Bmv8RShUu1yEwlR45LKdLkXgsrb2gcu7rH0Ad%2BfFBdzio2%2BFMzlqycHpoGVgPIja3kDLUvQZYrUKYpNH6gyxGeXOXFs35bti96atjaq2tm17KhV%2BKu5nx7qbD5N6gYNCrL6p9k4faTJTJ%2B%2FegwYaPIrnIJpHi471dVESe9XeFUtr86VxDDnjcEmB61O9KxXOL5T1qsI1yyoocWlqm3qtIicHhQptr8B4XejhMMjbxvhp85RhKqD1a3ftpqxpnTe1%2BtfOfsuFc2RJUep0cddWeWAcNxeJ%2Fi05k5DD0QipP1EqC4%2BsD2nIGYEKljyEmxC9kOBo2MxyxyEIogUK15dhvWXJGIP5VoYJnaSwlydF011vuI%2BHL0PlYUtg9AVfU56qMofWDMwmJoZs5b%2B9WgIWg75agv0SctgSyONy%2BPhdbk4I6SxrDXw%2FW8ZRdGndTF2vwXc4p8XDz1Jd60bFO8Mml1PXliJU14aWNbfPSH7OXAxyVsheWP%2FFXIY%2BWoZgPSlXrS6dK9auPsQpUgE7ZZWAc63YTMsuMcESxCtNlWcAm960T31%2B%2B05O%2FTm%2BzblzgNisYVmgDTN17X%2Btp6nTwvTSSCyNyu9iKkNkrqgSu%2BiMgGLqU5bWlpkMgy8NITP89AIW9TqpP%2BihHXbltHEBjN%2F8RdyweeK6nReqdBZfZZBSWNXG4qRZUE66O0S9mRXLARClNUVU6%2FPs03jKpw6yYBRa0zkS3dKWryvVz4zOdf1JN9WpWQliqezNRIMGsVR%2Bi%2FR5%2BoSNow%2FDvVipbtwik0Xhcm5Wq4ISTZCGYhpTS7SbvLN50zC7Lt6G4RK9KUlIxNbXd07DFZ%2BRCMhuiVsZuB6xW44PnkhYb4PhQWrRNjFg8Me5mi%2BFM1%2BawQOzf%2FOl8VVg%2BzRfcglkOeb2wKzfVXztjYZBjEH22%2FevOkX8%2Bao%2B%2BH%2B6i%2FCvlxf03f5q3eo7LXtFw0j4o%2FFhqvN2SbSprZaVn66PwCsZZjrdJUyE0q8IpsbiCwebGteOuwCTux2eHMOQPsyjL3Ap6EIiiEPvEROeJITRBuRsw5AtUxEakjVHhOFDJ9gOIjNs6Iv641wUEE1dEIPpIqQv%2F%2Blvb34bSORWVCy2qFSEoTYVuCB5a%2Bs4ZIW2L3x2UAvJwy5I6xu5T8MuP%2Bt%2B9PgVymOzzix2mHaldIMXTSpnK8i2yq%2BqMPHtJdtMP79sM7H8CPY2Cy9sf9fjaXLPb5GYAd%2FZ%2BtTSBJOZMrklic1e4HpPnrtF4uQwsCayHzxG5N8Gke%2Fij0QOMTnpobMFbpqdQHpvYLkePn8U26ukLdqAoCRYLO3aSTKbyajD5SP4CROcVIbAf4WffiYfSbcSzeVegLXnvyRfX6MARRTepUvydG9JlO69%2B4A1weo35EJMfR3zAv%2BZhQhfkx0x3uiUO7jlPflMhqQTbuiYpYeulbNrmbwe1Y2Sd5OIQHYmc130zHnRE%2FdEL3kseWPJa9GZ36Lnnoue%2Bi46817YrRMmZrdmHghuKOpYcp5qWdJO0U5aZHqY6VrSZNKmwpMlGrQJ7bJTGdlySOpE0eZXqmQ7KOvnJT9xoxs5B1LFm51M3BJ2MlXBe85SMqZnloVRVFlLDzP%2BFhvLUpdex4lnhrEEUuN3CzWj7BYqMlv6LJg5Wxa5hXlr%2B1EMfp%2FGiE1dZ5GpWqt32DyOa0on2KBTsFOH64GYIgPx%2BzzYrufYos6jzZzYxWbTshNczy4waJbToxXR6qYpyI%2FuztU8vyiiWCYFlQ3EFw62F6d23O27mpfmYQps%2BNXFvLqYVxezxcijVF79HIeLqb%2BZDXUnmLem0f%2BxuYqimvrtuYpv1U9U5fJK2vB%2BIktWOns%2FURCKF1443Ead2nEXgPRHQHfoUB%2BBrIgJnDvsSTxR589OVtHIbRzsKyLyH63pTp93Af%2B9n4irkqy60cy%2Bihf58ylu5IjNm1UxbyorsDBoBEUZApnHI6zxfo7h9tvUjltgqvbOeZpYKw4ZXKRjvgZRA5PW0F0cmaXTy2UmsOfLWzpZs0Sg6s7YnV8GYC3CDkNxXEERNm5xUOSTN0nW0Hy0VMjBRdgiQxqDLRp2n2l%2FwGk63dLGNd3S9k%2B3rjbsBBtWieqbgkoOvduwN5OYewIMG0%2FWWq98ehoM%2Bcnaw3adGq9%2FfUzNlsRbLrAM4RIELpmf0fh99YIWw%2FlvyPZZ6hhs3yCbtk4AT9PNV8Ptq68ddw827GEFggAF52Sq7MomEJu9v6OYn6T1aacGic7vpWXnhdkMSZ2asqZYevK3XH5AlVR1qhn56UpaxJ7CbOLbsD7IX7NyG6vCz%2FbKN9bqEAFoc9v0rpRZCAoWMIMdyaDJEmiEqCytdPP3qIQ4k5wAcidqMwPXcyD%2FJRrozJXBgVtwg15DTNu3ZmT1imQqtsCp7d%2FInkcefi9apgb%2BslyB%2F6v0iqnndSX1SsfVSv9d6xV%2Be8wYk%2Bx6ymTQDaOagJxr%2BmJVQUGFqM4MvPmmdnjuZcNhN7n1ihjHeRCKahc9CLY81H5pVzEV%2BHeh3%2B2yt%2BWAxI5u4MLzBXaWs5zPIUbcfz98eXPGs1LbM9eLPRnPWgkVb7ZIwwGJl0MU6DzyYBiCeQCfgAum0WrTiA0DqtguOKnoU7k8Z1IVSxDe080p26PRi1rV3tjr9kRrTeIL9bb16Gl0VjjQvIu8ZZDpM4e%2BcjJ%2FERibUTh0NqO63pJMNdK9FSQ8B2j4DmZTjx%2Fb5PWWMZ2DyA3UYhTP%2F8YKvGOtOFQZe8uuvkMImzxBIYG82EophbnDKirnl5ZZi8DDpQTGVbdS432PQmHYXVpLfBzmqr3yyQqHFpMlKxddflOIls7KbujDbKEYW7p%2FbRb%2FQVM4too2fG1yzKSkvEaMXFqJw6d%2FaYCNvql558BNjLITia0L6OcIhk9eslglB2P25lXL4up62YKtf%2F3X1Di%2F7Ra1ODi8u31cL2vWB1mD74HO7b%2F%2B9zQ686sLb7MOSVXNKJJAzbRUimSSpiEVwj95ApJ6938%3D"></iframe>



El flujo empieza con la descarga de los datos de GBIF, un paso que aquí se omite porque los datos se proporcionan ya descargados. Es un archivo CSV con unos 50 campos, de los que nos interesan tres: el nombre científico, la longitud y la latitud, en coordenadas geográficas. Se importa a R con la función `read.csv`, indicando que los campos están separados por tabuladores, que el separador decimal es el punto y que hay cabecera. El resultado es un objeto llamado `presencias`, con unas 728 000 filas y 50 campos, cada una de las cuales es un punto de presencia de una especie.

El script carga dos paquetes. El paquete `sf` permite trabajar con objetos espaciales. El paquete `sqldf` enseña a R a hablar el idioma de las bases de datos, el SQL, un lenguaje muy sencillo, casi humano. La función `read.csv` no incorpora de forma explícita la geometría, así que el siguiente paso es convertir la tabla en un objeto espacial con la función `st_as_sf`, indicando los campos de longitud y latitud y el sistema de coordenadas 4326, que corresponde a coordenadas geográficas. El nuevo objeto, `presencias_geo`, tiene 49 campos: se han eliminado los dos de coordenadas y se ha añadido uno con la geometría de cada punto.

Ese objeto se reproyecta con `st_transform` al sistema de coordenadas de trabajo, el 23030 (ED50 / UTM zona 30N). Para trabajos nuevos conviene usar el sistema oficial en España desde 2015, ETRS89 / UTM zona 30N (EPSG 25830). La reproyección es necesaria porque el paso siguiente consiste en crear una malla de 250 m de lado, y no se puede construir a partir de coordenadas geográficas. Estas representan posiciones sobre una superficie esférica, no plana, y medir distancias sobre una esfera es muy complejo. Con los datos proyectados, la malla sí es cuadrada.

La malla se crea con la función `st_make_grid`, a partir de la extensión de la capa de presencias y con un tamaño de celda de 250 m. Después se aplica la función `st_sf`, que convierte el conjunto de geometrías que devuelve `st_make_grid` (un objeto `sfc`) en un objeto `sf`, es decir, en una tabla con una columna de geometría a la que se pueden añadir atributos. El resultado es el objeto `grid_250m_sf`. A continuación se añade la clave primaria: un campo nuevo, `id_250`, con una secuencia del 1 al 67 304. Es una forma poco elegante de hacerlo, porque el número está escrito a mano tras consultar cuántas cuadrículas tiene la malla, en lugar de calcularlo a partir del número de filas de la capa.

Añadir un campo con una secuencia numérica significa preparar la tabla para unirla con otra. Hace falta identificar de forma única cada cuadrícula, igual que identificábamos cada asignatura. Sin ese identificador tendríamos una capa con miles de polígonos sin nombre, es decir, sin identificador de comunidad. Ninguno de estos elementos (la malla, el mapa de presencias) estaba de forma explícita en el primer esquema. Allí, implícitamente, teníamos una capa dibujada a mano con la delimitación de las comunidades y un identificador para cada una.

El paso clave es la unión espacial con la función `st_join`, que asigna a cada punto de presencia el código de la cuadrícula en la que cae. La sintaxis se parece mucho a la de las uniones entre tablas. En el script, el argumento `left = FALSE` indica una unión interna: solo se conservan los puntos que caen en alguna cuadrícula, que en este caso son todos, porque la malla cubre toda la extensión de los puntos. El cálculo implica cientos de miles de comprobaciones, pero R lo resuelve muy rápido. El resultado es un objeto llamado `presencias_x_grid`, con el mismo número de filas que el anterior y un campo más: el código de la cuadrícula. Si una cuadrícula es la número 3523, todos los puntos que caen en ella tendrán el valor 3523 en ese campo, que es una clave ajena: es la clave primaria de la tabla de cuadrículas. La forma de nombrar los objetos tiene sentido. Este se llama `presencias_x_grid` porque resulta de combinar las presencias con la malla. Su geometría es de puntos, ya que lo que se ha hecho es asignar a cada punto un código, y tiene tantas filas como puntos. Ahora ya tenemos asignadas las comunidades, aunque todavía no el conteo de individuos.

Las operaciones de conteo, suma y agrupación no pueden hacerse directamente sobre un objeto espacial, porque el paquete que habla SQL no funciona con él. Por eso se extrae la tabla de atributos de la capa y se crea un *data frame* llamado `bio`, una tabla plana sin componente espacial en la que cada fila es un registro de presencia de una especie con el código de la cuadrícula en la que se encuentra. Por higiene, se eliminan todos los campos salvo los dos que interesan: el código de la cuadrícula y el nombre científico. Ordenando por cuadrícula ya se ven cosas interesantes. En la cuadrícula 2, por ejemplo, hay dos registros de romero (*Rosmarinus officinalis*), uno de pino (*Pinus pinaster*) y uno de encina (*Quercus ilex*). La tabla del andamio sigue ahí: ya no sirve, pero ayuda.

A partir de aquí el flujo se divide en dos líneas de procesamiento, una para el numerador y otra para el denominador, ambas con instrucciones SQL. La primera crea la tabla del número de individuos por especie y por cuadrícula. La instrucción SQL empieza con `SELECT`, que significa «selecciona». Leída como lo haría un humano, dice: selecciona el campo `id_250`, el campo del nombre científico y un campo nuevo que resulta de contar cuántas veces se repite cada nombre científico en la tabla `bio`, agrupando por cuadrícula y por especie. La máquina la lee en otro orden: primero toma la tabla `bio`, después agrupa por `id_250` y por nombre científico y, por último, muestra los campos seleccionados. En la cuadrícula 2 del ejemplo, el resultado serían tres filas: una para la encina con valor 1, otra para el pino con valor 1 y otra para el romero con valor 2. En clase, la ejecución dio primero un error porque no se había cargado el paquete `sqldf`.

```sql
SELECT id_250, scientificName, count(scientificName) num_ind_sp_cuad
FROM bio
GROUP BY id_250, scientificName
```

La segunda línea calcula el denominador. Esta tabla tendrá menos filas que la anterior, porque se agrupa por un campo menos: solo por comunidad, no por especie. La instrucción toma la tabla del numerador, agrupa por cuadrícula y crea un campo nuevo, el número de individuos por cuadrícula, con la suma del número de individuos por especie y por cuadrícula. La tabla del numerador tiene unas 265 000 filas y la del denominador, unas 48 000, una por cuadrícula con datos.

```sql
SELECT id_250, sum(num_ind_sp_cuad) num_ind_cuad
FROM T_num_ind_sp_cuad
GROUP BY id_250
```

El paso siguiente une las dos tablas con un `LEFT JOIN`, una unión no espacial, usando el campo común `id_250`. La nueva tabla tiene tantas filas como la tabla más larga, porque lo único que hace la unión es añadir campos: la comunidad, la especie, el numerador y el denominador. Es lo mismo que teníamos en la tabla del andamio.

Después se calculan campos nuevos. Para la abundancia relativa hay un detalle que costó dos días resolver: en lugar de dividir directamente el numerador entre el denominador, se multiplica el numerador por `1.0`. En muchos lenguajes de programación, la división de dos números enteros se interpreta como una división entera y el resultado es otro entero. Para un humano no tiene sentido, pero para el ordenador sí. Multiplicar por `1.0` fuerza a que el resultado sea decimal.

El logaritmo en base 2 tiene también su truco. Algunos lenguajes no tienen implementados todos los tipos de logaritmos, y SQL, en este caso, no tiene el logaritmo en base 2. Hay que recurrir al cambio de base: el logaritmo en base 2 de un número es igual a su logaritmo en cualquier otra base dividido por el logaritmo de 2 en esa misma base; por ejemplo, su logaritmo neperiano dividido por el logaritmo neperiano de 2. Una ventaja de este truco es que el resultado no depende de la base que use la función de logaritmo del lenguaje. Con la abundancia relativa y su logaritmo en base 2 se calcula su producto.

El último paso es sumar los valores de ese producto agrupando por cuadrícula y multiplicar por −1. El resultado es la tabla `T_Shannon`, con tantas filas como comunidades con datos: 48 165. Contiene el índice de Shannon de todas ellas, con valores que van desde 0 hasta 10. Los valores más altos deben interpretarse con cautela. Con logaritmo en base 2, un valor de 10 exige al menos 1024 especies igual de abundantes en una cuadrícula de 6,25 ha, algo biológicamente muy improbable. Estos valores reflejan más bien la intensidad de muestreo y la acumulación de registros en un mismo punto, que es justo lo que advirtió la IA.

Para terminar, se vuelve a R sin SQL. La tabla `T_Shannon` se fusiona con la tabla de atributos de la malla mediante la función `merge`, usando el campo `id_250` en ambas. En la malla actúa como clave primaria y en `T_Shannon`, como clave ajena. Ahora la tabla de atributos de la malla tiene el índice H. Por último, la malla se exporta a un archivo shapefile, «Shannon_250_sierra_nevada», con la función `st_write`. Podría haberse exportado a GeoPackage. El archivo se abre en QGIS y ya tenemos un mapa del índice de Shannon de Sierra Nevada.

A continuación tienes las líneas de código en R. También puedes descargarlo [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/heads/main/geoinfo/shannon_sierra_nevada.R.zip).:

```R
# Este script genera un mapa del índice de Shannon en cuadrículas de 250x250 m a partir de los datos de presencias de especies existentes en GBIF.

# 1. Establece directorio de trabajo
setwd("/Users/fjbonet/Library/CloudStorage/OneDrive-UniversidaddeCórdoba/4_docencia/SIG_II_geoforest_UCO/repos_actos_docentes/P_shannon_SIG_II_Geoforest/preparacion")

# 2. Instalar y cargar los paquetes necesarios
install.packages("sf")
library(sf)

install.packages("sqldf")
library(sqldf)

# 3. Importamos el archivo csv de GBIF con sus atributos geográficos
presencias <- read.csv("0118822-200613084148143.csv", header = TRUE, sep ="\t", dec = ".")

# 4. Convertimos la tabla importada a un objeto geográfico tipo sf
presencias_geo <- st_as_sf(presencias, coords = c("decimalLongitude", "decimalLatitude"), crs = 4326)

# 5. Reproyectamos la capa creada al sistema de coordenadas 23030 (UTM)
presencias_geo_23030 <- st_transform(presencias_geo, crs = 23030)

# 6. Creamos una malla de 250 m con la extensión y sistema de coordenadas de la capa de presencias
grid_250m <- st_make_grid(presencias_geo_23030, cellsize = c(250, 250))

# 7. Transformamos la malla obtenida (tipo sfc) a tipo espacial sf
grid_250m_sf <-st_sf(geometry = grid_250m)

# 8. Añadimos un campo llamado id_250 a la malla. Le incluimos valores secuenciales desde 1.
grid_250m_sf$id_250 <- seq(1, 67304, by = 1)

# 9. Asignamos a cada punto de presencia el código del cuadrado de la malla en el que está. Unión espacial.
presencias_x_grid <- st_join(presencias_geo_23030,left = FALSE, grid_250m_sf)

# 10. Extraemos la tabla de atributos de la capa de puntos creada y borramos todos los campos menos los dos que nos interesan. 
bio <- as.data.frame(presencias_x_grid)
bio <- bio[c('id_250', 'scientificName')]

# 11. Calcular el número de individuos por especie y por cuadrícula (num_ind_sp_cuad)
T_num_ind_sp_cuad<-sqldf("SELECT id_250, scientificName,  count(scientificName) num_ind_sp_cuad  FROM bio GROUP BY id_250, scientificName")

# 12. Calcular el número total de individuos por cuadrícula.
T_num_ind_cuad<-sqldf("SELECT id_250, sum(num_ind_sp_cuad) num_ind_cuad FROM T_num_ind_sp_cuad GROUP BY id_250")

# 13. Fusionar las tablas anteriores para calcular Pi
T_num_ind_sp_cuad_mas_num_ind_cuad<-sqldf("SELECT id_250, scientificName, num_ind_sp_cuad, num_ind_cuad FROM T_num_ind_sp_cuad LEFT JOIN T_num_ind_cuad USING(id_250)")

# 14. Calcular pi por especie y por cuadrícula.
T_num_ind_sp_cuad_mas_num_ind_cuad<-sqldf("SELECT id_250, scientificName, num_ind_sp_cuad, num_ind_cuad, (num_ind_sp_cuad*1.0/num_ind_cuad) pi FROM T_num_ind_sp_cuad_mas_num_ind_cuad")

# 15. Calcular el log2 pi por especie y por cuadrícula (log = ln). Log2(pi)=log(pi)/log(2)
T_num_ind_sp_cuad_mas_num_ind_cuad<-sqldf("SELECT id_250, scientificName, num_ind_sp_cuad, num_ind_cuad, pi, (log(pi)/log(2))*pi log2pi_pi FROM T_num_ind_sp_cuad_mas_num_ind_cuad")

# 16. Calcular H por cuadrícula
T_Shannon<-sqldf("SELECT id_250, sum(log2pi_pi)*-1 H FROM T_num_ind_sp_cuad_mas_num_ind_cuad GROUP BY id_250")

# 17. Fusionar la tabla que tiene el índice de Shannon con la malla de cuadrículas.
grid_250m_sf<-merge(x = grid_250m_sf, y = T_Shannon, by.x = "id_250", by.y = "id_250")

# 18. Exportamos la capa de la malla obtenida a un fichero de formas para visualizarlo en QGIS.
st_write(grid_250m_sf, "Shannon_250_sierra_nevada.shp", append=FALSE)


```



> **Recuadro: formato Shapefile**
>
> El formato shapefile merece un comentario, porque conocer la historia de las cosas ayuda a entenderlas. Es un invento de principios de los años noventa, de una época en la que las bases de datos relacionales no eran tan potentes. Para representar objetos geográficos se usaban por separado una base de datos con la geometría y otra con los atributos alfanuméricos (lo que hoy llamamos tabla de atributos). Los programas que gestionaban unos y otros datos no se comunicaban entre sí. ESRI, la empresa creadora de ArcGIS, ideó un formato que hacía funcionar este sistema: el shapefile. Está formado como mínimo por tres archivos con el mismo nombre y distinta extensión: el `.dbf` contiene la base de datos alfanumérica, el `.shp` la geometría y el `.shx` un índice que permite localizar cada geometría dentro del `.shp`. Suele acompañarlos un `.prj`, con el sistema de coordenadas. Que una capa esté formada por varios archivos es un anacronismo que todavía heredamos, aunque cada vez menos. Hoy hay formatos más potentes, como el GeoPackage, que derivan de la idea de **geodatabase** o base de datos geográfica: una base de datos con tablas como las que hemos visto, pero con un tipo de campo especial que almacena geometrías (puntos, líneas y polígonos). Antes solo podíamos almacenar números y letras, con los que se puede calcular; un campo de geometría permite almacenar la representación espacial de algo. Esto rompe la limitación que obligaba a que una capa tuviera solo puntos, solo líneas o solo polígonos: en una geodatabase, una fila puede tener un polígono, otra un punto y otra una línea. Además, permite operar espacialmente: no solo sumar agrupando por un campo, sino preguntar, por ejemplo, cuántos elementos de una tabla están dentro de los de otra. Por eso existen los campos de geometría en los objetos espaciales de R.



## 4. Del mapa al patrón espacial y a sus causas

Un mapa de diversidad sirve de poco si nos limitamos a mirarlo. Para sacarle partido hay que ir un paso más allá y hacer dos cosas. La primera es reconocer los patrones espaciales, es decir, las regularidades en la forma en que la diversidad cambia de un lugar a otro: gradientes, manchas, discontinuidades o zonas que se parecen entre sí. La segunda es formular hipótesis sobre las causas de esos patrones. Para eso usaremos lo que vimos en la sección 2 sobre los factores que controlan la diversidad: el clima, el relieve, la estabilidad del ambiente a lo largo del tiempo, el estado sucesional de las comunidades o la acción humana. Haremos este ejercicio a tres escalas cada vez mayores. Empezaremos por una montaña, Sierra Nevada. Seguiremos con una región, Andalucía, y con un caso concreto en su sureste. Terminaremos con un gradiente que va desde Alaska hasta casi el ecuador. En cada caso nos preguntaremos qué patrón vemos, a qué puede deberse y cómo cambiaría si cambiaran las fuerzas que lo producen. Así veremos que algunos patrones se repiten a escalas muy distintas, aunque los procesos que los explican no siempre sean los mismos.



### 4.1 Identificación de patrones espaciales de la diversidad en Sierra Nevada

El resultado de la sección anterior es un mapa que muestra la distribución de la diversidad en Sierra Nevada. Representémoslo en QGIS tal y como se observa en la siguiente imagen. ¿qué patrones espaciales podemos identificar?, ¿cómo se explican estos patrones espaciales?

Al superponer el mapa de diversidad, con cierta transparencia, a un mapa de sombreado del relieve, los patrones se hacen evidentes. Sierra Nevada es una montaña orientada de este a oeste, con las cumbres en el centro, desde donde el terreno desciende hacia el norte y hacia el sur.

Recapitulemos el recorrido. Hemos definido la diversidad, hemos identificado los factores que hacen que un lugar tenga más o menos diversidad que otro, hemos definido cómo cuantificarla y hemos ideado un método, algo tosco, para cuantificarla y cartografiarla en un territorio amplio. El resultado es un mapa en el que se ven ciertos patrones.

El más evidente es que, a mayor altitud, menor diversidad. Es el patrón que se observa en casi todas las montañas (ver siguiente figura). Pero no es el único. Algunas zonas no tienen datos porque son cultivos, que no sirven para este análisis. Los barrancos tienden a mostrar más diversidad. La parte noroccidental de la sierra tiene bastante más diversidad. Y la parte oriental tiende a tener menos: zonas situadas a la misma altitud que otras del oeste tienen menos diversidad. Este último patrón es más sutil y requiere conocer bien el territorio para apreciarlo.



![esquema_hipotesis_1](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/heads/main/imagenes/hipotesis1.jpeg)



> **Recuadro. Cómo representar el mapa en QGIS.**
>
> Para ver patrones, el mapa tiene que estar coloreado según el valor del índice. En QGIS se usa la simbología graduada sobre el campo H, que contiene el índice de Shannon. No debe usarse la categorizada, porque intentaría asignar un color distinto a cada valor del campo, y como hay muchísimos valores distintos (con muchos decimales), harían falta infinitos colores. Conviene configurar el símbolo con el contorno transparente y elegir una rampa de color, por ejemplo la espectral.
>
> Queda decidir cómo se definen las clases. Para entenderlo hace falta el concepto de histograma. Un **histograma** es una representación que indica cuántos elementos hay de cada tipo. En el eje X se sitúan los valores del campo H, que van de 0 a 10 aproximadamente, y en el eje Y el número de cuadrículas que tienen cada valor. En este caso hay muchas cuadrículas con valores cercanos a 0 y, después, una especie de campana de Gauss. El histograma representa los datos en bruto. Para pintar el mapa hay que decidir dónde cortar el histograma: cuántas cuadrículas irán de amarillo, cuántas de verde, etc. Cada método de clasificación es una forma distinta de dividirlo.
>
> El más sencillo es el intervalo fijo: todos los intervalos tienen la misma anchura en unidades de la variable. Con un tamaño de intervalo de 1 hay una clase de 0 a 1, otra de 1 a 2, otra de 2 a 3, y así sucesivamente. Esta representación es inadecuada aquí, porque donde se concentran casi todos los valores solo hay dos clases, y el mapa sale casi todo naranja y rojo. El intervalo igual divide el rango de valores en clases de la misma anchura y tampoco sirve, porque da una representación parecida. Lo que necesitamos es que haya más intervalos donde hay más densidad de valores. Eso se consigue con el conteo igual (cuantiles), que asigna a cada clase el mismo número de cuadrículas, o con las rupturas naturales (Jenks), que buscan los cortes que minimizan la variación dentro de cada clase. Ambos aumentan la densidad de intervalos donde hay más cuadrículas, y el mapa muestra más colores y más patrones. En este caso, los cuantiles parecen funcionar todavía mejor. Los datos numéricos son los mismos en todos los casos: cada cuadrícula conserva su valor de diversidad. Lo que cambia es lo que ayuda a ver la representación.



![Sierra_nevada](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/heads/main/imagenes/shannon_Snevada_250.png)

La imagen inferior muestra la misma información pero con un "filtro de paso bajo"

El mapa suavizado permite matizar el patrón altitudinal. Es cierto que la diversidad baja al subir. Pero si se desciende un poco más por la montaña, la diversidad vuelve a bajar. Lo que ocurre en realidad es que la diversidad es baja en la parte inferior, sube y luego vuelve a bajar. El patrón se repite en varias laderas, salvo donde hay cultivos. En el mapa aparece también el límite del Parque Nacional de Sierra Nevada.

¿Por qué baja la diversidad al subir? Porque con la altitud las condiciones se hacen más duras: hace más frío y las condiciones son más extremas. ¿En qué otras condiciones es más duro el medio? Con calor extremo y con sequía. La actividad humana también influye, pero la dejamos de lado para no enturbiar el argumento. Para entenderlo conviene ver cómo cambian la temperatura y la precipitación a lo largo de una montaña (ver siguiente figura). En la parte alta hay un clima alpino y, en las zonas medias, un clima apto para el bosque. En la parte más baja, sobre todo en un territorio tan meridional dentro de Europa, el clima es muy seco, semiárido. Al subir, las condiciones mejoran, porque llueve más y hace menos calor (sobre todo, llueve más). Si se sigue subiendo, vuelven a empeorar.



> **Recuadro. El filtro de paso bajo.**
>
> El segundo mapa está suavizado con un filtro. Cuando una imagen se ve muy pixelada, porque las cuadrículas son grandes, puede aplicarse este tipo de operación espacial. En rigor, nuestro mapa no es un ráster, sino una malla vectorial, pero como es una cuadrícula regular podemos tratarlo como si lo fuera. Imaginemos una cuadrícula con valores numéricos dispares (3, 9, 8, 1, 3, 10, 9, 1, 7, 8, 6, 2…). En una situación así, al cerebro le cuesta identificar patrones, tanto si ve números como si ve colores. Un **filtro de paso bajo** consiste en pasar sobre la imagen una ventana móvil de, como mínimo, 3 × 3 píxeles y asignar al píxel central un valor calculado a partir de los de la ventana, por ejemplo su promedio. Después, la ventana se desplaza un píxel a la derecha y se repite la operación con el nuevo píxel central, siempre a partir de los valores de la imagen original. El resultado es un suavizado visual. Hay que tener mucho cuidado si se quiere trabajar cuantitativamente con los datos suavizados, porque el filtro modifica los datos. Pero visualmente ayuda a identificar patrones.
>
> El filtro es una operación de vecindad: calcula el valor de cada celda a partir de las que la rodean. Lo que obtenemos depende de qué hagamos con ellas. Si las promediamos, suavizamos el mapa. Si las comparamos, medimos cuánto cambia la variable de un lugar a otro. Eso exige al menos dos lugares, como la pendiente exige al menos dos alturas.



![Sierra_nevada_lowpass](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/heads/main/imagenes/shannon_Snevada_250_lowpass.png)



Si representamos en una gráfica la diversidad frente a la altitud, la primera hipótesis era una recta descendente: a más altitud, menos diversidad. Lo que muestra el mapa es otra forma. Al subir, la diversidad aumenta al principio, alcanza un máximo y luego disminuye (ver siguiente figura). Este patrón unimodal está bien documentado en muchas montañas. Además de la explicación climática, se han propuesto otras causas, como el efecto del dominio medio, la influencia humana en las zonas bajas o un esfuerzo de muestreo mayor a altitudes intermedias. En nuestro caso, parte del patrón podría deberse al muestreo, en línea con lo que advirtió la IA.

El proceso seguido muestra la potencia del razonamiento construido. Hemos partido de la diversidad como un concepto abstracto y hemos llegado a interpretar cómo cambia en un paisaje que la mayoría del alumnado no conocía. Este razonamiento vale para cualquier ecosistema, porque el concepto de diversidad es universal y porque los factores que explican sus cambios también lo son.



![hipotesis2](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/heads/main/imagenes/hipotesis2.jpeg)



### 4.2 Proyectando el patrón encontrado en otras regiones

¿Cómo sería este patrón en una montaña situada al norte de Sierra Nevada? ¿Y en una situada al sur?


### 4.3 Proyectando el patrón encontrado a otras condiciones climáticas


¿Qué pasaría si, por alguna razón misteriosa, cambiara el clima? ¿Cómo afectaría eso al patrón observado?



### 4.4 Identificación de patrones espaciales de la diversidad en Andalucía


También podemos generar un mapa parecido de toda Andalucía. Al utilizar millones de puntos de GBIF, se tardan varias horas en ejecutar el script anterior. Así que no lo haremos en clase. [Aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/heads/main/geoinfo/biodiv_250_andalucia.zip) puedes descargar un mapa del índice de Shannon de todas las cuadrículas de 250m de Andalucía. Dicho mapa tiene el siguiente aspecto:

![Shannon_250_andalucia](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/heads/main/imagenes/shannon_andalucia_250.png)

¿Qué patrones espaciales podemos identificar en la imagen anterior? ¿A qué pueden deberse esos patrones?



Si hacemos un poco de zoom en el sureste de Andalucía, observamos algo así:

![Shannon_250_sureste](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/heads/main/imagenes/shannon_sureste_250_label.png)

¿A qué se debe el patrón observado en la diversidad?



### 4.5 Identificación de patrones espaciales de diversidad a escala global

¿Podemos ver patrones de diversidad a escala mayor que la analizada anteriormente?

En [esta](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/heads/main/geoinfo/zonas_gradiente_latitudinal.zip) capa vectorial se muestran varias zonas localizadas en la parte occidental del continente americano. Desde Alaska hasta casi el Ecuador. En cada una de esas zonas se ha generado un mapa de diversidad parecido al que hemos creado para Sierra Nevada. La diferencia es que se ha calculado el promedio de la diversidad de todas las cuadrículas de 250m de cada zona. Eso explica por qué cada polígono tiene un único valor del índice Shannon. Descarga la capa y representála en un SIG. Puedes ponerle de fondo una imagen de satélite usando un plugin llamado *quickmapservices*. El resultado debería de ser parecido a esta imagen:

![gradiente_lat](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/heads/main/imagenes/gradiente_latitud.png)

¿Se puede identificar algún patrón espacial? En caso afirmativo, ¿a qué se debe? ¿en qué se parece este patrón a alguno de los observados anteriormente?



Humboldt y otros ya dedujeron que lo que pasa en una montaña l subir se parece a lo que ocurre cuando nos desplazamos desde el ecuador a los polos

+ Además del patrón espacial que hemos visto, detengámonos un poco en cómo hemos calculado estos valores. Los recuadros que veis contienen un único valor de diversidad. Este valor se obtiene promediando la diversidad de todas las cuadrículas de 250m2 que hay en esa zona. Pero, ¿Qué pasaría si consideráramos ese área grande como una cuadrícula?

  

## 5. Relación entre la diversidad y la escala espacial

### 5.1 Comparando la diversidad a 250 m con la diversidad de los espacios protegidos de Andalucía

+ Ponemos un ejemplo de esto. Varias cuadrículas pequeñas con su valor de diversidad y con dibujos mostrando el número de individuos de cada especie que hay en ellos. O igual se puede hacer con la riqueza que a efectos prácticos es igual. Calculamos el valor promedio de especies (o de diversidad) y luego calculamos la riqueza de toda la zona. ¿no es lo mismo?
+ Veamos lo anterior en un caso real, calculando la diversidad. Calcular la diversidad de los espacios protegidos de Andalucía y comparar los resultados con los de la malla de 250m





![Shannon_250_andalucia](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/heads/main/imagenes/shannon_andalucia_250.png)

![Shannon_natura](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/heads/main/imagenes/shannon_natura.png)



¿En qué se diferencian estas imágenes? ¿Han cambiado los patrones espaciales? ¿Qué quiere decir esto?



¿Qué diferencias observamos entre ambos mapas?

Podemos comparar la diversidad promedio de las comunidades de cada espacio protegido con el índice de Shannon que recibe dicho espacio si lo calculamos a escala de paisaje. Los resultados se pueden ver en la siguiente tabla:

![tabla_diversidades](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/heads/main/imagenes/tabla_diversidades.jpg)

¿¿¿¿ Qué está pasando aquí ???

Observamos cómo los espacios protegidos que tienen valores altos de diversidad a escala de paisaje (shannon calculado con el límite del espacio protegido), tienen valores promedios bajos de diversidad a escala de 250 m. Y viceversa. ¿Qué clase de brujería es esta?




### 5.2 La diversidad es una variable cuyo significado cambia con la escala


Quizás esta presentación nos ayude a entender un poco esto:



<iframe src="https://prezi.com/p/embed/hlzq3rFR88R4Vs84CVly/" id="iframe_container" frameborder="0" webkitallowfullscreen="" mozallowfullscreen="" allowfullscreen="" allow="autoplay; fullscreen" height="415" width="738"></iframe>

+ Explicitar la diversidad gamma. Es diferente. Depende sobre todo de la heterogeneidad espacial 
+ Distinguirla de la diversidad alfa.
+ Las diferencias que observamos entre la alfa y la gamma nos hacen pensar que dentro del territorio hay otro fenómeno que no hemos estudiado. ...






## 6. Explicando cómo cambia la diversidad local en el territorio
+ vemos el final del panel 4 de la infografía
+ aunque todas las celdas tienen valores de diversidad local parecida, observamos que la diversidad a escala de paisaje cambia entre las dos subregiones. ¿qué está pasando dentro?
+ en la izquierda hay menos especies y por tanto la diversidad rgional es mas baja. 
+ en la derecha ocurre lo contrario. aunque en cada celda la diversidad sea parecida, las hay más especies y más diversidad a escala regional
+ Lo que explica esto internamente es el reemplazo de especies
+ las esepecies se van reemplazando. en la parte de la izquierda hay menos especies y por tanto la diversidad regional es más baja. Hay menos ree
+ Definición de diversidad beta
+ Relación con las otras dos

### 6.1 Cómo generar un mapa de diversidad beta
+ Retomamos la idea de las ventanas móviles. 


## 7. Generalización de lo que hemos observado con la diversidad
+ Tipos de variables espaciales. aditivas y no aditivas.
+ Tengo dudas de si hablar de interpolación
+ Pregunta: ¿hay otras variables que tengan comportamientos parecidos?

## 8. Los problemas del conjunto de datos de GBIF


****

[Aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/archive/refs/tags/2026_2027.zip) puedes descargar un archivo .zip que contiene este guión en formato html y todo el material que incluye.

****
Haz click [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/releases) para ver cómo ha cambiado este guión en los distintos cursos académicos.

---

[Aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/blob/2026_2027/notas_imparticion_P_shannon_SIG_II_Geoforest.md) puedes ver las notas que tomó el profesor una vez que se impartió la clase.

****
 <p xmlns:cc="http://creativecommons.org/ns#" >El contenido de este repositorio se puede utilizar bajo la siguiente licencia:  <a  href="https://creativecommons.org/licenses/by-nc-sa/4.0/?ref=chooser-v1"  target="_blank" rel="license noopener noreferrer"  style="display:inline-block;">CC BY-NC-SA 4.0<img  style="height:22px!important;margin-left:3px;vertical-align:text-bottom;"   src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1"  alt=""><img  style="height:22px!important;margin-left:3px;vertical-align:text-bottom;"   src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1"  alt=""><img  style="height:22px!important;margin-left:3px;vertical-align:text-bottom;"   src="https://mirrors.creativecommons.org/presskit/icons/nc.svg?ref=chooser-v1"  alt=""><img  style="height:22px!important;margin-left:3px;vertical-align:text-bottom;"   src="https://mirrors.creativecommons.org/presskit/icons/sa.svg?ref=chooser-v1"  alt=""></a></p> 

<p>Esta licencia no aplica a enlaces a artículos, libros o imágenes no originales. Estos productos tienen su licencia correspondiente.</p>

