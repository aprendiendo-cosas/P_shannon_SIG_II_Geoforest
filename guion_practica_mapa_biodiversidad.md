# Cuantificación y representación espacial de la diversidad biológica


> + **_Tipo de material_**: <span style="display: inline-block; font-size: 12px; color: white; background-color: #029BF9; border-radius: 5px; padding: 5px; font-weight: bold;"> Teoría</span> <span style="display: inline-block; font-size: 12px; color: white; background-color: #4caf50; border-radius: 5px; padding: 5px; font-weight: bold;"> Prácticas</span> 
> + **_Versión_**: 2026-2027 
> + **_Asignatura_** : SIG II (Máster GEOFOREST). 
> + **_Autor_**: Curro Bonet-García (fjbonet@uco.es)
> + **_Duración_**: 7 horas.

##### ![portada](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/portada.jpg)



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

En cuanto a la dimensión instrumental, trabajaremos con R, pero R no será el núcleo de la sesión. El script que se usa es sencillo y se entiende con facilidad. Manejar R es fundamental, pero no es el objetivo de esta sesión. 





## 2. La teoría: El concepto de diversidad biológica

Para maximizar el aprendizaje en esta sesión es importante que tengamos claro en qué consiste la diversidad biológica. La diversidad es un atributo de las comunidades ecológicas. En esta sección analizaremos también cuáles son las variables que explican los cambios de diversidad que observamos en el territorio.

Usaremos la siguiente presentación para explicar estos conceptos y para generar un punto de partida común entre todos los estudiantes.

<iframe src="https://prezi.com/p/embed/eqpamiFSqaEAshSvUFAg/" id="iframe_container" frameborder="0" webkitallowfullscreen="" mozallowfullscreen="" allowfullscreen="" allow="autoplay; fullscreen" height="415" width="560"></iframe>

Esta presentación se puede descargar [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/tags/2026_2027/presentacion/0_introduccion_diversidad.exe.zip) para Windows, [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/tags/2026_2027/presentacion/0_introduccion_diversidad.zip) para Mac y [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/tags/2026_2027/presentacion/0_introduccion_diversidad.pdf) en formato pdf. 

Una **comunidad ecológica** es el conjunto de poblaciones de distintas especies que coexisten en un espacio y un tiempo determinados e interactúan entre sí. Es una definición sencilla y muy conocida. Pero los conceptos tan sencillos tienen lagunas, porque en ellos cabe casi todo. Además, son tan teóricos que cuesta aterrizarlos en el territorio. Para quien se ha formado en gestión forestal, por ejemplo, la idea de comunidad parece muy alejada de conceptos como la ordenación de montes o el cantón. En realidad están conectados, aunque la relación no sea evidente. Incorporar la componente espacial ayuda a verla.

Imaginemos un territorio cualquiera. En ese territorio no hay una delimitación explícita de dónde empieza y dónde acaba una comunidad. Como mucho, estaríamos dispuestos a admitir que el sistema acuático (el lago) es una comunidad distinta del sistema terrestre que lo rodea. Pero podríamos trazar otras divisiones, más finas o más gruesas. La decisión es arbitraria. **Arbitrario** quiere decir aquí que depende del criterio de quien decide, no que se decida sin criterio. La diferencia es importante: sin criterio, la decisión es simplemente caprichosa. Siempre que trabajemos con este tipo de conceptos tendremos que definir un criterio, que dependerá de las necesidades del trabajo, de la escala de la información disponible o de las limitaciones de cálculo, entre otras cosas. Y ese criterio debe quedar siempre anotado, para poder contárselo a otros.

Esto es especialmente importante porque la idea de comunidad cambia con la escala. Para la astrobiología, el planeta Tierra entero es la única comunidad ecológica conocida. Aquí estamos estirando mucho el concepto. Un organismo que vive en Alaska y otro que vive en Tierra del Fuego cumplen la definición por los pelos: las interacciones directas entre ellos son prácticamente inexistentes. Nadie estudia el planeta como una comunidad, pero el ejemplo ayuda a conectar el concepto teórico con la componente espacial. En el extremo opuesto, el conjunto de microorganismos que vive en el rumen de un herbívoro también es una comunidad ecológica. El concepto de comunidad, tan bien definido en los libros de texto, tiene límites muy porosos. Eso no significa que sea falso.

Las comunidades no existen en el sentido de que no nos las encontramos en el campo. Nadie entra en un monte y piensa «aquí empieza una comunidad», igual que nadie ve un ecosistema. En el territorio vemos individuos: árboles, plantas, animales. No vemos el resto de niveles jerárquicos, pero existen. El sistema global es un conjunto de subsistemas encajados unos dentro de otros, como muñecas rusas. Ser conscientes de esto evita errores muy grandes, como creer que deforestar un trozo de selva no tiene importancia porque todavía queda mucha. Muchos de los problemas que generamos se deben a no entender que los subsistemas cercanos están conectados en un nivel superior. La fragmentación del territorio es un ejemplo clásico: surge de no comprender que los distintos fragmentos están ensamblados en una unidad mayor.

En el trabajo profesional, y en un trabajo fin de máster, la escala de la comunidad será casi siempre la de un bosque, un monte público o un espacio protegido, y raramente la de un continente o el planeta. En cualquier caso, hay que saber qué criterios se han usado para delimitarla. A efectos prácticos, el concepto de comunidad es muy parecido al de ecosistema.

Para caracterizar las comunidades usamos descriptores o atributos. Caracterizar no es lo mismo que definir. Los atributos sirven para distinguir una comunidad de otra. Un ser humano puede definirse como un organismo bípedo del orden de los primates, del género *Homo*, con el telencéfalo muy desarrollado. Pero esa definición no permite distinguir a unas personas de otras. Para eso usamos otros atributos. La altura es uno de ellos y permite separarnos en grupos grandes. El nombre es otro, y también lo son el color de los ojos, la longitud del fémur o la del pelo. Con las comunidades pasa lo mismo: inventamos atributos para caracterizarlas. Y hay tantos como científicos dedicados a estudiarlas, porque lo que hacemos en realidad es inventar cómo describir la naturaleza.

Esta idea de inventar la naturaleza da título a un libro muy recomendable sobre Alexander von Humboldt (Recomendación. Andrea Wulf, *La invención de la naturaleza*). Humboldt fue un expedicionario prusiano que viajó por América entre 1799 y 1804 para conocer el mundo y que inventó conceptos para describir lo que veía. Es uno de los primeros ecólogos y de los más relevantes.

En el caso de las comunidades, los descriptores están bastante estandarizados. Hay distintas formas de medirlos, pero son casi siempre los mismos, porque la comunidad es un concepto nuclear de la ecología: casi ningún ecólogo niega que existan. El más evidente es la **riqueza de especies**, el número de especies que hay en la comunidad. Ahora bien, ¿es la riqueza un buen descriptor? Consideremos dos comunidades con cuatro especies cada una. Según la riqueza son iguales, pero a simple vista no lo son, porque la abundancia relativa de cada especie es distinta. Usar solo la riqueza es como distinguir a las personas solo por su altura: separa algunos grupos, pero no permite distinguir individuos. La riqueza es importante, pero le falta algo. La siguiente figura muestra esta idea.

![riqueza_especies](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/riqueza_especies.jpeg)

Lo que le falta es la abundancia relativa. La **abundancia relativa** de una especie es el número de individuos de esa especie dividido entre el número total de individuos de todas las especies de la comunidad. El concepto que reúne la riqueza y la abundancia relativa es la **diversidad**: alude a cuántas especies tiene una comunidad o un ecosistema y a la abundancia relativa de cada una de ellas. Es uno de los conceptos más importantes de la ecología y uno de los que tiene una conexión más profunda con el funcionamiento de los sistemas ecológicos.

Tres comunidades con el mismo número de especies pero distintas abundancias relativas lo ilustran bien. Las tres son iguales en riqueza, pero diferentes en diversidad. En la primera la diversidad es muy alta, porque las abundancias relativas son muy parecidas. Hacia la tercera la diversidad baja, porque las abundancias están muy polarizadas. La diversidad se ha definido de forma que es mayor cuanto mayor es el número de especies y cuanto más parecidas son sus abundancias relativas. Ver siguiente figura.

![equitatividad](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/equitatividad.jpeg)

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



Con estos factores podemos interpretar los patrones de cambio de la diversidad que se observan en los mapas. Un primer ejemplo es un mapa de riqueza de aves paseriformes. Lo primero que se aprecia es que hay más especies en el ecuador que en el resto del territorio. El mapa no muestra abundancias, sino solo riqueza: no permite decir que en el norte haya mucha abundancia de una sola especie, sino que hay mucho territorio con pocas especies.

Ese mismo mapa sugiere otro patrón: parece haber más diversidad en el sur que en el norte. En realidad lo que hay es un gradiente: tanto si nos alejamos del ecuador hacia el norte como hacia el sur, las condiciones ambientales se hacen más duras y la diversidad baja. La asimetría aparente se debe a que hay mucha más tierra emergida en el hemisferio norte, con toda Norteamérica y toda Asia, que en el sur, donde solo hay una parte de África y otra de Sudamérica, que además se estrecha hacia el sur. Cada fragmento de tierra emergida tiene una riqueza parecida a la de otro situado a la misma latitud en el hemisferio opuesto.

Hay muchos mapas que muestran la distribución de la riqueza o de la diversidad, y todos repiten el mismo patrón. En Norteamérica, la riqueza de especies de invertebrados del suelo es muy baja en el norte y mucho más alta en el sur. La diversidad de plantas en los ecosistemas forestales es enorme en los trópicos (la Amazonía, la cuenca del Congo e Indonesia) comparada con la del resto de bosques del planeta. En todos los casos, la riqueza y la diversidad bajan conforme nos alejamos del ecuador. La explicación coincide con los factores vistos. Las condiciones ambientales son más benignas en el cinturón tropical. Además, son zonas que han mantenido condiciones relativamente benignas durante largos periodos, aunque también han experimentado cambios climáticos importantes, como los de las glaciaciones del Pleistoceno. Son, o eran, lugares poco perturbados, y por eso almacenan mucha diversidad. Hay, por otra parte, otras hipótesis que contribuyen a explicar el gradiente latitudinal, como la mayor energía disponible, la mayor superficie de las zonas tropicales o sus tasas de diversificación.

Queda por ver cómo se calcula la diversidad, que es lo que necesitamos para hacer un mapa. Hay muchas formas de hacerlo, porque la diversidad es un concepto muy estudiado. Usaremos una expresión matemática muy aceptada, el **índice de Shannon**. Debe su nombre a Claude Shannon, un inventor revolucionario que trabajó en una empresa de telecomunicaciones de Estados Unidos y que está en el origen de buena parte de la tecnología actual. Sus trabajos sentaron las bases teóricas de la compresión de datos, que hoy usamos constantemente para comprimir imágenes y archivos. Estudió cómo transferir información de un lugar a otro reduciendo el volumen de datos que se transmite, y para ello tuvo que desarrollar expresiones matemáticas que indicaran cuán diversa es una fuente de datos. Una de ellas es la que usamos para medir la diversidad (Referencia: podcast *Kaizen*, episodio dedicado a la biografía de Claude Shannon).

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

Acordamos con la IA (gemini en este caso) compartir con ella los resultados obtenidos para contrastar si nuestra decisión es adecuada o no. [Aquí](https://share.gemini.google/ym940Wq1H17p) está disponible la conversación que mantuve con la IA sobre esto. Si la lees, verás cómo sugiere posibles errores y sesgos de nuestros resultados. Sería interesante analizar estas sugerencias. Volveremos a esto en la última sección del guión.



### 3.1 Una propuesta para generar un mapa de diversidad usando información de GBIF

#### 3.1.2 El cálculo con tablas: el primer flujo de trabajo como andamio

Para cuantificar la diversidad biológica se pueden utilizar muchos índices. En nuestro caso usaremos el denominado índice de Shannon-Wiever, que es uno de los más robustos y comunmente utilizados. Para su cálculo se necesita la siguiente información:

+ Delimitación espacial de la comunidad para la que queremos calcular el índice de diversidad.
+ Listado de especies existente en esa comunidad.
+ Abundancia de cada especie en dicha comunidad.

La siguiente presentación muestra de forma muy sencilla en qué consiste este método.



<iframe src="https://prezi.com/p/embed/jLHzHdM6BpTgCUa4WaUt/" id="iframe_container" frameborder="0" webkitallowfullscreen="" mozallowfullscreen="" allowfullscreen="" allow="autoplay; fullscreen" height="415" width="738"></iframe>

Esta presentación se puede descargar [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/tags/2026_2027/presentacion/1_mapa_diversidad.exe.zip) para Windows, [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/tags/2026_2027/presentacion/1_mapa_diversidad.zip) para Mac y [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/tags/2026_2027/presentacion/1_mapa_diversidad.pdf) en formato pdf. 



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



Volvamos a los datos de diversidad. Supongamos que los hemos guardado en una tabla que representa una entidad algo más abstracta que una persona: el número de individuos por especie y por comunidad. Cada fila se caracteriza por la comunidad en la que se tomaron los datos, la especie observada y el número de individuos de esa especie en esa comunidad.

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

En su momento accedí al portal de GBIF y descargué toda la información de presencia de especies en Sierra Nevada. Esto nos dará una idea bastante aproximada de cómo se distribuye la diversidad en esta zona. En nuestro caso, GBIF aporta una enorme cantidad de registros de presencia de especies en Sierra Nevada. Durante la práctica visitamos el portal de GBIF y simulamos la descarga. Como este proceso puede tardar unas horas, utilizamos datos que fueron descargados anteriormente por el profesor. Dichos datos de presencia de especies tienen el siguiente "aspecto" cuando son visualizados en QGIS. [Aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/tags/2026_2027/geoinfo/csv_gbif_sierra_nevada.zip) puedes descargar la capa con los datos de presencia de especies de Sierra Nevada. Como ves más abajo, son unos cuantos miles de puntos...

![puntos](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/puntos.png)



##### 3.1.3.2 Los datos de presencia de GBIF

Además de los datos de presencia, el esquema inicial necesitaba la distribución de las comunidades ecológicas. Usaremos como delimitación de la comunidad una cuadrícula de 250 m de lado. Es una delimitación arbitraria, en el sentido que vimos: responde a un criterio, y se ha comprobado que funciona relativamente bien. Con ese tamaño, la mayoría de las cuadrículas contienen muchos puntos de presencia, y las que no tienen ninguno son minoría. La nube de puntos de Sierra Nevada tiene unos 700 000 registros para un territorio de unos 2000 km², que no llega a 100 km de un extremo a otro. Es un volumen de datos considerable.

Aunque los datos de GBIF no indican la comunidad de cada registro, esa información está implícita. Como cada punto está georreferenciado, si sabemos dónde está cada comunidad podemos saber, mediante una operación espacial sencilla, en qué comunidad cae cada punto. Basta con pedir a un SIG que asigne a cada punto el identificador de la cuadrícula en la que se encuentra. Ocurre lo mismo con una dirección postal: quien da su código postal no necesita indicar el municipio, porque ya está contenido en él.

En el ejercicio de evaluación se pedirá generar el mismo mapa con otra delimitación de la comunidad, menos arbitraria que una malla regular. Un mapa de vegetación o de usos del suelo delimita parcelas que, a ojos de quien fotointerpreta, tienen características similares. Eso es, en el fondo, lo que hicimos al dibujar a mano las comunidades del territorio imaginario. Esas parcelas pueden servir como sustitutas de las comunidades ecológicas. De nuevo, no es exacto (nadie encuentra en el campo un cartel que diga «sale usted de una comunidad y entra en otra»), pero sirve.

En la siguiente figura puedes ver la distribución de presencias de especies en unas cuantas comunidades.

![puntos_comunidades](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/grid.png)



##### 3.1.3.3 El flujo de trabajo en R

Con los datos de GBIF y la cuadrícula de 250 m tenemos los dos elementos clave. El flujo de trabajo operativo que los combina está representado en el diagrama que ves a continuación (Puedes descargar el flujo de trabajo [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/tags/2026_2027/presentacion/sierra_nevada_shannon_R.drawio.zip). Se abre con [esta](https://www.diagrams.net/) aplicación).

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

A continuación tienes las líneas de código en R. También puedes descargarlo [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/tags/2026_2027/geoinfo/shannon_sierra_nevada.R.zip).:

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



![esquema_hipotesis_1](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/hipotesis1.jpeg)



> **Recuadro. Cómo representar el mapa en QGIS.**
>
> Para ver patrones, el mapa tiene que estar coloreado según el valor del índice. En QGIS se usa la simbología graduada sobre el campo H, que contiene el índice de Shannon. No debe usarse la categorizada, porque intentaría asignar un color distinto a cada valor del campo, y como hay muchísimos valores distintos (con muchos decimales), harían falta infinitos colores. Conviene configurar el símbolo con el contorno transparente y elegir una rampa de color, por ejemplo la espectral.
>
> Queda decidir cómo se definen las clases. Para entenderlo hace falta el concepto de histograma. Un **histograma** es una representación que indica cuántos elementos hay de cada tipo. En el eje X se sitúan los valores del campo H, que van de 0 a 10 aproximadamente, y en el eje Y el número de cuadrículas que tienen cada valor. En este caso hay muchas cuadrículas con valores cercanos a 0 y, después, una especie de campana de Gauss. El histograma representa los datos en bruto. Para pintar el mapa hay que decidir dónde cortar el histograma: cuántas cuadrículas irán de amarillo, cuántas de verde, etc. Cada método de clasificación es una forma distinta de dividirlo.
>
> El más sencillo es el intervalo fijo: todos los intervalos tienen la misma anchura en unidades de la variable. Con un tamaño de intervalo de 1 hay una clase de 0 a 1, otra de 1 a 2, otra de 2 a 3, y así sucesivamente. Esta representación es inadecuada aquí, porque donde se concentran casi todos los valores solo hay dos clases, y el mapa sale casi todo naranja y rojo. El intervalo igual divide el rango de valores en clases de la misma anchura y tampoco sirve, porque da una representación parecida. Lo que necesitamos es que haya más intervalos donde hay más densidad de valores. Eso se consigue con el conteo igual (cuantiles), que asigna a cada clase el mismo número de cuadrículas, o con las rupturas naturales (Jenks), que buscan los cortes que minimizan la variación dentro de cada clase. Ambos aumentan la densidad de intervalos donde hay más cuadrículas, y el mapa muestra más colores y más patrones. En este caso, los cuantiles parecen funcionar todavía mejor. Los datos numéricos son los mismos en todos los casos: cada cuadrícula conserva su valor de diversidad. Lo que cambia es lo que ayuda a ver la representación.



![Sierra_nevada](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/shannon_Snevada_250.png)

La imagen inferior muestra la misma información pero con un "filtro de paso bajo"

El mapa suavizado permite matizar el patrón altitudinal. Es cierto que la diversidad baja al subir. Pero si se desciende un poco más por la montaña, la diversidad vuelve a bajar. Lo que ocurre en realidad es que la diversidad es baja en la parte inferior, sube y luego vuelve a bajar. El patrón se repite en varias laderas, salvo donde hay cultivos. En el mapa aparece también el límite del Parque Nacional de Sierra Nevada.

¿Por qué baja la diversidad al subir? Porque con la altitud las condiciones se hacen más duras: hace más frío y las condiciones son más extremas. ¿En qué otras condiciones es más duro el medio? Con calor extremo y con sequía. La actividad humana también influye, pero la dejamos de lado para no enturbiar el argumento. Para entenderlo conviene ver cómo cambian la temperatura y la precipitación a lo largo de una montaña (ver siguiente figura). En la parte alta hay un clima alpino y, en las zonas medias, un clima apto para el bosque. En la parte más baja, sobre todo en un territorio tan meridional dentro de Europa, el clima es muy seco, semiárido. Al subir, las condiciones mejoran, porque llueve más y hace menos calor (sobre todo, llueve más). Si se sigue subiendo, vuelven a empeorar.



> **Recuadro. El filtro de paso bajo.**
>
> El segundo mapa está suavizado con un filtro. Cuando una imagen se ve muy pixelada, porque las cuadrículas son grandes, puede aplicarse este tipo de operación espacial. En rigor, nuestro mapa no es un ráster, sino una malla vectorial, pero como es una cuadrícula regular podemos tratarlo como si lo fuera. Imaginemos una cuadrícula con valores numéricos dispares (3, 9, 8, 1, 3, 10, 9, 1, 7, 8, 6, 2…). En una situación así, al cerebro le cuesta identificar patrones, tanto si ve números como si ve colores. Un **filtro de paso bajo** consiste en pasar sobre la imagen una ventana móvil de, como mínimo, 3 × 3 píxeles y asignar al píxel central un valor calculado a partir de los de la ventana, por ejemplo su promedio. Después, la ventana se desplaza un píxel a la derecha y se repite la operación con el nuevo píxel central, siempre a partir de los valores de la imagen original. El resultado es un suavizado visual. Hay que tener mucho cuidado si se quiere trabajar cuantitativamente con los datos suavizados, porque el filtro modifica los datos. Pero visualmente ayuda a identificar patrones.
>
> El filtro es una operación de vecindad: calcula el valor de cada celda a partir de las que la rodean. Lo que obtenemos depende de qué hagamos con ellas. Si las promediamos, suavizamos el mapa. Si las comparamos, medimos cuánto cambia la variable de un lugar a otro. Eso exige al menos dos lugares, como la pendiente exige al menos dos alturas.



![Sierra_nevada_lowpass](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/shannon_Snevada_250_lowpass.png)



Si representamos en una gráfica la diversidad frente a la altitud, la primera hipótesis era una recta descendente: a más altitud, menos diversidad. Lo que muestra el mapa es otra forma. Al subir, la diversidad aumenta al principio, alcanza un máximo y luego disminuye (ver siguiente figura). Este patrón unimodal está bien documentado en muchas montañas. Además de la explicación climática, se han propuesto otras causas, como el efecto del dominio medio, la influencia humana en las zonas bajas o un esfuerzo de muestreo mayor a altitudes intermedias. En nuestro caso, parte del patrón podría deberse al muestreo, en línea con lo que advirtió la IA.

El proceso seguido muestra la potencia del razonamiento construido. Hemos partido de la diversidad como un concepto abstracto y hemos llegado a interpretar cómo cambia en un paisaje que la mayoría del alumnado no conocía. Este razonamiento vale para cualquier ecosistema, porque el concepto de diversidad es universal y porque los factores que explican sus cambios también lo son.



![hipotesis2](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/hipotesis2.jpeg)



### 4.2 Proyectando el patrón encontrado en otras regiones

Antes de transferir el patrón conviene formular bien la ley que lo explica. La ley no dice que a más altitud haya menos diversidad. La altitud es solo la manifestación geográfica de unas condiciones ambientales concretas. La formulación correcta es otra: en general, y con excepciones, cuanto más desfavorables son las condiciones para la vida, menos diversidad hay. Es una tendencia muy documentada, en situaciones muy distintas, desde el laboratorio hasta el campo, de modo que podemos proyectarla a territorios que no hemos estudiado.

Pensemos en el Atlas, en Marruecos. Es una montaña de altitud parecida a Sierra Nevada, algo más alta, también orientada de este a oeste, pero situada unos 500 km más al sur. ¿Cómo sería en ella la curva de la diversidad frente a la altitud? Tendría la misma forma, pero desplazada hacia altitudes mayores. A una misma altitud hay menos diversidad en el Atlas que en Sierra Nevada. Allí donde Sierra Nevada alcanza su máximo, en la franja forestal, el Atlas está todavía en un matorral árido o semiárido. Dicho de otra forma, en el Atlas la diversidad máxima aparece a más altitud. Ver siguiente figura.

![otraszonas](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/otraszonas.jpeg)

Es fácil confundir esta gráfica con el perfil de la montaña. No lo es. En el eje X está la altitud y en el eje Y el índice de Shannon, de modo que la «joroba» de la curva no representa ninguna cumbre. Lo que representa es la franja de altitudes en la que las condiciones son más favorables para la vida.

La curva del Atlas no sería solo la de Sierra Nevada desplazada. Al irnos hacia el sur, las condiciones en el punto de diversidad máxima son también menos favorables que más al norte, de modo que lo más probable es que ese máximo sea más bajo. Incluso puede ocurrir que, en una montaña muy meridional, la altitud a la que se daría el máximo quede por encima de la propia cumbre. En una montaña situada más al norte, como los Pirineos o los Alpes, ocurriría lo contrario: la curva se desplazaría hacia altitudes menores y su máximo sería más alto, porque probablemente un bosque pirenaico es más diverso que uno de Sierra Nevada a escala local, porque el clima templado es menos limitante que el mediterráneo. Esto no dice nada de la diversidad de cada cordillera en su conjunto, que depende también de otros factores, como veremos en el apartado 5.

El ejercicio puede llevarse a una montaña tropical, como el Kilimanjaro o los tepuyes de Sudamérica, que son montañas muy verticales. Allí cabría esperar una diversidad muy alta a casi cualquier altitud, que aumentaría algo al subir y caería bruscamente solo en las cotas más altas, donde están los glaciares. Es una hipótesis construida sobre la marcha, sin comprobar. De hecho, la evidencia disponible apunta a otro patrón: en muchas montañas tropicales la diversidad también alcanza su máximo a altitudes intermedias, o disminuye de forma gradual con la altitud, según el grupo de organismos. Pero muestra lo bien que funciona nuestro cerebro para proyectar una ley sobre patrones espaciales que no hemos visto.

Lo que hemos aprendido no se refiere solo a la diversidad. Hemos tomado una variable no espacializada, el índice de Shannon, la hemos espacializado, hemos identificado patrones y sus causas, y los hemos proyectado a otros territorios. Esta secuencia exige una habilidad cognitiva alta, y sirve para muchas otras variables.

### 4.3 Proyectando el patrón encontrado a otras condiciones climáticas

Ahora proyectaremos el patrón en el dominio del tiempo. Supongamos, como ejercicio, que el clima de Sierra Nevada se vuelve rápidamente más cálido y más seco como consecuencia de la actividad humana. ¿Cómo cambiaría la curva? Se desplazaría hacia altitudes mayores y su máximo bajaría. Se parecería, en definitiva, a la del Atlas. Desplazarse hacia el sur es, con respecto a la diversidad y a muchas otras variables, como quedarse quieto mientras el clima se hace más cálido y seco. Ver siguiente figura

![cambio_clima](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/cambio_clima.png)

A este razonamiento hay que añadir una componente más: la velocidad del cambio. Supongamos que dentro de doscientos años, por el cambio en el clima, en Sierra Nevada «quepa» menos diversidad que ahora. La diversidad que haya entonces no dependerá solo de las nuevas condiciones, sino también de lo rápido que se haya llegado a ellas. Si el cambio es muy brusco, la diversidad final será menor que si es gradual, porque el sistema biológico no tiene tiempo de adaptarse. Es la misma idea que vimos en el apartado 2 al hablar de la estabilidad: cuando las condiciones ambientales cambian rápidamente, la diversidad baja. Expresado con más abstracción, una variable describe una característica del ecosistema que depende de unas condiciones ambientales; si esas condiciones cambian, el sistema acabará en un estado determinado, pero la velocidad a la que cambian también cuenta.

### 4.4 Identificación de patrones espaciales de la diversidad en Andalucía

Cambiemos ahora de escala espacial y pasemos de una montaña a una región. Andalucía tiene unos 9 millones de hectáreas, una extensión parecida a la de Portugal o Austria. Su geografía se organiza en torno a un valle central, el del río Guadalquivir, ocupado en buena medida por cultivos, sobre todo olivar y algodón, con una diversidad biológica baja. El valle está flanqueado por dos cordilleras. Al norte, Sierra Morena, una cordillera muy antigua del plegamiento hercínico, formada sobre todo por rocas metamórficas muy erosionadas que dan un relieve de lomas que casi nunca supera los 1000 m. Al sur, las cordilleras Béticas, mucho más recientes, del plegamiento alpino, que comparten origen con los Pirineos, los Alpes y el Atlas. Sierra Nevada forma parte de ellas; es pequeña en extensión, pero es la montaña más alta de la península ibérica.

![Shannon_250_andalucia](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/shannon_andalucia_250.png)

En este mapa se aprecia con claridad un patrón que en el de Sierra Nevada solo se insinuaba: la diversidad disminuye hacia el este. El sureste árido de Andalucía tiene una diversidad muy baja. La razón es la misma que en la montaña: las condiciones ambientales son mucho más secas. Y lo son porque llueve muy poco. Los sistemas borrascosos que traen la lluvia a la península ibérica proceden del Atlántico, del oeste. Entran por el valle del Guadalquivir, que actúa como un corredor, y descargan al chocar con las montañas que lo flanquean. Las primeras que encuentran son las sierras de Grazalema y de los Alcornocales, entre los lugares donde más llueve de España. Conforme las borrascas avanzan hacia el este, llueve menos. Además, Sierra Nevada, una mole de más de 3000 m, hace de barrera, de modo que al este de ella la precipitación es muy baja. Hay otros factores, como la geología de la zona, con paisajes de *badlands* formados sobre sedimentos marinos levantados. Pero la causa principal es la escasez de lluvia: si lloviera mucho, esos *badlands* estarían cubiertos de bosque. En la siguiente imagen se muestra mejor esta idea



![shannon_sureste_250_label](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/shannon_sureste_250_label.png)



Con una sola variable, la diversidad, y sin haber cuantificado nada, tenemos una historia bastante clara de lo que ocurre en este territorio. Podríamos, además, comprobar numéricamente si lo que vemos tiene sentido espacial, por ejemplo con un test estadístico. No lo haremos aquí, pero sería necesario en un trabajo profesional.

Conviene precisar qué diversidad estamos viendo. Es la diversidad a escala de cuadrícula de 250 m, a la que a partir de ahora llamaremos **diversidad local**. El tamaño de la cuadrícula es una decisión arbitraria, en el sentido que vimos al hablar de las comunidades ecológicas: responde a un criterio. Es necesario delimitar una superficie porque la diversidad no se mide en un punto. La temperatura sí: basta con colocar un termómetro en un lugar. La diversidad, en cambio, solo tiene sentido en un conjunto de entidades. Ocurre lo mismo con la tasa de desempleo: no tiene sentido preguntar a una persona cuál es su tasa de desempleo, porque esa variable solo existe cuando hay varias personas. La pregunta pertinente es, por tanto, qué superficie elegimos. Aquí hemos elegido 250 m, pero podríamos haber usado, por ejemplo, los polígonos de un mapa de vegetación. Con ellos, el patrón de disminución de la diversidad local hacia el este sería muy parecido.

### 4.5 Identificación de patrones espaciales de diversidad a escala global

El mismo razonamiento puede aplicarse a una escala mucho mayor. Con los datos de GBIF y el mismo script de R se calculó el promedio de la diversidad local en varias zonas del oeste del continente americano: Alaska, la Columbia Británica, el Parque Nacional de Mendocino en California, Baja California, Belice, Costa Rica y Medellín. Se observa cómo cambia la diversidad a lo largo de un gradiente latitudinal: es baja en las zonas frías e inhóspitas y alta en las tropicales. [Aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/raw/refs/tags/2026_2027/geoinfo/zonas_gradiente_latitudinal.zip) puedes descargar un shapefile con los datos mostrados a continuación.

![gradiente_lat](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/gradiente_latitud.png)

Este patrón nos parece obvio, y es lo mismo que ocurre en la montaña. Pero no fue obvio para la humanidad hasta hace dos o tres siglos, cuando naturalistas como Alexander von Humboldt se dedicaron a observar estas cosas. Humboldt fue uno de los primeros en poner de manifiesto que subir por una montaña, en cuanto a la diversidad de ambientes que se encuentran, se parece a desplazarse desde el ecuador hacia el norte. La analogía es parcial. Se cumple sobre todo en la temperatura y en la sucesión de pisos de vegetación, pero la estacionalidad, la duración del día, la superficie disponible y la historia evolutiva no son las mismas en una montaña que a lo largo de un gradiente latitudinal. Nuestros datos, con todas sus limitaciones, permiten constatar este patrón espacial.



## 5. Relación entre la diversidad y la escala espacial

Hasta aquí hemos calculado siempre la diversidad a la misma escala, la de la cuadrícula de 250 m, y hemos buscado sus patrones en territorios cada vez más amplios. En este apartado cambiaremos la escala a la que se calcula la propia diversidad. Veremos que el resultado no es el que cabría esperar, y que para entenderlo hace falta un concepto nuevo.

### 5.1 Comparando la diversidad a 250 m con la diversidad de los espacios protegidos de Andalucía

#### 5.1.1 Un experimento con cuadrículas

Partamos de un territorio imaginario dividido en 50 cuadrículas.

![Celdas](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/infografia_shannon_celdas.png)

En cada cuadrícula contamos los individuos de cada especie. Hay 12 especies en total y, para simplificar, 16 individuos en cada cuadrícula; en la naturaleza nunca hay el mismo número de individuos en todas las comunidades. Esta infografía, y las que siguen en este capítulo, se elaboró en dos o tres horas de trabajo con una IA generativa, que también calculó los índices con la misma expresión de Shannon que usamos nosotros. Es un buen ejemplo de cómo la IA puede ayudar a construir material que hace comprensibles conceptos relativamente complejos, también para quien lo elabora.

Lo primero que conviene observar es que los valores del índice de Shannon de las cuadrículas son muy parecidos entre sí (1,39, 1,37, 1,28…). El más bajo es 0,38 y no hay valores extremos. Hemos espacializado la variable y podemos buscar patrones: al norte la diversidad es algo más alta que al sur, con excepciones. De nuevo, el patrón es solo visual, y podríamos comprobar con un test estadístico si las cuadrículas del norte tienen un índice significativamente mayor que las del sur.

Hagamos ahora otra cosa. Calculamos el promedio de la diversidad de las 50 cuadrículas, que es 1,02. Y calculamos también el índice de Shannon del conjunto: reunimos todas las especies de todas las cuadrículas, consideramos que el recuadro grande es una sola comunidad y le aplicamos la misma ecuación. El resultado es mucho mayor que el promedio. El promedio de la diversidad no es lo mismo que la diversidad de toda la zona de estudio.

Dividamos después el territorio en dos subregiones, una izquierda y otra derecha. En la izquierda, el promedio de la diversidad de las cuadrículas es 1,01 y el índice del conjunto, 1,37. En la derecha, el promedio es 1,04, muy parecido al de la izquierda, pero el índice del conjunto es 2,02. La diversidad del conjunto es siempre mayor que el promedio de las cuadrículas. Conviene precisar cuándo se cumple esto. Con el índice de Shannon, la diversidad del conjunto es siempre mayor o igual que el promedio de las cuadrículas, siempre que ese promedio se pondere por el número de individuos de cada una; solo son iguales si todas las cuadrículas tienen exactamente las mismas especies en las mismas proporciones. En el ejemplo, el promedio simple y el ponderado coinciden porque todas las cuadrículas tienen 16 individuos. Con comunidades de distinto tamaño y un promedio sin ponderar, la desigualdad podría no cumplirse. Pero la diferencia entre ambas no es la misma en las dos subregiones: a la izquierda es pequeña y a la derecha el índice del conjunto casi duplica el promedio. Las dos subregiones tienen la misma extensión y el mismo número de cuadrículas, con diversidades locales parecidas. Algo se nos escapa. Cuando ocurre algo así es que falta en nuestro razonamiento algún concepto importante.

Esta idea lleva mucho tiempo escrita en los libros de ecología, pero no es fácil de entender. Hace unos años, una estudiante de segundo curso del grado de Ciencias Ambientales planteó una pregunta sencilla: si se promedia la diversidad de todas las cuadrículas de Sierra Nevada y se compara con el índice calculado como si toda Sierra Nevada fuera una comunidad, ¿se obtiene lo mismo? La respuesta no era evidente, y llegar a entender qué ocurre llevó tiempo y lecturas. El recorrido que sigue reproduce ese camino: primero el misterio y después la solución.


#### 5.1.2 Los espacios protegidos de Andalucía
El misterio toma forma con datos reales. Con el mismo script del apartado 3 se calculó el índice de Shannon tomando como comunidad el límite de cada espacio protegido de Andalucía, en lugar de la cuadrícula de 250 m. Como casi cualquier territorio, Andalucía tiene una red de espacios protegidos, unos grandes y otros pequeños; aquí nos fijamos en los grandes. El resultado puede compararse con el mapa de la diversidad local. A continuación se muestra primero el mapa de diversidad local a 250m y debajo el mismo cálculo aplicado a la red de espacios protegidos.


![Shannon_250_andalucia](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/shannon_andalucia_250.png)

---

![Shannon_natura](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/shannon_natura.png)


Al alternar los dos mapas aparece algo extraño. En el levante, en el Parque Natural de Cabo de Gata (Almería), la diversidad local es muy baja, pero la diversidad del espacio protegido en su conjunto es bastante alta. En Sierra Morena ocurre lo contrario. El Parque Natural de la Sierra de Hornachuelos, al norte de la provincia de Córdoba, tiene una diversidad local muy alta y una diversidad muy baja a escala de espacio protegido. Y no es un caso aislado: la misma situación se repite en los demás parques naturales de Sierra Morena. Otros espacios, como Grazalema y los Alcornocales, tienen una diversidad alta a las dos escalas, y en Sierra Nevada la diversidad del conjunto es también bastante alta.

Al poner los números en una tabla, el contraste es claro (ver siguiente figura). Cabo de Gata tiene uno de los promedios de diversidad local más bajos y una de las diversidades de paisaje más altas. La Sierra de Hornachuelos tiene uno de los promedios de diversidad local más altos y una de las diversidades de paisaje más bajas de la región. Cuando un patrón así es consistente, tiene que haber algo detrás. En el fondo es un metapatrón: estamos aplicando lo que sabemos de la diversidad local a una medida de la misma variable a escala regional, de la que todavía no sabemos nada, ni siquiera si tiene nombre.

![tabla_diversidades](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/tabla_diversidades.jpg)



> **Pregunta del aula.** ¿No será este patrón un artefacto del promedio? Al promediar la diversidad de muchas cuadrículas, unos pocos valores muy altos o muy bajos podrían arrastrar el resultado y suavizar las diferencias.
>
> **Respuesta.** La hipótesis tiene sentido en términos teóricos, y en un trabajo profesional, una tesis o un TFM habría que contrastarla con un análisis estadístico de los datos brutos. Pero en este caso no parece aplicable, porque el patrón de diversidad local coincide con lo que sabemos del territorio. Sierra Morena está ocupada por bosques de encina densos, relativamente bien conservados y bastante diversos, casi continuos. Que sus cuadrículas tengan valores altos no se debe a un artificio matemático, sino a que allí hay mucha diversidad local. Del mismo modo, sabemos que el sureste es semiárido y tiene una diversidad local baja. Esto no significa que baste con el conocimiento experto: habría que descartar la hipótesis con números. Pero ese conocimiento permite orientar dónde buscar la explicación.



### 5.2 La diversidad es una variable cuyo significado cambia con la escala

La explicación del misterio es que la diversidad es una variable cuyo significado cambia con la escala. Cuando aplicamos la misma ecuación a entidades de distinto tamaño, cambia lo que describimos: cambian el proceso ecológico y la estructura del sistema que medimos. Esto no ocurre con todas las variables. No pasa con la temperatura ni con la precipitación, pero sí con la diversidad. Para manejarlo necesitamos dar nombre a cada escala. Encontrar el nombre de algo es muy útil: nuestro cerebro funciona con cajones conectados entre sí, y nombrar un concepto es crear su cajón.

La **diversidad alfa** es la diversidad de una comunidad local; es lo que hasta ahora hemos llamado diversidad local. Mide lo bien imbricada que está la vida en un lugar concreto: cómo de eficaz es el flujo de energía desde los fotones del Sol hasta los descomponedores, a través de las redes tróficas de un bosque, una laguna o una parcela de matorral. Dicho de forma metafórica, la diversidad alfa alude a cómo funciona la máquina local. La **diversidad gamma** es la diversidad calculada a escala de un territorio significativamente grande, del orden de cientos o miles de hectáreas: un monte público, un espacio protegido o un valle. Es la diversidad del conjunto del territorio, y es alta cuando sus comunidades son diversas, cuando son muy distintas entre sí, o ambas cosas. Por eso un territorio con muchos ecosistemas o hábitats distintos tiende a tener una diversidad gamma alta: la heterogeneidad del paisaje se refleja en ella a través de las diferencias entre comunidades. El índice que calculamos para todo el territorio imaginario, y también para cada una de sus dos mitades, es una diversidad gamma, en cada caso a una escala distinta.

Cada una tiene sus propios factores explicativos. La diversidad alfa depende de los factores que vimos en el apartado 2, sobre todo de lo duras que sean las condiciones ambientales: si son muy duras, la diversidad local es baja. Cabe preguntarse si hay alguna variable que actúe a escala regional y no a escala local y que explique la diversidad gamma. La respuesta es sí, y no es la precipitación, que actúa a escala local. Es la **heterogeneidad ambiental**: cuanto más heterogéneo es un territorio, mayor es su diversidad gamma, porque en él funcionan más tipos distintos de «máquinas» locales.

Volvamos a Andalucía. En Sierra Morena los bosques son muy diversos: la máquina local funciona de manera muy eficaz. En Cabo de Gata funciona peor, porque llueve menos y las condiciones son desfavorables, de modo que hay menos diversidad local. Pero Sierra Morena es muy homogénea. A lo largo de sus unos 400 km, desde Aracena (Huelva) hasta Andújar (Jaén), el suelo es muy parecido, la geología también lo es a grandes rasgos, la acidez del suelo es similar, llueve bastante en todas partes (algo menos en el este que en el oeste) y las orientaciones se parecen. Son lomas de encina y alcornoque. En Cabo de Gata, en cambio, hay rocas volcánicas, areniscas procedentes de sedimentos marinos y montañas mucho más abruptas. En las cordilleras Béticas, en general, no hay dos valles iguales: roquedos, bosques y matorrales se alternan. El paisaje es mucho más heterogéneo. Por eso la diversidad local es muy alta en Sierra Morena y muy baja en Cabo de Gata, mientras que a escala de paisaje ocurre lo contrario.

La heterogeneidad puede imaginarse así. Supongamos que de cada punto del territorio sale un vector paralelo al suelo. La heterogeneidad se puede entender como el número de cruces entre esos vectores. En un terreno completamente plano todos son paralelos y no hay ningún cruce; en una montaña abrupta hay muchos. Hay indicadores y algoritmos que permiten cuantificarla. Y es, de nuevo, una variable que no tiene sentido en un punto. Ocurre lo mismo con la pendiente: un punto no tiene pendiente, porque para calcularla hacen falta al menos dos puntos. La heterogeneidad tiene sentido en superficies grandes, que es donde se manifiesta su efecto.

En Sierra Morena el estrés ambiental es parecido en todo el territorio: básicamente, el calor del verano. En Sierra Nevada hay estreses muy variados. En las cumbres, el frío del invierno; en las zonas bajas, el calor y la falta de lluvia en verano. Lo decisivo está en las especies. En Sierra Morena hay muchas especies, pero son las mismas en todas partes: la homogeneidad ambiental hace que se repitan. En las zonas medias de Sierra Nevada hay muchas especies, probablemente menos que en Sierra Morena, y en las cumbres hay muy pocas, pero muy distintas de las de otros lugares. De hecho, muchas de las especies de las cumbres de Sierra Nevada son endémicas: solo viven allí y en ningún otro lugar del planeta.


Veamos qué ocurre al calcular cada diversidad. En Sierra Morena hay muchas comunidades con una diversidad alfa alta y muy parecidas entre sí, de modo que la diversidad alfa promedio es alta. En Sierra Nevada hay miles de hectáreas de cumbres con una diversidad alfa bajísima, junto a bastantes comunidades con una diversidad alfa aceptable, y el promedio resulta más bajo que en Sierra Morena. Al calcular la diversidad a escala de región, en Sierra Morena se suman las mismas especies una y otra vez, de modo que la riqueza (el componente S del índice de Shannon) apenas crece; la diversidad gamma es baja. En Sierra Nevada las comunidades son muy distintas entre sí y la diversidad gamma es muy alta, aunque en cada lugar haya pocas especies. En Cabo de Gata ocurre lo mismo de forma todavía más extrema. Recorrer Sierra Nevada de la cumbre a la base es ver cómo la diversidad alfa aumenta al mejorar las condiciones y hacerse los suelos más profundos. Pero lo que mide la diversidad gamma es otra cosa: cuán distintas son las comunidades que hay en todo el territorio.

![alfa_gamma](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/alfa_gamma.png)

En esta presentación se observa lo anterior por pasos:

<iframe src="https://prezi.com/p/embed/hlzq3rFR88R4Vs84CVly/" id="iframe_container" frameborder="0" webkitallowfullscreen="" mozallowfullscreen="" allowfullscreen="" allow="autoplay; fullscreen" height="415" width="738"></iframe>


> **Pregunta del aula.** La diversidad gamma se calcula a partir de los mismos datos que la alfa. En el mapa de diversidad local, el norte de Andalucía (Sierra Morena) muestra muchos colores distintos y el levante casi solo rojo. ¿No debería entonces la diversidad gamma ser mayor en el norte?
>
> **Respuesta.** Es un efecto óptico. Los colores, que antes ayudaron a identificar patrones, aquí engañan. Los colores del mapa representan valores de diversidad, no especies ni ambientes. Hay que pensar en el paisaje. Sierra Morena son unos 400 km de lomas de encina y alcornoque de relieve suave. En las Béticas, en cambio, el paisaje es mucho más variado. Lo que explica la diversidad gamma no son los colores del mapa, sino cuánto cambian las comunidades de un lugar a otro.

Un último ejemplo ayuda a fijar la idea. Si tomáramos solo las cumbres de Sierra Nevada, un territorio de, pongamos, 50 000 ha que es esencialmente un roquedo, y calculáramos su diversidad gamma, ¿sería mayor o menor que la de Sierra Morena? Sería muy baja, porque allí solo hay un ambiente. Y su diversidad alfa promedio sería bajísima, más baja que la de toda la sierra, porque hay muy pocas especies. La diversidad gamma alta de Sierra Nevada no es un atributo de cada uno de sus fragmentos, sino del conjunto.



## 6. Explicando cómo cambia la diversidad local en el territorio

Con las diversidades alfa y gamma parecía resuelto el misterio. Pero una observación sencilla muestra que todavía faltaba una pieza. Dos cuadrículas pintadas del mismo color tienen la misma diversidad, pero eso no significa que tengan las mismas especies. La misma diversidad puede alcanzarse con especies distintas y con combinaciones distintas de sus abundancias relativas. Volvamos a la infografía del territorio imaginario. Una cuadrícula con un índice de 1,39 y otra del extremo opuesto con 1,37 tienen especies completamente diferentes. El valor de la diversidad alfa esconde algo: hemos agrupado como parecidas comunidades que no lo son. Nos falta un concepto que esté entre la diversidad alfa y la gamma.

Para encontrarlo, imaginemos que recorremos a pie el territorio imaginario, o que bajamos de las cumbres de Sierra Nevada hacia su base. Al caminar no vemos la diversidad gamma. Como mucho, podemos intuir la diversidad alfa del paisaje que atravesamos. Lo que ocurre en términos de especies es que, conforme avanzamos, estas van cambiando.

![Recorrido](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/infografia_recorrido_reemplazo.png)



Al pasar de una cuadrícula a la siguiente puede incorporarse una especie, sin que desaparezca ninguna. En el paso siguiente puede que no cambie nada. En otro perdemos una especie, y en otro ganamos cuatro y perdemos tres. Las especies se van reemplazando.

Es lo que ocurre en la naturaleza. La combinación de un gradiente de condiciones ambientales con la distinta capacidad de las especies para vivir en cada una de esas condiciones genera un gradiente de reemplazo de especies. No hay límites bruscos en los que se salga de la alta montaña y se entre de repente en un bosque. Lo que hay es un patrón de reemplazo: una especie desaparece, otra aparece. Lo muestran bien las gráficas de distribución de especies a lo largo de un gradiente. En el eje X se sitúa un gradiente ambiental, de temperatura, de precipitación o de cualquier otra variable, y en el eje Y la abundancia de cada especie. Conforme nos desplazamos por el gradiente, algunas especies se hacen cada vez más escasas hasta desaparecer y, en paralelo, otras se hacen cada vez más abundantes. Esto se muestra en la siguiente imagen. Cada línea de la imagen se denomina coenoclina. 

![coenoclina](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/coenoclina.png)

Si contamos las especies que entran y salen en cada salto y las sumamos, el resultado es revelador. En el recorrido por la subregión izquierda hay pocos reemplazos: entra una especie y sale otra, dos cambios en cuatro saltos, es decir, medio cambio por salto. En la subregión derecha entran ocho y salen nueve: diecisiete cambios en cuatro saltos. Sin embargo, las diversidades alfa de ambas subregiones eran parecidas, y su patrón no iba de izquierda a derecha, sino de norte a sur. Además, a la izquierda había cuatro especies y a la derecha ocho, y aun así la diversidad alfa era muy parecida. Ni la diversidad alfa ni la gamma lo explican todo.

La pieza que falta es la **diversidad beta**: describe cómo se van reemplazando las especies de una comunidad a otra conforme nos movemos por un gradiente ambiental en un territorio. Con ella tenemos las tres piezas para entender de forma robusta la que probablemente sea la variable más potente de la ecología de comunidades:

- La diversidad alfa explica cómo de diversa es una comunidad, cómo funciona la máquina local. Es la única de las tres que describe el funcionamiento ecológico del sistema en un lugar.
- La diversidad gamma explica cuánto hábitat diferente hay en un territorio. No alude al funcionamiento del ecosistema, sino a lo heterogéneo que es el paisaje.
- La diversidad beta explica cómo se reemplazan las especies entre comunidades a lo largo de un gradiente.

La diversidad beta calculada sobre un recorrido tiene una propiedad interesante: es **anisótropa**. Es decir, su valor depende de la dirección en que la proyectemos. Si dibujamos el itinerario de otra manera, en línea recta o de norte a sur, obtendremos un patrón distinto. La anisotropía es la propiedad de las variables cuya representación en el territorio depende de la dirección, o del sentido, en que nos movemos. Pasa algo parecido con la pendiente. Un buen ejemplo son los mapas de costes de desplazamiento, muy usados en la gestión de emergencias. Con un SIG se calcula cuánto se tarda en ir de un punto a otro en función de la fricción que imponen el relieve o las vías de comunicación, y se elige la ruta. Si la única fricción es el relieve, el ejemplo es claramente anisótropo: no cuesta lo mismo subir una cuesta que bajarla, aunque la pendiente sea físicamente la misma. Subir y bajar la misma cuesta es recorrerla en la misma dirección pero en sentidos opuestos, de modo que el coste depende del sentido. La diversidad beta tiene sus propios matices. Las especies que se reemplazan al ir de una cuadrícula a otra son las mismas que se reemplazan al volver, así que la beta no depende del sentido. Pero las que se reemplazan en una dirección no tienen por qué ser las mismas que en otra dirección: la beta sí depende de la dirección.

Estas cuestiones pueden parecer demasiado teóricas. Merece la pena detenerse en ellas porque solemos poner el foco en el algoritmo, en ejecutar el análisis en R, y perdemos de vista conceptos que son esenciales para interpretar los resultados. En un TFM de un máster con una fuerte componente espacial, dar una explicación teórica a lo que se observa con miradas como esta aporta mucha luz.

### 6.1 Cómo generar un mapa de diversidad beta

Las variables anisótropas tienen una gran desventaja: son difíciles de manejar y ayudan poco a tomar decisiones sobre el territorio, porque son vectores, líneas. Describir un paisaje con un recorrido es como describirlo con un solo paseo. Podríamos dar muchos paseos, pero gestionar numéricamente todos ellos no es sencillo. Nos manejamos mejor con un mapa continuo, en el que a cada celda le corresponde un valor. Sería muy útil, por tanto, tener un mapa de diversidad beta.

Para conseguirlo podemos recurrir a una herramienta que ya vimos en el apartado 4.1, con el filtro de paso bajo: la **ventana móvil**. Colocamos sobre el territorio una ventana de 3 × 3 celdas. Cada celda conserva su diversidad alfa. La diversidad alfa no cambia de significado con la escala; lo que ocurre es que, al cambiar la escala, surge otro concepto, la diversidad beta. Dentro de la ventana calculamos la diversidad gamma de las nueve celdas juntas, que en el ejemplo es 1,37, y el promedio de sus diversidades alfa, que es 1,19. Al centro de la ventana le asignamos la diversidad beta, definida como la diversidad gamma de la ventana menos el promedio de las diversidades alfa de sus celdas:

```
beta = gamma de la ventana − promedio de alfa de sus celdas
```

En el ejemplo, la diversidad beta es 0,18. Esta fórmula asume que el reemplazo de especies entre comunidades puede expresarse como la diferencia entre la diversidad a escala de paisaje y el promedio de la diversidad de las comunidades que lo forman. Es una de varias fórmulas posibles: aquí los ecólogos no se ponen de acuerdo. La que usamos es la partición aditiva, y para que funcione bien el promedio de las alfas debe ponderarse por el número de individuos de cada comunidad. Con el índice de Shannon, muchos autores prefieren una partición multiplicativa: se transforma cada valor en un número efectivo de especies (la exponencial del índice) y la beta se calcula como el cociente entre gamma y alfa. Así la beta no depende del valor de la alfa y puede leerse como el número de comunidades completamente distintas que habría en el paisaje. Lo importante no es la fórmula, sino entender el concepto que da sentido a la diversidad beta. Después la ventana se desplaza una celda y se repite el cálculo, y así con todo el territorio. En la siguiente imagen se puede ver esta aproximación.

 ![Ventana](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/infografia_ventana_3x3.png).


> **Pregunta del aula.** ¿Qué significa que la diversidad beta salga negativa con esta fórmula?
>
> **Respuesta.** No debería salir negativa si el promedio de las diversidades alfa se pondera por el número de individuos de cada comunidad. En ese caso, como vimos en el experimento con cuadrículas, la diversidad gamma es siempre mayor o igual que ese promedio, y por la naturaleza de la ecuación del índice de Shannon tiene que ser así. Si el promedio no se pondera y las comunidades tienen distinto número de individuos, la beta sí puede salir negativa. En el ejemplo no ocurre, porque todas las cuadrículas tienen 16 individuos.

Con los valores de todas las celdas, traducidos a una gama de colores, obtenemos un mapa de diversidad beta. Recordemos que el patrón de diversidad alfa iba de norte a sur. El de diversidad beta es otro: hay más beta en la subregión derecha, donde hay más reemplazos, y menos en la izquierda, y el máximo está donde se unen las dos subregiones. Hay, además, otro detalle: en los bordes no hay diversidad beta. La ventana necesita datos en todas sus celdas, y una celda de una esquina solo tiene tres vecinas, de modo que le faltan cinco. El algoritmo no puede calcularse allí. Con todo, ya tenemos una superficie continua, isótropa, que muestra cómo cambia la diversidad beta en el territorio. Las siguientes imágenes muestran, primero el patrón de diversidad alfa y luego el de diversidad beta en el paisaje imaginario con el que trabajamos.



![patron_alfa](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/patron_alfa.png)

---



![Beta](https://raw.githubusercontent.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/refs/tags/2026_2027/imagenes/infografia_mapa_beta.png)







### 6.2 Relación entre las diversidades alfa, beta y gamma

Recapitulemos con el territorio imaginario. En la subregión izquierda había pocas especies y en la derecha muchas. La diversidad alfa era mayor en el norte que en el sur, lo que nos permite suponer que allí las condiciones ambientales eran más favorables. La diversidad gamma de todo el territorio, por sí sola, nos dijo poco, porque no teníamos otro paisaje con el que compararla. La diversidad gamma tiene sentido cuando hay al menos dos valores que comparar: saber que la diversidad gamma de un paisaje es 3 no permite decir si es mucho o poco. Sí comprobamos que la diversidad gamma de la subregión derecha era mayor que la de la izquierda. Recuerda que comparar las diversidades gamma de distintos espacios protegidos nos ayudó a entender las diferencias entre dichos espacios.

La diversidad beta también es mucho mayor en la subregión derecha. Y tiene sentido: con diversidades alfa parecidas, la gamma es mayor donde hay más reemplazo de especies. Una gamma alta no exige siempre una beta alta, porque también puede deberse a una alfa muy alta, pero en este ejemplo las alfas de las dos subregiones son parecidas y la diferencia la marca la beta. En la subregión derecha la diversidad gamma es alta porque hay muchos reemplazos de especies, es decir, muchos tipos de ecosistemas distintos. Esto permite mirar con otros ojos la comparación entre Sierra Nevada y Sierra Morena. La diversidad gamma de Sierra Nevada es muy alta porque el reemplazo de especies es muy alto, porque su diversidad beta es muy alta. La de Sierra Morena es baja porque apenas hay reemplazo de especies, como en la subregión izquierda del territorio imaginario.

La siguiente presentación dinámica muestra el hilo argumental que seguimos para explicar la diversidad alfa, beta y gamma. 



<iframe src="https://raw.githack.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/2026_2027/presentacion/infografia_animada.html" style="width:100%; aspect-ratio:16/9; border:0;" allowfullscreen></iframe>

[Abrir la infografía a pantalla completa](https://raw.githack.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/2026_2027/presentacion/infografia_animada.html)





## 7. Generalización de lo que hemos observado con la diversidad

Terminaremos subiendo el nivel de abstracción para ordenar las piezas. Cabe pensar que todo lo anterior se habría resuelto más fácilmente con una herramienta muy utilizada: la interpolación espacial. Bastaría con tener valores de diversidad en algunos puntos del territorio e interpolarlos para obtener un mapa continuo. En R esto se hace en un momento. Pero interpolar no es solo pulsar un botón: es un problema conceptualmente importante de la geografía, con cuestiones temáticas que hay que tener en cuenta.

El problema de fondo es espacializar una variable. Tradicionalmente, los ecólogos han estudiado las variables ecológicas con una mirada no espacialmente explícita: van a un lugar concreto, miden una variable, estudian un fenómeno y analizan estadísticamente si su hipótesis se cumple en uno o varios sitios. No generan mapas. Buena parte de este máster trata, en cambio, de espacializar variables ambientales: es lo que se hace al trabajar con LiDAR o con imágenes de satélite. Cuando los datos proceden de sensores aerotransportados el problema es más sencillo, porque el sensor observa muchos sitios locales con la misma herramienta. Pero cuando tomamos datos en campo, casi siempre queremos espacializarlos, y eso exige conocer algunas normas y conceptos.

### 7.1 Interpolar una variable: la ley de Tobler y sus requisitos

El primer concepto es la llamada **ley de Tobler**: aunque todo está relacionado con todo, las cosas más cercanas están más relacionadas entre sí. Parece una obviedad, pero tiene mucho sentido y es casi una realidad física. Un trozo de una mesa se parece más al trozo contiguo que a otra mesa situada más lejos. La temperatura de un punto de un aula se parece más a la de otro punto del aula que a la del patio. También se aplica a los sistemas biológicos: las células del hígado están más relacionadas entre sí que con las del cerebro, por cercanía. Las relaciones a corta distancia son más frecuentes e intensas. Es un principio casi universal.

El problema de las ciencias geoespaciales es generar mapas de variables de las que no tenemos información en todo el territorio. No podemos medir la diversidad en cada parcela, igual que no podemos medir la temperatura, el caudal de un río o la altitud en cada punto. El problema que hemos abordado en este capítulo es, en el fondo, cómo obtener un mapa continuo de una variable que solo podemos medir en algunos lugares. Para abordarlo, lo primero es conocer la naturaleza de la variable. Para que una variable sea interpolable debe cumplir varias condiciones:

- **Que se represente como un campo continuo.** Algunas variables se representan como un campo continuo y otras de forma discreta. La altitud o la altura de los árboles varían de manera continua en las dos dimensiones del espacio. Los municipios, en cambio, tienen límites bien definidos y son discretos. La vegetación también suele representarse de forma discreta: se dibuja un polígono y se dice que es un encinar y otro que es un pinar, aunque en la naturaleza esos límites no siempre existan. Las variables categóricas pueden estimarse en puntos sin datos con métodos propios, como el vecino más próximo o el kriging de indicadores, pero no con una interpolación clásica.
- **Que tenga autocorrelación espacial positiva.** Es lo que dice la ley de Tobler: los puntos cercanos se parecen entre sí y sus diferencias cambian de forma gradual con la distancia. Con la altitud ocurre así: el punto más alto de un territorio está rodeado de puntos algo más bajos, no muchísimo más bajos.
- **Que sea aditiva.** El valor de un conjunto puede obtenerse a partir de los valores de cada punto. Tiene sentido calcular la altitud media de una parcela, su temperatura media o la cantidad total de agua que cae en una ladera: los valores se pueden sumar, promediar o resumir con su máximo o su mínimo. Dentro de las variables aditivas, las **intensivas** se agregan promediando (la temperatura) y las **extensivas** se agregan sumando (el número de habitantes de un territorio, la biomasa total o el volumen de agua que cae en una superficie). En rigor, la aditividad no es necesaria para interpolar, sino para agregar: para pasar de los puntos a una parcela o de una escala a otra sin que cambie el significado de la variable. Pero casi siempre queremos hacer las dos cosas con el mismo mapa.
- **Que se pueda medir igual en cualquier punto.** Para medir la temperatura basta con colocar el mismo termómetro aquí o allí.
- **Que no dependa del esfuerzo de muestreo.** La temperatura depende de la calidad del termómetro, no de cuántos termómetros se coloquen en un mismo sitio. Esta condición y la anterior no afectan al método de interpolación, sino a la calidad del dato: si el dato depende de cómo o cuánto se mide, cualquier mapa que hagamos con él heredará ese sesgo.

Interpolar exige sobre todo continuidad y autocorrelación; el resto de condiciones hace que el resultado sea fiable y que pueda agregarse a otras escalas. Las variables que las cumplen todas son las más sencillas, y en ellas podemos inferir matemática y estadísticamente su valor en lugares donde no hemos tomado datos. Si conocemos la altitud del punto más alto de una montaña y la de otro punto, 300 m más bajo, situado a cierta distancia, sabemos con bastante certeza que entre los dos habrá puntos de altitud intermedia. Con la precipitación podemos hacer algo parecido. Si la medimos en la parte alta y en la parte baja de una montaña, podemos ajustar una regresión sencilla entre una variable explicativa, la altitud, y una variable respuesta o dependiente, la precipitación, y saber cuánto llueve donde no hay un pluviómetro. En rigor, esto ya es un modelo, no una interpolación pura: estimamos una variable a partir de otra. En la práctica se combinan las dos cosas, por ejemplo con una regresión sobre la altitud cuyos residuos se interpolan después mediante kriging.

> **Pregunta del aula.** Decir que la diversidad no es interpolable, ¿significa que lo aprendido en Sierra Nevada no puede llevarse a otro sitio?
>
> **Respuesta.** No. Son dos cosas distintas. Llevar un razonamiento de un territorio a otro, como hicimos con el Atlas o los Pirineos, es transferir o extrapolar, y eso sí puede hacerse. Lo que no puede hacerse con la diversidad es interpolar: si se conoce su valor en tres puntos de un mapa de Sierra Nevada, no se puede suponer que dos puntos muy cercanos tengan una diversidad parecida.

### 7.2 La diversidad no es interpolable, pero sí modelable

La diversidad no cumple los requisitos para ser interpolable. No es aditiva: como hemos visto, la diversidad de un territorio no es ni la suma ni el promedio de la diversidad de sus zonas locales, y al intentar calcularla así surge un concepto nuevo, la diversidad gamma, que explica otras cosas. Su cambio no es continuo, sino discreto. Y su autocorrelación es débil e irregular, y se rompe en las discontinuidades ambientales. Dos cuadrículas contiguas de un mismo bosque se parecen, pero según la geología, por ejemplo, puede haber una zona con una diversidad alfa alta y, justo al lado, si está orientada al sur, otra con una diversidad alfa muy baja. Además, depende del esfuerzo de muestreo. Si se muestrea poco, se encuentran pocas especies y la diversidad resulta baja; hace falta un esfuerzo de muestreo determinado para asegurarse de haber capturado la diversidad de un lugar. De ahí procede la advertencia que hizo la IA sobre los datos de GBIF: no sabemos si el esfuerzo de muestreo es el mismo en todo el territorio, y eso pone en riesgo el resultado. Tiene toda la razón, y ahora se entiende mejor por qué. Casi todas las variables ecológicas son de este tipo.

Que una variable no sea interpolable no significa que no podamos tener un mapa de su distribución. Significa que para obtenerlo necesitamos un **modelo**: un modelo conceptual expresado con matemáticas. Es lo que hemos hecho. La ecuación de Shannon y la de la diversidad beta son modelos. Podríamos inventar otros. Por ejemplo, se ha propuesto que la diversidad espectral de una imagen de satélite puede dar una idea de la diversidad del territorio. Eso también es un modelo. Asume que hay una relación entre la realidad y lo que medimos: sabemos que los ecosistemas más diversos funcionan de manera más eficaz, y suponemos que ese funcionamiento se traduce en una diversidad espectral alta cuando se observan con un satélite. Ese supuesto es el modelo. Podrá ser bueno o malo, pero lo importante es que esté documentado y justificado.

El modelo que hemos aplicado partía de una premisa cuestionable: que los datos de GBIF son buenos. Si los hubiéramos analizado y depurado, los resultados habrían sido bastante más sólidos. Aun así, hemos aprendido mucho con él. Antes de intentar interpolar una variable, hay que hacerle estas preguntas.

### 7.3 ¿Qué otras variables se comportan así?

Apliquemos las preguntas a otras variables.

El **uso del suelo**, o la cobertura vegetal. Si en un mapa se indica que en un punto hay un encinar, en otro un robledal, en otro un matorral y en otro una laguna, ¿podemos decir qué hay donde no tenemos datos? No. En términos socioecológicos, el uso del suelo depende del uso que se le da, y puede cambiar por completo a poca distancia. En términos geográficos, cumple la ley de Tobler solo a medias. Como se organiza en manchas, su autocorrelación espacial suele ser fuerte: dentro de un bosque, lo más probable es que el punto de al lado también sea bosque. Pero esa autocorrelación se rompe bruscamente en los límites entre manchas: muy cerca de un bosque puede haber alguien que haya decidido poner un huerto y un gallinero. Además, es una variable categórica, no es aditiva (no tiene sentido preguntar por el uso del suelo de un territorio como suma de sus puntos) y es discreta. Interpolar consiste en suponer que, si aquí hay un bosque, lo más probable es que muy cerca siga habiéndolo, y que esa probabilidad disminuya con la distancia. Con el uso del suelo eso ocurre dentro de cada mancha, pero no al cruzar sus límites, que es justo donde más nos interesa acertar. No es interpolable en sentido clásico, pero sí modelable.

La **distribución de una especie**. Si se conocen varios puntos donde está presente, ¿se puede interpolar? Aquí hay una componente de autocorrelación importante: en el caso de una planta, por la dispersión de las semillas, es muy probable que cerca de un punto donde está haya otras poblaciones. Pero la presencia no es aditiva. El dato es que la especie está o no está, no el número de individuos, y no se puede sumar ni promediar en una superficie. Cumple, por tanto, algunos requisitos, pero no todos. Sí se puede modelar matemáticamente: es lo que hacen los modelos de distribución de especies, que se estudian en otras asignaturas del máster. Son modelos, no interpolaciones.

El **caudal de un río**. Depende. Es interpolable de manera anisótropa: solo a lo largo del cauce. Siguiendo el río a favor de la pendiente se cumplen la autocorrelación, la aditividad y la continuidad: si por un punto pasa un caudal determinado, poco más abajo pasará un caudal muy parecido. Pero esto solo se cumple entre dos afluentes: en cada confluencia el caudal aumenta de golpe. El caudal procede del agua que escurre por la superficie de la cuenca y del aporte de los acuíferos, y un río puede ganar agua del acuífero en unos tramos y perderla en otros. Por eso, en la práctica, el caudal no se interpola, sino que se estima con modelos hidrológicos que siguen la red de drenaje. Y no tiene sentido interpolar el caudal entre cuencas distintas.

El **nivel freático de un acuífero**. También depende, en este caso de la geología y de la impermeabilidad de las rocas. La altura de la lámina de agua es interpolable dentro de un acuífero, porque en él hay un campo continuo de valores piezométricos. Pero no lo es entre acuíferos, porque lo que los separa es precisamente una capa impermeable: son campos distintos.

> **Pregunta del aula.** Si dos acuíferos están a poca distancia y tienen un suelo y una impermeabilidad parecidos, ¿no se podría interpolar entre ellos, aunque la interpolación no fuera exacta, por la ley de Tobler?
>
> **Respuesta.** Sin ser hidrólogo, el planteamiento tiene sentido, pero conviene precisarlo. Imaginemos dos acuíferos cercanos, independientes (no intercambian agua), con una geología y un clima parecidos. Uno está muy muestreado, con muchos piezómetros, y del otro no tenemos datos. Por estar en un contexto geográfico parecido, podemos suponer que el no muestreado tiene un patrón parecido al del muestreado. Pero eso no sería una interpolación, sino una extrapolación: estaríamos transfiriendo una situación de un sitio a otro.

La **fragmentación o heterogeneidad del paisaje**. La fragmentación indica cuántas parcelas de distintos tipos de vegetación hay en un territorio, y se parece a la diversidad gamma. Si observamos un trozo pequeño del paisaje, puede ser completamente homogéneo y no estar nada fragmentado. Si ampliamos la mirada, aparece la fragmentación. Le ocurre lo mismo que a la diversidad: no es aditiva, porque depende de la escala a la que se mire, y no cumple la autocorrelación espacial. Sus indicadores, como el tamaño de los parches, cambian con la escala. Es otra variable no interpolable.

En resumen, las variables del medio físico suelen ser interpolables, con más o menos dificultad. Las variables ecológicas son muy difícilmente interpolables: en casi todas ocurre lo que hemos visto con la diversidad, son variables no aditivas cuyo significado cambia con la escala.



## 8. Los problemas del conjunto de datos de GBIF

Al principio de este acto docente preguntamos a una IA por la posibilidad de generar un mapa de diversidad a partir de los datos de GBIF. Tras una conversación, identificamos una serie de riesgos, sesgos o errores conceptuales. Con objeto de avanzar en los objetivos docentes de esta sesión, obviamos dichas advertencias. El mapa generado tenía un aspecto convicente. Ahora es el momento de analizar con detalle los problemas del conjunto de datos utilizado.

Lo que se muestra a continuación es una lista de posibles puntos de mejora que deberían aplicarse en el conjunto de datos original. Son, de alguna manera, hilos de los que tirar para mejorar los resultados. Insisto en que los hemos ovbiado por que la "curación" de datos no es el objetivo de esta asignatura. Pero eso no le quita importancia a este trabajo.

#### 8.1 Del registro al individuo: presencia no es abundancia

El índice de Shannon necesita la abundancia relativa de cada especie en la comunidad. GBIF no la tiene. Lo que tiene son registros: actos de observación o de recolección. Cuando contamos cuántos registros de cada especie hay en una celda y lo tratamos como número de individuos, estamos midiendo otra cosa. Estamos midiendo cuánta atención humana ha recibido cada especie en esa celda.

Esa atención no es proporcional a la abundancia. Una especie llamativa, fácil de identificar o de interés para un proyecto concreto acumula registros. Una especie común pero discreta, o difícil de determinar, apenas aparece. En nuestros datos, el género *Pinus* aporta unos 106.000 registros, el 15 % del total. Eso no significa que el 15 % de los organismos de Sierra Nevada sean pinos. Significa que un proyecto de cartografía de flora registró pinos con mucha intensidad.

Aplicar la fórmula de Shannon al número de registros es un error metodológico, porque mide la popularidad de una especie entre los observadores. Nosotros lo aceptamos como simplificación. La pregunta ahora es preguntarse qué se puede calcular legítimamente con datos de presencia. ¿hay métricas de diversidad que usen solo presencias?

#### 8.2 La importancia del esfuerzo de muestreo

Es el sesgo más conocido y el más difícil de evitar. Los registros se concentran donde es fácil llegar (carreteras, pistas, senderos, refugios), donde hay instituciones que muestrean (estaciones biológicas, parcelas de seguimiento, espacios protegidos) y donde vive o pasea más gente. Los lugares remotos o sin interés aparente quedan poco muestreados.

El índice de Shannon calculado con conteos es muy sensible al tamaño de la muestra. Con un solo registro, H vale 0. Con dos registros de especies distintas, vale 1. Cuantos más registros, más especies aparecen y más sube H, aunque la comunidad real sea la misma. En nuestros datos, la correlación de rangos entre H y el número de registros de cada celda es de 0,75. Las celdas con un solo registro tienen H = 0. Las que tienen entre 2 y 5 registros tienen un H medio de 1,1 bits. Las que tienen más de 1000 llegan a 5 bits de media.

El supuesto de que Sierra Nevada está muy bien muestreada es cierto en conjunto (unos 730.000 registros), pero no celda a celda. La mediana es de 7 registros por celda de 250 m, y el 42 % de las celdas tiene 5 o menos. Muchos datos en total no implican muchos datos en cada unidad de análisis.

De hecho, nuestro mapa patrones podría deberse a este sesgo: trazos lineales de diversidad alta a lo largo de las carreteras de acceso, celdas con H = 0 en las cumbres y un cambio brusco que coincide con el límite del espacio natural. Recuerda que H = 0 en una celda de 6,25 ha implicaría una comunidad de una sola especie, algo ecológicamente imposible. Ese valor delata falta de datos, no falta de diversidad.

En este caso podemos preguntarnos si tendría sentido definir un umbral mínimo de registros por celda para poder ser tenidos en cuenta.

#### 8.4 Fuentes heterogéneas
GBIF es una federación de miles de conjuntos de datos, cada uno con su propio objetivo, protocolo, grupo taxonómico y época. Al descargarlo todo y calcular un índice, mezclamos un atlas de flora, una red de anillamiento de aves, observaciones de ciencia ciudadana y pliegos de herbario como si fueran el mismo tipo de dato.

En nuestro caso, un solo conjunto de datos (REDIAM-FLORA) aporta el 62 % de los registros. En unas 13.500 de las 18.900 celdas con al menos 10 registros, un único conjunto de datos aporta el 90 % o más. El valor de H de esas celdas refleja sobre todo qué proyecto pasó por allí y qué registraba. La comunidad que existe en la celda queda en segundo plano.

Quizás tendría sentido agrupar los registros por origen en GBIF campos como  `datasetKey` e `institutionCode`. ¿Cómo quedaría el mapa si usamos solo el conjunto de datos dominante?

#### 8.5 Sesgo taxonómico
Los datos de biodiversidad están muy sesgados hacia unos pocos grupos: plantas vasculares, aves, mariposas, mamíferos. Los hongos, los invertebrados del suelo, los líquenes o los microorganismos apenas aparecen, aunque sean la mayor parte de la diversidad real. En nuestros datos, el 78 % de los registros son plantas y el 16 % son aves.

Cuando calculamos «la diversidad» de una celda con todos los taxones juntos, el resultado depende de qué grupos se han muestreado allí. Una celda con un inventario de flora y otra con una estación de anillamiento no son comparables, aunque obtengan el mismo H. Este sesgo enlaza con la objeción de la escala que veremos en el punto 7: cada grupo percibe el espacio de forma distinta.

A esto se suman problemas de nomenclatura. El campo `scientificName` incluye el autor y distingue subespecies y variedades. Por eso hay unos 8600 nombres distintos para unas 5.700 especies. Además, unos 18.000 registros solo llegan a género o a un nivel superior. Contarlos como especies distintas infla la riqueza. Y los errores de identificación existen, sobre todo en grupos difíciles y en la ciencia ciudadana sin revisión.

En este caso podemos preguntarnos, ¿y si generamos un mapa de diversidad para los grupos taxonómicos mejor representados en el conjunto de datos?

#### 8.6 Georreferenciación
Cada registro de GBIF tiene unas coordenadas, pero esas coordenadas tienen precisiones muy distintas. Algunas proceden de un GPS. Otras se asignaron después, a partir de una descripción textual del tipo «Granada» o «Sierra Nevada». Otras son el centro de una cuadrícula de atlas de 1 o 10 km. Otras se han desplazado a propósito para proteger especies amenazadas. Cuando proyectamos todo eso sobre una malla de 250 m, muchos puntos caen en una celda que no les corresponde.

En nuestros datos:

- El 19 % de los registros no indica la incertidumbre de sus coordenadas y el 7 % tiene una incertidumbre de más de 1 km.
- Unos 100 000 registros tienen coordenadas con solo uno o dos decimales, es decir, una precisión de entre 1 y 11 km.
- Las 10 coordenadas más repetidas acumulan unos 53 000 registros. La primera es el centro de la ciudad de Granada, con más de 13 000 registros de anillamiento de aves.
- Además, el campo de incertidumbre no siempre es fiable. El conjunto de datos dominante declara una incertidumbre de 1 m para todos sus registros, algo muy poco creíble.

Para abordar esto podríamos filtrar por el campo `coordinateUncertaintyInMeters`, que muestra la calidad de la georreferenciación de cada punto.

#### 8.7 El tiempo
Los registros de fecha de GBIF no son precisos. Nuestro conjunto de datos mezcla registros desde antes de 1950 hasta 2020. El 71% de los mismos no tiene año. Calcular un índice de diversidad no teniendo en cuenta el tiempo supone negar la posibilidad de que las comunidades hayan cambiado su diversidad con el tiempo. Para abordar esto podríamos filtrar por una ventana temporal acotada. En nuestro caso eso es difícil porque la mayoría de los puntos no tienen fecha...




****

[Aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/archive/refs/tags/2026_2027.zip) puedes descargar un archivo .zip que contiene este guión en formato html y todo el material que incluye.

****
Haz click [aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/releases) para ver cómo ha cambiado este guión en los distintos cursos académicos.

---

[Aquí](https://github.com/aprendiendo-cosas/P_shannon_SIG_II_Geoforest/blob/2026_2027/notas_imparticion_P_shannon_SIG_II_Geoforest.md) puedes ver las notas que tomó el profesor una vez que se impartió la clase.

****
 <p xmlns:cc="http://creativecommons.org/ns#" >El contenido de este repositorio se puede utilizar bajo la siguiente licencia:  <a  href="https://creativecommons.org/licenses/by-nc-sa/4.0/?ref=chooser-v1"  target="_blank" rel="license noopener noreferrer"  style="display:inline-block;">CC BY-NC-SA 4.0<img  style="height:22px!important;margin-left:3px;vertical-align:text-bottom;"   src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1"  alt=""><img  style="height:22px!important;margin-left:3px;vertical-align:text-bottom;"   src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1"  alt=""><img  style="height:22px!important;margin-left:3px;vertical-align:text-bottom;"   src="https://mirrors.creativecommons.org/presskit/icons/nc.svg?ref=chooser-v1"  alt=""><img  style="height:22px!important;margin-left:3px;vertical-align:text-bottom;"   src="https://mirrors.creativecommons.org/presskit/icons/sa.svg?ref=chooser-v1"  alt=""></a></p> 

<p>Esta licencia no aplica a enlaces a artículos, libros o imágenes no originales. Estos productos tienen su licencia correspondiente.</p>

