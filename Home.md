## **Investigación**

**Descripción:** Diseñar un sistema capaz de encontrar un modelo de aprendizaje no supervisado basado en DBSCAN que optimice la generación de clusters orientado a la agrupación de pixeles asociados a imágenes de incendio forestal.

## **Introducción**

> **Nota**
>
>En esta sección definiremos las justificaciones para desarrollar una función de evaluación **"fitness"** para el algoritmo genético a desarrollar. La función fitness debe permitir determinar la calidad de un cluster en base métricas generales de medición sobre el conjunto.

Tomando en cuenta que evaluar el rendimiento de un algoritmo de agrupación no es tan trivial como contar el número de errores o la precisión de un algoritmo de clasificación supervisada. En particular, cualquier métrica de evaluación no debería tener en cuenta los valores absolutos de las etiquetas de los clusters, sino, más bien si esta agrupación define separaciones de los datos similares a algún conjunto de clases de la verdad básica o satisface alguna suposición, por ejemplo, que los miembros que pertenecen a la misma clase son similares a los miembros de clases diferentes según alguna métrica de similitud.

Los modelos fueron calificados a través de métricas de evaluación interna, es decir el resultado de la agrupación fue evaluado basado en los datos que fueron agrupados.

**Definimos que una agrupación es mejor que otra respecto a las siguientes métricas:**

1. **Índice Calinski-Harabasz**

    También conocido como Criterio de Relación de Varianza puede utilizarse para evaluar el modelo, donde una puntuación Calinski-Harabasz más alta se relaciona con un modelo con clusters mejor definidos.

    El índice es el cociente de la suma de la dispersión entre clusters y de la dispersión dentro de los clusters para todos los clusters (donde la dispersión se define como la suma de las distancias al cuadrado):

    **Formulación matemática:**

    Para un conjunto de datos 𝐸 de tamaño 𝑛𝐸 que se ha agrupado en 𝑘 clusters, la puntuación Calinski-Harabasz 𝑠 se define como la relación entre la media de la dispersión entre clusters y la dispersión dentro de los mismos:

    $$s = \frac{tr(B_k)}{tr(W_k)} * \frac{n_E - k}{k - 1}$$

    Donde $tr(B_k)$ es el trazo de la matriz de dispersión entre grupos y  $tr(W_k)$ es el trazo de la matriz de dispersión intragrupo definida por:


    $$W_k = \sum_{q = 1}^k \sum_{x \in C_q} (x - c_q)(x - c_q)^T$$

    $$B_k = \sum_{q = 1}^k n_q (c_q - c_E)(c_q - c_E)^T$$

    Con $C_𝑞$ el conjunto de puntos del cluster $𝑞, 𝑐_𝑞$ el centro del cluster $𝑞, 𝑐_𝐸$ el centro de $𝐸$, y $𝑛_𝐸$ el número de puntos del cluster $𝑞$.

2. **Índice Davies-Bouldin**

    Este índice significa la "similitud" media entre clusters, donde la similitud es una medida que compara la distancia entre clusters con el tamaño de los propios clusters.

    El cero es la puntuación más baja posible. Los valores más cercanos a cero indican una mejor partición.

    **Formulación matemática:**

    El índice se define como la similitud media entre cada cluster $𝐶𝑖$ para $𝑖 = 1, … , 𝑘$ y su más similar $𝐶_𝑗$ En el contexto de este índice, la similitud se define como una medida $𝑅_{i𝑗}$ que compensa:

    * $S_𝑖$, la distancia media entre cada punto del cluster y el centroide de ese cluster - también conocido como diámetro del cluster.

    * $d_{𝑖𝑗}$ la distancia entre los centroides de los clusters $𝑖$ y $j$

    Una opción sencilla para construir $𝑅_{𝑖𝑗}$ para que sea no negativa simétrica es:

    $$R_{ij} = \frac{s_i + s_j}{d_{ij}}$$

    Entonces el índice de Davies-Bouldin se define como:
    
    $$DB = \frac{1}{k} \sum_{i = 1}^k i \neq j R_{ji} $$

3. **Puntos de ruido**

    Cabe resaltar la inclusión del ruido, el cual debe aportar a la calificación de un individuo (asignando una mayor puntuación a agrupaciones con menor ruido), sin embargo, no podemos garantizar que una cantidad mínima de ruido simbolice una mejor iteración de DBSCAN.

Tomando en cuenta las métricas descritas anteriormente se formuló la función fitness la cual adapta los valores según las escalas en que son producidos los resultados por las métricas para que cada uno de los criterios aporte una porción 
significativa a la calificación total de una hipótesis. Resultando en la siguiente fórmula para calificar las hipótesis producidas:

$$F = \frac{10}{DB} + \frac{s}{1000} + \frac{1000}{R}$$

Donde: 

* $𝐷𝐵$ = Índice Davies-Bouldin
* $𝑠$ = Puntuación Calinski-Harabasz
* $𝑅$ = cantidad de instancias que no fueron clasificadas en ningún cluster (ruido)

## **Estructura de mapeo de las instancias en la Problación**

>**Nota**
>
>Ahora definiremos la estructura que servira para representar a cada instancia 𝛿𝑖 dentro de la población, estos se desarrollarán basandose en los parámetros de ajuste del **algoritmo DBSCAN**.

Determinamos que a partir de un valor de 15 en épsilon del número de cluster se hacia uno, después de este número los clusters se estabilizaban. De esta forma determinamos una representación de 4 bits para la parte entera y 3 bits para una representación de la parte decimal. Los valores representados en la parte entera sonde 15 como valor máximo de épsilon mientras que la parte decimal tendrá su representación con tres bits dado que los puntos decimales solo serán especificados con precisión de un decimal. Dando así un total de 7 bits para la representación del valor de épsilon.

En los puntos mínimos se utiliza los valores de 1 a 1023 min point, lo cual tendría su representación con 10 bits, como los puntos mínimos son números enteros, no es necesario asignarle una parte decimal.

Es así como la representación de la épsilon y los puntos mínimos en una cadena de bits están dados por:

* 4 bits de parte entera de la épsilon.
* 3 bits de parte decimal para la épsilon.
* 10 bits para representación de los puntos mínimos.

Esto da una cadena de 17 bits, para la generación de individuos, el programa generará aleatoriamente los valores para los 4 bits de la épsilon, de igual forma para los valores de la parte decimal, y así mismo para la representación de los puntos mínimos.

En dado caso que la representación numérica en forma decimal no complete su representación binaria con los bits establecidos el programa simplemente rellenara de ceros.

Ejemplo. Si queremos representar el numero 2 (decimal) de la parte entera del valor de épsilon entonces en binario seria 10, pero como habíamos establecido anteriormente ocuparemos 4 bits para representar la parte entera de la épsilon, entonces con nuestras reglas establecidas el 2 decimal representado en binario quedaría como **0010**.

Es importante que tomen el número de bits especificado ya que, de lo contrario, la cadena de bits podría estar tomando valores que no le correspondan y esto generaría problemas al momento de asignar los valores para el algoritmo de DBSCAN.

**Por ejemplo:** Si quisiéramos representar una épsilon de 3.5 y 245 puntos mínimos la representación correcta seria la siguiente **00111010011110101**

Donde:
* 0011 es la parte entera 3 de la épsilon (4 bits)
* 101 es la parte decimal de la épsilon (3 bits)
* 0011110101 es los puntos mínimos (10 bits)

Por otra parte, DBSCAN acepta valores en base 10 así que se debe utilizar un método de conversión para transformar la cadena de bits a dos valores (**épsilon** y **minPoints**) que sean en base 10, es así como el método tomara los rangos de bits específicos dentro de la cadena para cada valor de losparámetros.

Tomando el ejemplo anterior tendríamos la siguiente cadena:
**00111010011110101**

Entonces para convertir la secuencia de bits a valores en base decimal dividimos la cadena en tres partes, los primeros 4 bits serán la representación de la parte entera de la épsilon, los siguientes 3 bits representarán la parte en punto decimal de la épsilon y los últimos 10 bits serán para representar los puntos mínimos.

Una vez obtenidos los valores numéricos, el valor en base decimal de los puntos mínimos se envía como parámetro, la épsilon antes de ser enviado primero se debe sumar a la parte entera con la parte en punto decimal.Una vez unida la parte decimal con la entera podemos enviar el valor de épsilon.

Con la cadena de bits **00111010011110101** el código haría lo siguiente:

* Separar los bits en los rangos indicados
* Primeros 4 bits: 0011 se presentaría un 3 entero para la épsilon
* Siguientes 3 bits: 101 se presentaría un 0.5 para la épsilon
* Últimos 10 bits: 0011110101 es un 245 para los puntos mínimos
* El valor de épsilon se suma el 3 más el 0.5 dando un valor de 3.5 como parámetro, y el numero entero 245 sería la parte de los puntos mínimos
* Finalmente, DBSCAN recibiría los parámetros 3.5 para épsilon y 245 para puntos mínimos

## **Operadores de Cruce**

>**Nota**
>
>En esta sección definimos los operadores de cruce que son necesarios para generás a los hijos de cada generación en el algoritmo génetico.

Tomando en cuenta que la cadena de bits está compuesta de dos partes, siendo que la primera parte representa el valor de la épsilon mientras que la segunda representael valor de los puntos mínimos, es así que decidimos aplicar una regla de cruce simple para cada una, esto es, dividir la cadena de bits en dos partes (épsilon y puntos mínimos) y aplicarle una regla de cruce de punto simple, el factor de cruce se aplica mezclando los conjuntos de bits tanto del primer individuo como del segundo.

Visto con un ejemplo quedaría de la siguiente forma:

* Individuo 1: 1101101 1010101010
* Individuo 2: 1010001 1001010101

El punto de cruce simple se aplica con los subconjuntos de la cadena principal, esto quiere decir que para el subconjunto de la épsilon se aplicara una máscarabasada en el punto de cruce simple y para el segundo subconjunto que representa a los puntos mínimos se aplicara otra mascara con su propio punto de cruce simple.

Basándonos en el ejemplo anterior para el primer subconjunto de los individuos se aplicaría un punto de corte después del tercer bit (parte de la épsilon) mientras que para el segundo subconjunto se aplicaría el punto de corte después del quinto bit. Cabe mencionar que los puntos de corte se generan de forma aleatoria y no necesariamente deben ser 3 y 5, estos valores son descriptivos para nuestro ejemplo únicamente.

Siguiendo con el ejemplo, los puntos de corte generarían la siguiente mascara

* Mascara: 1110000 1111100000

+ Individuo 1: **110**1101 **10101**01010
+ Individuo 2: 101**0001** 10010**10101**

Para aplicar la regla del cruce simple seguimos los valores de la máscara donde los valores 1 nos indicaran que tomaremos los valores del individuo 1 y los 0 tomaran los valores del individuo 2.

Como generaremos dos hijos, el primero tomara la regla anterior de la máscara mientras que el segundo invertirá la lógica, ahora los valores 1 nos indicaran que tomaremos los valores del individuo 2 y los 0 tomaran los valores del individuo 1.

Aplicando esta lógica los hijos quedarían representados de la siguiente manera.

* Hijo 1: 1100001 1010110101
* Hijo 2: 1011101 1001001010

Cabe destacar que la máscara es una representación de dos mascaras compuestas, cada submáscara está dividida por un punto simple. La máscara anterior era:

**1110000 1111100000**

Pero en realidad contiene dos mascaras las cuales tienen su cruce basado en un punto simple.

* Mascara 1: 1110000 **(para la épsilon)**
* Mascara 2: 1111100000 **(para los puntos mínimos)**

Mascara compuesta: 1110000 1111100000

Esto se hace con el fin de que cada submascara realmente se esté enfocando en aplicar un factor de cruce especialmente para la épsilon y los puntos mínimos, de esta forma garantizamos un mayor poder de expresividad al momento de aplicar los cruces, ya que cada cruce estará enfocado en mesclar únicamente uno de los valores ya sea épsilon o puntos mínimos por separado.

os valores de corte para los puntos simples son generados de manera aleatoria, siempre en un rango que no sobrepase el tamaño de la cadena de bits. Por ejemplo,en el caso de la épsilon se está representando con 7 bits, el factor de corte será un número entero aleatorio que estará comprendido entre el 2 y 6, de esta forma garantizamos que el punto de corte en realidad sí dividirá la cadena de bits en dos partes. Ahora para el caso de los puntos mínimos como son representados con una subcadena de 10 bits, el valor entero estará comprendido entre 2 y 9, ya que esto garantiza que la cadena se dividirá en dos partes.

Por ejemplo, si para la subcadena de los puntos mínimos se diera el caso de que el punto de corte está en 10, esto quiere decir que en realidad la subcadena no se estádividiendo en dos partes, de igual forma si el punto de corte está en 1 la cadena no se estaría dividiendo en dos partes, solo se estaría considerando una subcadena para el cruce, lo cual no sigue las reglas del cruce con punto simple. Es por esto por lo que los rangos para el punto de cruce en las subcadenas empiezan en el 2 y terminan en la longitud de la subcadena – 1

## **Controlar el tamaño de la población**

>**Nota**
>
>En está sección definiremos una estrategia para controlar el tamaño de la población en cada generación en el Algoritmo Génetico. Explicaremos el argumento del por qué de la estrategia seleccionada.

Originalmente nos planteamos un numero de población que permita una ejecución en un tiempo moderado, ya que, como el programa tiene una ejecución secuencial, cada individuo de la población deberá ejecutar DBSCAN y esperar las métricas de evaluación para asignarle un valor fitness al individuo, es por esto que la ejecución de DBSCAN debe ser eficiente y moderadamente rápida. Dado que si elegimos individuos de más para la población podría darse el caso de que cada individuo requiere un tiempo de ejecución muy alto lo cual ocasionaría que el programa no pudiera terminar en un tiempo adecuado para la entrega de este proyecto.

Para determinar las estrategias que controlen el tamaño de la población se establecieron las siguientes reglas:

Selección por ruleta con probabilidades distribuidas.
* Se asigna un mayor peso en la ruleta a los padres con mejor fitness.
* Se escogió una población de 50 individuos.
* El tamaño de la población se mantiene en todas las generaciones 
(iteraciones).
* Se selecciona 20 parejas las cuales crearan 2 hijos cada una.
* Se crearán 40 hijos.
* Se añadirán 10 individuos aplicando elitismo de la población anterior.
* Si existieran hijos repetidos, el elitismo se extiende a más de los 10 mejores 
individuos para mantener un tamaño de población fijo en 50.
* Con eso se conformarán la nueva población de 50 individuos.
* Se aplica mutación a un 5% de los hijos.
* Se evaluarán los individuos que aún no tengan su valor de la función 
fitness.
* La nueva población pasa a sustituir a la población original.
* Se repite el todo desde el inicio, pero con la nueva población.

A continuación, se explicará a detalle cada uno de los puntos mencionados anteriormente.

**Selección por ruleta con probabilidades distribuidas y se asigna un mayor peso en la ruleta a los padres con mejor fitness.**

Para asignarle un peso dentro de la ruleta de selección a cada individuo se utiliza la siguiente formula:

$$ Pr(h_i) = \frac{Fitness(h_i)}{\sum_{j = 1}^P Fitness(h_j)}$$

El peso de cada individuo es el resultado de su valor fitness dividido entre la sumatoria de todos los valores fitness de todos los individuos, esto tiene sentido porque si el individuo tiene un fitness grande el resultado de la división aun será grande con respecto a un individuo con un fitness pequeño. Esto garantiza que cada individuo tendría un valor representativo porcentualmente dentro de la ruleta, es decir, la escala de la ruleta estaría dada de 0 a 1.

Por ejemplo: si un individuo tiene un fitness de 100 y la suma total de todos los fitness de todos los individuos es de 200, esto quiere decir que el individuo con un fitness de 100 estaría con un peso de 0.5 (50%) representado en la ruleta.Por consiguiente, este individuo tiene una alta probabilidad de reproducirse.

La ronda de selección por ruleta permite que los mejores individuos sean elegidos con una mayor probabilidad, pero al mismo tiempo permite a todos individuos ser elegidos, lo cual puede ayudar a mantener la diversidad de la población.

Ilustrando con algunos ejemplos, veremos el funcionamiento de la ruleta de selección considerando valores ficticios para 6 individuos.

En este ejemplo se muestra a 6 individuos con su relevancia en la ruleta de acuerdo con el fitness obtenido, si el fitness es mejor entonces tendrán más peso dentro de la ruleta.

**Indv 1** | **Indv 2** | **Indv 3**  | **Indv 4** | **Indv 5** | **Indv 6**
--- | --- | --- | --- | --- | ---
25 % |10 % | 15 % | 25 % | 10 % | 15 %

Podemos observar que los individuos 1 y 4 tienen más probabilidad de formar parejas ya que tienen el mismo porcentaje de ocurrencia dentro de la ruleta. Seguidos de estos están los individuos 3 y 6 con un porcentaje de 15 % y finalmente los individuos 2 y 5 son los individuos más rezagados. Afortunadamente la ruleta por selección realiza un proceso de giro aleatorio para seleccionar a las parejas, esto le da una oportunidad a los individuos con peor porcentaje para que puedan reproducirse si son seleccionados. Tomando en cuenta el ejemplo 1 solo ocuparemos 2 parejas, por lo cual solo 4 individuos serán 
seleccionados para cruce, si bien es cierto que tiene mayor oportunidad los individuos de mayor porcentaje de ocurrencia los individuos de menor porcentaje aún tienen una oportunidad.

**Indv 1** | **Indv 2** | **Indv 3**  | **Indv 4** | **Indv 5** | **Indv 6**
--- | --- | --- | --- | --- | ---
19 % | 15.5 % | 17.5 % | 13 % | 21 % | 14 %

**Se escogió una población de 50 individuos y el tamaño de la población se mantiene en todas las generaciones (iteraciones)**

El poder de cómputo de nuestras computadoras no fue capaz de procesar más de 160,000 instancias con el algoritmo DBSCAN después de este número podían sucedernos dos cosas: la memoria se agotaba o el tiempo de ejecución eran excesivamente alto por individuo. Esto era un problema en dos formas porque, por una parte, si la memoria se agotaba podría causar que el programa se terminara sin evaluar a la población completa. Pero por otra parte si el programa DBSCAN tarda un tiempo excesivo por cada individuo, haciendo inalcanzable la ejecución cómprela del algoritmo genético. Esto es un problema porque si el programa después de todas las evaluaciones resulta construir un modelo de clusters ineficientes, no tendríamos tiempo de hacer los ajustes necesarios al algoritmo genético para otra prueba.

Encontramos que 50 individuos por generación daban un suficiente poder de expresividad para representar las posibles combinaciones que potenciarían al algoritmo DBSCAN por cada generación.

El valor de 50 individuos se debe mantener en todas las generaciones ya que cuando se aplique ruleta de selección para elegir parejas, el tamaño de las parejas también deberá mantenerse constante en un numero de 20 parejas. Si la población es menor a 50 individuos podría correr el riesgo de que el número de parejas no pueda ser completado. Es por esto por lo que establecimos un mecanismo para controlar que el tamaño de la población sea fijo, así como para garantizar que todos los individuos sean únicos.

**Creación de los Hijos y Elitismo.**

Una vez que la ruleta de selección ha escogido a las 20 parejas, estas iniciaran el proceso de cruce donde cada pareja creara a dos hijos. En el proceso de cruce existe una posibilidad de que los hijos sean idénticos (gemelos) , pero solo uno de los hijos será añadido a la nueva población, este proceso de que aparezcan gemelos es muy poco probable, pero cuando sucede puede causar que la cantidad total de hijos sea menor a la esperada de 40, es aquí donde surge el concepto de elitismo, este método sirve para mantener a los mejores individuos de la población anterior, cuando el número de hijos se mantiene constante en 40 el elitismo solo añadirá a los mejores 10 individuos de la población anterior, pero si los hijos son menores a 40 el elitismo tendrá que subir la cifra para completar la cantidad fija de 50. Como se mencionó anteriormente es muy poco probable que la cantidad de hijos sea menor a 40, pero cuando sucede el método de elitismo estará listo para buscar a los mejores de la población anterior a fin de garantizar una población constante de 50 individuos únicos.

Nuestro algoritmo genético debe garantizar que no sólo seleccione de entre lo mejor que se ha encontrado, sino procurar encontrar mejores individuos. En la estrategia de selección normalmente se incluye un elemento extra que sirve como una fijación. Si sólo se hace selección forzando que sea más probable elegir al mejor individuo de la población, pero sin asegurarlo, es posible que este individuo se pierda y no forme parte de la siguiente generación. Para evitar lo anterior se fuerza la selección de los mejores individuos de la generación para pasar intactos a la siguiente. A esta estrategia se le denomina elitismo y puede ser generalizada especificando que permanezcan en la población los mejores individuos de las pasadas generaciones. Para nuestro caso el elitismo siempre es mayor o igual a 10, el número dependerá la poca probabilidad de que existan gemelos en los hijos, ya que si hay gemelos la cantidad de individuos únicos será menor a 40.

Es importante mencionar que el algoritmo genético siempre ejecuta el elitismo en cada generación. Lo cual garantiza que las generaciones no se quedaran estancadas o en el peor de los casos disminuya la calidad de los individuos. El elitismo provee de una oportunidad para que la población pueda mejorar su calidad generación tras generación.

**Se aplica mutación a los hijos, se evalúa a la población sin fitness y se genera a la nueva población.**

La nueva población está compuesta por los hijos creados más los individuos escogidos por elitismo, siempre garantizando un tamaño constante de 50 individuos en la población, como los individuos elegidos por elitismo ya cuentan con una evaluación fitness no es requerido que se intente aplicar un factor de mutación sobre ellos ya que como se mencionó en el punto donde se enfoca sobre la mutación, una mutación aplicada en los mejores individuos tiene más posibilidad de producir un resultado peor en su evaluación fitness que de poder mejorarla, es por esto que se decidió aplicar un factor de mutación sobre los nuevos individuos, esto puede potenciar a un porcentaje bajo de los hijos a mejorar en su evaluación fitness. Como el porcentaje de mutación debe ser muy pequeño ya no es común encontrar altos rangos de mutación, se decidió que el porcentaje de mutación estaría aplicado para un 5% de los hijos de la población lo cual garantiza que solo 2 hijos muten.

Una vez que se estableció el porcentaje de mutación para los hijos y se eligieron a los hijos a mutar (aleatoriamente). Se procede a aplicar la evaluación de la función fitness para obtener su puntuación.

Cuando se tienen a los mejores individuos elegidos por elitismo y los hijos evaluados, estos se unen para conformar a la nueva población. Es así como la anterior población pasa a ser sustituida por esta.

## **Operador de mutación**

Después de los cruces se debe de asignar un factor de mutación, se asigna un porcentaje bajo tal que solo muy pocos de los individuos reciban la mutación, eneste caso, nuestro porcentaje de mutación seleccionado fue de un 5% , el factor de mutación será uniforme ya que a priori no conocemos el mejor resultado, se ha encontrado en diversos artículos que las mutaciones uniformes pueden garantizaruna variabilidad correcta en los individuos mutados ya que inicialmente no conocemos el mejor resultado posible y tratar de darle un enfoque exclusivo de individuos a la mutación podría ser contraproducente. La mutación uniforme garantiza que todos los individuos tienen la misma posibilidad de mutar, se podría pensar que si damos enfoque a los individuos con peor evaluación para mutar estos eventualmente tendrían que mejorar, el problema es que la mutación dentro de la cadena de bits se produce aleatoriamente cambiando un solo bit, este ajuste podría determinar un cambio completamente drástico en el individuo mutado ya que tanto puede empeorar el resultado como lo pueden mejorar. Invariablemente si mutamos un individuo que ya tenía un fitness bajo, es posible que este de igual forma no se reproduzca y además, por el factor de elitismo este individuo no pasaría a la siguiente generación, por consiguiente el factor de mutación se desaprovecharía, ahora viendo el panorama contrario, el hecho de que existiera un enfoque especifico solamente para los mejores fitness es de igual forma contraproducente puesto que si el fitness ya representa un buen valor no tendría sentido generar un factor de mutación en estos individuos porque es más probable que altere su cadena de bits ocasionando un fitness menor al que ya tenía, como es un solo bit el que será mutado, el efecto de alterarlo en una cadena de bits que ya tiene un buen resultado puede generar con más posibilidad un resultado menor.

Es así como la mutación uniforme garantiza que todos los individuos tengan la misma posibilidad de ser seleccionados mientras no se haya cumplido el porcentaje de individuos admitidos para la mutación.

Considerando que existirá un criterio de elitismo que rescatara a los mejores 10 individuos de la población anterior y los incluirá en la nueva población con los 40 hijos creados, nuestro factor de mutación ya no debería ser aplicable sobre los 10 individuos que ya presentaron los mejores fitness de la población anterior, es así como el factor de mutación solo será aplicable siempre en los hijos generados. Considerando que la población de hijos siempre está regulada para que sean exclusivamente 40 y tomando en cuenta que el factor de mutación siempre deberá ser 5% esto genera que la cantidad de individuos a mutar sean 2.

Esto producirá finalmente a la nueva población conformada por 50 individuos, los 10 mejores de la población anterior, 38 hijos sin alteraciones y 2 hijos sometidos a mutación.

## **Resultados**

>**Nota**
>
> Deacuerdo a un análisis empírico encontramos los parámetros que optimizan los resultados del cluster para DBSCAN. A continuación se mostrarán diversos resultados a través de gráficos, estadísticas y gráficas, donde podemos observar la mejora en el ajuste de los clusters. **A priori no conocemos el mejor ajuste de parámetros en términos de clusters**

A continuación, se muestran los resultados obtenidos ejecutando el algoritmo genético descrito en secciones anteriores (mostrando los atributos promedio entre los individuos pertenecientes a una generación).

![Grafica1](https://user-images.githubusercontent.com/115047831/216021069-c349d8f5-a0e0-41a3-a4e3-f6d1983a7521.PNG)

*Gráfica 1 Comportamiento del promedio de épsilon respecto al avance de generaciones*

Como se pude observar en la gráfica 1 los valores de épsilon que producen mejores resultados tienden a colocarse a un rango entre 13 y 14.2, mientras que los valores de puntos mínimos que produce mejores resultados según la función fitness se encontraron entre 970 y 1000.

![Grafica2](https://user-images.githubusercontent.com/115047831/216022080-c40f2619-3879-4c8e-8f7e-c269a4425d50.PNG)

*Gráfica 2 Comportamiento del promedio de los puntos mínimos respecto al avance de generaciones*

Finalmente podemos comprobar por los resultados mostrados en la **gráfica 3** tanto que el algoritmo genético funciono de forma adecuada produciendo cada vez generaciones con mejores resultados promedio (los individuos de una generación recibían una mejor calificación), como que cada vez se mantenían más estables estas mejoras.

![Grafica3](https://user-images.githubusercontent.com/115047831/216022474-429f42d6-7366-4a30-9cea-341aec76df35.PNG)

*Gráfica 3 Comportamiento del promedio del fitness respecto al avance de generaciones*

Adicionalmente se muestra **(grafica 4)** la relación entre ambos hiperparámetros y el desempeño que tenían, siendo cada uno de los puntos una generación, se puede observar la tendencia en generaciones más evolucionadas.

![Grafica4](https://user-images.githubusercontent.com/115047831/216023255-51a2d4a5-d9f3-4d44-87bb-8fd78e6db358.PNG)

*Gráfica 4 Comportamiento promedio de individuos respecto a los valores de hiperparámetros por generación*

A continuación, se muestra la evolución del algoritmo genético a través del comportamiento de individuos en concreto (los mejores de su generación).

![Grafica5](https://user-images.githubusercontent.com/115047831/216023920-dbb471fb-6516-4278-9c6d-671ade01f9c9.PNG)

*Gráfica 5 Set de datos completo*

Resultados de aplicar DBCAN al set de datos con los parámetros producidos por las mejores hipótesis según su generación:

**Generación 1:**

* E = 15.4
* Puntos mínimos = 964
* F = 29.451

![Grafica6](https://user-images.githubusercontent.com/115047831/216025005-210632be-8cb9-47fa-a2d8-cd0299ac95db.PNG)

*Gráfica 6 Clusters producidos por DBSCAN a partir de hiperparámetros de mejor hipótesis generación 1*

**Generación 2:**
* E = 11.7
* Puntos mínimos = 482
* F = 31.467

![Grafica7](https://user-images.githubusercontent.com/115047831/216025740-ec0084a9-10e6-436c-924c-2a36e86fa994.PNG)

*Gráfica 7 Clusters producidos por DBSCAN a partir de hiperparámetros de mejor hipótesis generación 2*

**Generación 6:**

* E = 14.2
* Puntos mínimos = 1018
* F = 32.506

![Grafica8](https://user-images.githubusercontent.com/115047831/216026585-b86fc64c-53bd-4b98-b4f7-31fcc057ed70.PNG)

*Gráfica 8 Clusters producidos por DBSCAN a partir de hiperparámetros de mejor hipótesis generación 6*

**Generación 30:**

* E = 14.3
* Puntos mínimos = 1009
* F = 32.558

![Grafica9](https://user-images.githubusercontent.com/115047831/216027360-53a6cb52-3d31-4876-8d7d-6175ada6e683.PNG)

*Gráfica 9 Clusters producidos por DBSCAN a partir de hiperparámetros de mejor hipótesis generaciones 30 a 40*

Resulta relevante resaltar que es justamente este individuo (el mejor evaluado de la generación 30) que se mantuvo como la mejor hipótesis hasta la última generación.