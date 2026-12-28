---
title: "03 · Bifurcaciones"
layout: default
nav_order: 3
permalink: /una-dimension/bifurcaciones/
parent: "01 · Dinámica en una dimensión"
---
# 03 · Bifurcaciones: cuando un parámetro cambia el comportamiento

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 11.

**Requisitos previos:** clases 01 y 02; resolver una ecuación de segundo grado.

**Herramientas:** papel, lápiz y calculadora; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 7 presentan las tres bifurcaciones básicas y las aplican a un modelo de pesca; dibuja a mano cada diagrama antes de leer cómo es. La sección 8 es una lectura de James Clerk Maxwell, que en 1873 explicó con palabras, mejor que casi nadie, por qué existen puntos en los que una causa diminuta produce un efecto enorme. Las secciones 9 a 11 profundizan: por qué casi todas las bifurcaciones de una dimensión se parecen a uno de tres modelos, qué es la histéresis y cómo se puede detectar que un sistema se acerca a un colapso antes de que ocurra. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Explicar qué es una bifurcación y por qué importa en sistemas reales.
- Reconocer tres bifurcaciones básicas: silla-nodo, transcrítica y tridente.
- Dibujar un diagrama de bifurcación, con los puntos fijos en función del parámetro.
- Calcular el umbral de un colapso en un modelo de pesca.
- Explicar el **cuello de botella**: por qué el sistema se vuelve lento justo después de una bifurcación.
- Calcular cuánto dura el paso por un cuello de botella y cómo depende de la distancia a la bifurcación.
- Reducir un modelo concreto a su **forma normal** cerca de una bifurcación.
- Explicar la **histéresis** y por qué un sistema no siempre regresa por el mismo camino.
- Medir la **ralentización crítica**, la señal de que un sistema se acerca a un punto de inflexión.
- Leer el ensayo de Maxwell sobre los puntos singulares y relacionarlo con la estabilidad y las bifurcaciones.

## 1. Intuición: cambios suaves, efectos bruscos

Casi todo sistema dinámico depende de un **parámetro**: cuánto se pesca en un lago, qué corriente se inyecta a una neurona, qué tan fuerte es una conexión. Muchas veces, mover un poco el parámetro mueve un poco los puntos fijos y nada más. Pero hay valores especiales en los que un cambio pequeño crea o destruye puntos fijos o cambia su estabilidad. Esos cambios cualitativos se llaman **bifurcaciones**.

Las bifurcaciones explican por qué algunos sistemas colapsan de golpe: un lago que pasa de agua clara a turbia, una pesquería que se agota o una neurona que empieza a disparar cuando la corriente pasa de cierto valor.

Conviene separar dos cosas que en la clase 01 iban juntas. El **estado** x cambia con el tiempo según la ecuación. El **parámetro** r, en cambio, se supone fijo durante cada simulación: es una perilla que alguien ajusta desde afuera, o algo que cambia mucho más despacio que el estado. La pregunta de esta clase no es cómo evoluciona x, sino cómo cambia la línea de fase entera cuando se gira la perilla. Para casi todos los valores de r, la línea de fase cambia de manera continua: los puntos fijos se mueven un poco y conservan su estabilidad. Los valores en los que esto falla son raros, aislados, y son los únicos en los que pasa algo interesante.

## 2. Silla-nodo: dos puntos fijos chocan y desaparecen

El ejemplo más simple es

$$
x' = r + x^2.
$$

Los puntos fijos son x\* = ±√(−r), que solo existen si r ≤ 0:

- Si r < 0, hay dos puntos fijos. Como f′(x) = 2x, el negativo es estable y el positivo es inestable.
- Si r = 0, los dos se juntan en x\* = 0.
- Si r > 0, no hay puntos fijos: x′ es siempre positiva y el estado crece sin parar.

En la **bifurcación silla-nodo**, un punto fijo estable y uno inestable chocan y se aniquilan. Es la forma más común de aparecer o desaparecer un equilibrio.

Fíjate en qué pasa con la derivada. En los dos puntos fijos, f′ vale ±2√(−r), y cuando r se acerca a 0 los dos valores se acercan a 0. Justo en la bifurcación, el punto fijo tiene derivada nula: ni atrae ni repele de manera lineal. Esa es la marca de toda bifurcación de un punto fijo: f(x\*) = 0 y, además, f′(x\*) = 0. Es la situación en la que el método de la clase 01 para clasificar puntos fijos no decide, y por eso hay que mirar el término siguiente de la serie de Taylor.

## 3. Transcrítica y tridente

La **bifurcación transcrítica** aparece en x′ = rx − x². Siempre hay un punto fijo en 0 y otro en x\* = r. Cuando r cruza 0, los dos se cruzan e intercambian su estabilidad. Es típica de poblaciones: el 0, la extinción, siempre es un equilibrio, y deja de ser estable cuando la tasa de crecimiento r se vuelve positiva.

La **bifurcación tridente** aparece en sistemas con simetría, por ejemplo

$$
x' = rx - x^3.
$$

Para r < 0 el único punto fijo es 0 y es estable. Para r > 0, el 0 se vuelve inestable y nacen dos puntos fijos estables en ±√r. El diagrama tiene forma de tridente. El sistema de la clase 01, x′ = x − x³, es el caso r = 1: el interruptor de dos estados nace en esta bifurcación.

La transcrítica y la tridente no son tan comunes como la silla-nodo, y la razón es instructiva. Las dos necesitan algo que obligue a un punto fijo a existir para todo valor del parámetro: en la transcrítica, que el 0 sea siempre un equilibrio, como la extinción en una población; en la tridente, la simetría que cambia x por −x. Si esa condición se rompe un poco, por ejemplo si llegan algunos inmigrantes a la población o si el sistema deja de ser perfectamente simétrico, la bifurcación se deshace en otras más simples. La sección 10 muestra qué pasa con la tridente cuando se rompe la simetría.

A la tridente de esta sección se le llama **supercrítica**, porque las ramas nuevas son estables. Existe también una versión **subcrítica**, x′ = rx + x³, en la que las ramas nuevas son inestables y existen para r < 0. Cuando r cruza 0, el punto fijo en 0 pierde su estabilidad y no queda ningún equilibrio estable cerca: el estado salta lejos. Las subcríticas son las peligrosas, porque no avisan con un cambio gradual.

## 4. El diagrama de bifurcación

Un **diagrama de bifurcación** pone el parámetro en el eje horizontal y los puntos fijos en el vertical, con línea continua los estables y punteada los inestables. Para la silla-nodo es una parábola acostada: la rama de abajo es continua, la de arriba es punteada, y se juntan en r = 0. A la derecha de ese punto no hay nada.

Para la transcrítica, el diagrama son dos rectas que se cruzan: el eje horizontal x\* = 0 y la diagonal x\* = r. Cada una es continua de un lado del cruce y punteada del otro. Para la tridente supercrítica, el eje horizontal es continuo hasta r = 0 y punteado después, y de ese punto salen dos ramas continuas en forma de parábola acostada, x\* = ±√r. Dibujar estos tres diagramas de memoria es un buen ejercicio, porque casi cualquier diagrama de bifurcación de una dimensión se arma pegando pedazos de ellos.

## 5. Ejemplo a mano: cuánto se puede pescar

Retoma el modelo de la clase 01, con la población escalada para que la capacidad del lago valga 1 y h la cantidad que se pesca por unidad de tiempo:

$$
x' = x(1 - x) - h.
$$

Los puntos fijos cumplen x² − x + h = 0, así que

$$
x^* = \frac{1 \pm \sqrt{1 - 4h}}{2}.
$$

- Con h = 0.2: x\* = 0.276, inestable, y x\* = 0.724, estable. La población se mantiene en 0.724.
- Con h = 0.25: el discriminante es cero y los dos se juntan en x\* = 0.5.
- Con h > 0.25: no hay puntos fijos y la población se extingue, empiece donde empiece.

Es una silla-nodo con h como parámetro. La lección para el manejo de recursos es dura: al subir la pesca de 0.2 a 0.25, la población estable solo baja de 0.724 a 0.5, nada alarmante, y un poco más allá desaparece de golpe. Además, regresar h a 0.2 después del colapso no la recupera si ya bajó del umbral inestable.

Hay una cuenta que hace la lección todavía más concreta. La cosecha por unidad de tiempo es h, y se puede mantener indefinidamente mientras exista el punto fijo estable. El máximo es h = 1/4, que es justamente el crecimiento máximo de la población logística, alcanzado cuando la población está a la mitad de su capacidad. En la administración de pesquerías, a esa cantidad se le llama **rendimiento máximo sostenible**. El problema es que ese máximo está exactamente en la bifurcación: una política que intente cosecharlo deja la pesquería en el borde del colapso, sin ningún margen para una mala temporada o un error en la estimación de la población.

## 6. El cuello de botella

Justo después de una silla-nodo, el punto fijo ya no existe, pero la velocidad cerca de donde estaba es muy pequeña. El estado pasa por ahí muy despacio, como si el punto fijo dejara un **fantasma**. Con h = 0.26, una población que empieza en 0.9 tarda unas 27 unidades de tiempo en extinguirse, casi todo ese tiempo cerca de x = 0.5. El tiempo de paso crece como 1/√(h − 1/4): cuanto más cerca de la bifurcación, más lento. Esto hace que los colapsos sean engañosos, porque al principio parece que nada malo pasa.

La fórmula del tiempo de paso se puede obtener con una cuenta corta. Cerca de x = 1/2, escribe y = x − 1/2. Entonces x(1 − x) = 1/4 − y², y la ecuación se convierte en

$$
y' = -\left(h - \tfrac{1}{4}\right) - y^2.
$$

Llama μ = h − 1/4 a la distancia a la bifurcación. La ecuación y′ = −(μ + y²) se resuelve separando variables, y el tiempo que tarda y en ir desde muy arriba hasta muy abajo es

$$
T = \int_{-\infty}^{\infty} \frac{dy}{\mu + y^2} = \frac{\pi}{\sqrt{\mu}}.
$$

Con h = 0.26, μ = 0.01 y T = 10π, unas 31 unidades de tiempo. La simulación desde 0.9 hasta 0 da unas 27, un poco menos, porque no empieza ni termina infinitamente lejos; casi todo el tiempo se pasa cerca de y = 0, donde la velocidad es mínima. Si μ se divide entre 4, el tiempo se duplica, y si se divide entre 100, se multiplica por 10. Por eso, muy cerca de la bifurcación, el colapso puede tardar más que cualquier período de observación.

## 7. Ejemplo en Python sin dependencias

El código recorre valores del parámetro, busca los puntos fijos y marca cada uno con E si es estable o I si es inestable. Al final busca con bisección la pesca más grande con la que la población sobrevive.

```python
def biseccion(f, a, b, tol=1e-12):
    fa = f(a)
    for _ in range(200):
        m = (a + b) / 2
        fm = f(m)
        if fm == 0 or (b - a) / 2 < tol:
            return m
        if (fa < 0) == (fm < 0):
            a, fa = m, fm
        else:
            b = m
    return (a + b) / 2

def puntos_fijos(f, a, b, n=2000):
    raices = []
    h = (b - a) / n
    for i in range(n):
        x0, x1 = a + i * h, a + (i + 1) * h
        if f(x0) == 0:
            raices.append(x0)
        elif f(x0) * f(x1) < 0:
            raices.append(biseccion(f, x0, x1))
    return raices

def derivada(f, x, h=1e-6):
    return (f(x + h) - f(x - h)) / (2 * h)

def diagrama(familia, parametros, a=-3.0013, b=3.0007):
    for r in parametros:
        f = familia(r)
        fila = []
        for p in puntos_fijos(f, a, b):
            marca = "E" if derivada(f, p) < 0 else "I"
            fila.append(f"{round(p, 3) + 0.0:.3f}{marca}")
        print(f"r = {r:5.2f}:", ", ".join(fila) or "sin puntos fijos")

print("Silla-nodo: x' = r + x^2")
diagrama(lambda r: (lambda x: r + x * x), [-1.0, -0.25, 0.25])
# r = -1.00: -1.000E, 1.000I
# r = -0.25: -0.500E, 0.500I
# r =  0.25: sin puntos fijos

print("Tridente: x' = r x - x^3")
diagrama(lambda r: (lambda x: r * x - x**3), [-1.0, 1.0, 4.0])
# r = -1.00: 0.000E
# r =  1.00: -1.000E, 0.000I, 1.000E
# r =  4.00: -2.000E, 0.000I, 2.000E

def pesca(h):
    return lambda x: x * (1 - x) - h

def sobrevive(h, x0=0.9, dt=0.01, t_final=200):
    f = pesca(h)
    x = x0
    for _ in range(int(t_final / dt)):
        x += dt * f(x)
        if x <= 0:
            return False
    return True

a, b = 0.0, 1.0
for _ in range(30):
    m = (a + b) / 2
    if sobrevive(m):
        a = m
    else:
        b = m
print("pesca crítica aprox.", round(a, 3))
# pesca crítica aprox. 0.25
```

La simulación encuentra el mismo umbral que la fórmula. Si aumentas mucho el tiempo de simulación, el valor se acerca todavía más a 0.25; con poco tiempo, el cuello de botella engaña a la simulación y parece que la población sobrevive con un poco más de pesca.

Esta última observación tiene una consecuencia práctica. Con `t_final = 200`, la simulación declara que sobrevive cualquier pesca cuyo cuello de botella dure más de 200 unidades de tiempo. Por la fórmula de la sección 6, eso pasa cuando π/√μ es mayor que 200, es decir, cuando μ es menor que unas 2.5 × 10⁻⁴. El umbral que encuentra el código es, por tanto, un poco mayor que 0.25, aunque al redondearlo a tres cifras no se nota. Si cambias `t_final` a 50, la diferencia sí aparece.

## 8. Lectura: Maxwell, sobre los puntos singulares

**Contexto.** James Clerk Maxwell, el físico escocés que unificó la electricidad, el magnetismo y la luz, fue también uno de los fundadores de la teoría de la estabilidad. En 1868 publicó un artículo sobre los reguladores de las máquinas de vapor, en el que analizó por primera vez con ecuaciones cuándo un mecanismo de control se estabiliza y cuándo empieza a oscilar. En 1873, ya profesor en Cambridge, leyó ante un pequeño club de discusión un ensayo con una pregunta larga: si el progreso de la física favorece la opinión del determinismo sobre la de la contingencia de los acontecimientos y la libertad de la voluntad. Maxwell no lo publicó; apareció en 1882, tres años después de su muerte, en la biografía que escribieron Lewis Campbell y William Garnett. Lo que sigue son fragmentos de la parte en la que Maxwell habla de estabilidad. Léelos con la línea de fase y el diagrama de bifurcación en mente.

> Mucha luz puede arrojarse sobre algunas de estas cuestiones si se considera la estabilidad y la inestabilidad. Cuando el estado de las cosas es tal que una variación infinitamente pequeña del estado presente alterará solo en una cantidad infinitamente pequeña el estado en algún momento futuro, se dice que la condición del sistema, esté en reposo o en movimiento, es estable; pero cuando una variación infinitamente pequeña del estado presente puede producir una diferencia finita en el estado del sistema en un tiempo finito, se dice que la condición del sistema es inestable.
>
> Es manifiesto que la existencia de condiciones inestables hace imposible la predicción de los acontecimientos futuros, si nuestro conocimiento del estado presente es solo aproximado, y no exacto.
>
> [...] En el curso de esta vida mortal, nos encontramos con mayor o menor frecuencia sobre una divisoria de aguas, física o moral, en la que una desviación imperceptible basta para determinar a cuál de los dos valles descenderemos.
>
> — Maxwell, ensayo del 11 de febrero de 1873, en Campbell y Garnett, *The Life of James Clerk Maxwell*, 1882, pp. 440-441 (traducción propia desde el inglés)

Más adelante, Maxwell distingue la versión metafísica del determinismo de la versión física:

> El axioma físico que tiene un aspecto parecido es "que de antecedentes semejantes se siguen consecuentes semejantes". Pero aquí hemos pasado de la igualdad a la semejanza, de la exactitud absoluta a una aproximación más o menos burda. Hay ciertas clases de fenómenos, como he dicho, en las que un pequeño error en los datos solo introduce un pequeño error en el resultado. [...] El curso de los acontecimientos en estos casos es estable.
>
> [...] En todos estos casos hay una circunstancia común: el sistema tiene una cantidad de energía potencial que es capaz de transformarse en movimiento, pero que no puede empezar a transformarse hasta que el sistema alcance cierta configuración, para llegar a la cual hace falta un gasto de trabajo que en ciertos casos puede ser infinitamente pequeño, y que en general no guarda ninguna proporción definida con la energía que se desarrolla como consecuencia. Por ejemplo, la roca que la helada ha soltado y que queda en equilibrio sobre un punto singular de la ladera de la montaña, la pequeña chispa que enciende el gran bosque, la pequeña palabra que lanza al mundo a la guerra, el pequeño escrúpulo que impide a un hombre hacer su voluntad, la pequeña espora que arruina todas las papas [...]. Toda existencia por encima de cierto rango tiene sus puntos singulares: cuanto más alto el rango, más tiene. En estos puntos, influencias cuya magnitud física es demasiado pequeña para que un ser finito la tome en cuenta pueden producir resultados de la mayor importancia.
>
> — Maxwell, ensayo de 1873, pp. 442-443 (traducción propia)

**Preguntas guía.**

1. Compara la definición de estabilidad de Maxwell con la de la clase 01. ¿Habla Maxwell de la estabilidad de un punto fijo o de algo más general?
2. La "divisoria de aguas" entre dos valles, ¿a qué objeto de la línea de fase de x′ = x − x³ corresponde? ¿Qué son los dos valles?
3. Maxwell dice que el principio "de causas iguales, efectos iguales" no sirve en un mundo donde nada pasa dos veces, y lo cambia por "de causas semejantes, efectos semejantes". ¿Qué propiedad de un sistema garantiza el segundo principio, y dónde falla?
4. Toma cada ejemplo de Maxwell (la roca, la chispa, la palabra, la espora) y decide si se parece más a un estado cerca de un punto fijo inestable o a un sistema cerca de una bifurcación, donde un cambio pequeño del parámetro destruye un equilibrio.
5. Maxwell afirma que el número de casos inestables crece muy rápido con el número de variables. ¿Qué te sugiere esto sobre los sistemas de más de una dimensión que verás en los módulos siguientes?

**Comentario.** La definición de Maxwell es más general que la de la clase 01, y es casi la que se usa hoy. No habla solo de puntos fijos, sino de cualquier movimiento: una condición es estable si una perturbación infinitamente pequeña produce, en el futuro, un cambio infinitamente pequeño, e inestable si una perturbación infinitamente pequeña puede producir un cambio finito en un tiempo finito. Para un punto fijo de un flujo en la recta, eso coincide con el signo de la derivada. Pero Maxwell también la aplica a trayectorias en movimiento, y esa extensión es la que, unas décadas después, el matemático ruso Aleksandr Liapunov convirtió en una teoría rigurosa.

La divisoria de aguas es exactamente el punto fijo inestable de x′ = x − x³. Los dos valles son las cuencas de atracción de −1 y de 1: todo estado a la izquierda de 0 termina en −1, todo estado a la derecha termina en 1, y el 0 separa los dos destinos. Una desviación imperceptible del 0 decide a qué valle se cae. La imagen de Maxwell es más precisa de lo que parece: si piensas en la función potencial de la clase 01, la línea de fase es literalmente un paisaje con dos valles y una loma, y el estado se mueve cuesta abajo.

El paso de la igualdad a la semejanza es el centro del ensayo. "De causas iguales, efectos iguales" es lo que garantiza la unicidad de las soluciones, y es verdadero para cualquier ecuación suave, pero inútil en la práctica, porque nunca se conoce un estado con exactitud. "De causas semejantes, efectos semejantes" es una afirmación sobre la estabilidad, y es falsa justo en los puntos singulares de Maxwell. En una dimensión, esos puntos son pocos: los puntos fijos inestables y los valores del parámetro donde ocurre una bifurcación. Por eso un flujo en la recta es casi siempre predecible, y Maxwell tiene razón cuando dice que los puntos singulares son aislados y forman una fracción despreciable del curso de las cosas.

Los ejemplos de Maxwell se reparten entre las dos clases de punto singular. La roca en equilibrio sobre la ladera es un estado sobre un punto fijo inestable: cualquier empujón, por pequeño que sea, la hace rodar. La chispa que enciende el bosque se parece más a un umbral, como el de la pesca o el del efecto Allee de la clase 01: el bosque seco está cerca de una configuración en la que una cantidad pequeña de energía libera una cantidad enorme. Y la espora que arruina las papas, probablemente una alusión a la plaga que causó la gran hambruna de Irlanda en la década de 1840, es un caso en el que un agente minúsculo empuja un sistema más allá de un punto de no retorno. El rasgo común, como dice Maxwell, es que el trabajo necesario para cruzar el umbral no guarda ninguna proporción con la energía que se libera después.

La última pregunta mira hacia adelante. En una dimensión, una trayectoria solo puede ir hacia arriba o hacia abajo, y los puntos singulares son puntos aislados. En dos dimensiones aparecen sillas con direcciones estables e inestables, ciclos, y regiones enteras donde las trayectorias se separan, y en tres dimensiones aparece el caos, en el que la inestabilidad de Maxwell no está en un punto, sino en todas partes. La clase 04 y su lectura de Poincaré empiezan a contar esa historia.

## 9. Formas normales: por qué siempre las mismas tres

Las ecuaciones de las secciones 2 y 3 parecen escogidas a propósito por su sencillez, pero hay una razón más profunda para estudiarlas. Cerca de una bifurcación, casi cualquier flujo en la recta se parece a uno de esos modelos, después de un cambio de variables. Por eso se les llama **formas normales**.

El argumento usa la serie de Taylor. Supón que en el valor del parámetro r = r₀ el sistema x′ = f(x, r) tiene un punto fijo x₀ con f′(x₀) = 0, la condición de bifurcación de la sección 2. Desarrolla f alrededor de ese punto, con y = x − x₀ y μ = r − r₀:

$$
f(x, r) \approx a\,\mu + b\,y^2 + \cdots,
$$

donde a es la derivada de f respecto del parámetro y b es la mitad de la segunda derivada respecto de x, las dos evaluadas en el punto de bifurcación. Los términos de orden 0 y 1 en y desaparecen, porque f y su derivada valen 0 allí. Si a y b no son cero, cambiando las escalas de y, de μ y del tiempo se llega a y′ = μ ± y², que es la silla-nodo. Esta es la situación **genérica**: la que ocurre a menos que algo fuerce que a o b se anulen.

Ya viste un ejemplo en la sección 6: el modelo de pesca se convierte exactamente en y′ = −μ − y² con y = x − 1/2 y μ = h − 1/4. Los casos no genéricos producen las otras dos formas. Si f(0, r) = 0 para todo r, porque el 0 siempre es un equilibrio, entonces a = 0, el término dominante en μ es μy, y se llega a la transcrítica y′ = μy − y². Si además el sistema es simétrico, f(−x, r) = −f(x, r), entonces todos los términos pares desaparecen y se llega a la tridente y′ = μy ∓ y³. La lección es que, en una dimensión, no hay que memorizar un catálogo infinito de bifurcaciones: basta con tres, y con saber reconocer qué condición del modelo produce cada una.

## 10. Histéresis y bifurcaciones imperfectas

Toma el sistema de la clase 01 y añádele un parámetro que rompe la simetría:

$$
x' = r + x - x^3.
$$

El parámetro r empuja el estado en una dirección. Si r = 0, se recupera el interruptor con estados en ±1. Si r crece, el estado de la derecha sube y el de la izquierda también, hasta que en cierto valor el punto estable de la izquierda choca con el inestable del centro y los dos desaparecen en una silla-nodo. Para encontrar ese valor, se pide que f y f′ se anulen a la vez: f′(x) = 1 − 3x² = 0 da x = ±1/√3, y entonces r = x³ − x vale ±2/(3√3), unos ±0.385. Para r entre −0.385 y 0.385 hay tres puntos fijos, dos estables y uno inestable; fuera de ese intervalo hay uno solo.

Ahora imagina que r cambia muy despacio, más despacio que la dinámica de x. Empieza en r = −1, con el estado en el único equilibrio, cerca de −1.32, y sube r poco a poco. El estado sigue la rama de abajo, que se mueve hacia la derecha, hasta que en r = +0.385 esa rama desaparece. Entonces el estado salta a la rama de arriba. Si ahora bajas r, el estado no vuelve a saltar en 0.385, porque la rama de arriba sigue existiendo: se queda arriba hasta r = −0.385, donde la rama de arriba desaparece y el estado cae a la de abajo. El camino de subida y el de bajada son distintos, y entre los dos queda un lazo. Este fenómeno se llama **histéresis**, de una palabra griega que significa quedarse atrás, y aparece en los imanes, en los termostatos, en la memoria de las células y en los ecosistemas.

La histéresis tiene una consecuencia práctica parecida a la del modelo de pesca. Para deshacer un salto no basta con devolver el parámetro al valor en el que ocurrió; hay que llevarlo mucho más allá, hasta la otra silla-nodo. Un lago que se volvió turbio cuando la contaminación pasó de cierto nivel no se aclara cuando la contaminación baja a ese nivel, sino solo cuando baja bastante más.

Este modelo también muestra lo que le pasa a la tridente cuando se rompe la simetría. Con r = 0 exacto, el sistema x′ = εx − x³, con un segundo parámetro ε, tiene una tridente en ε = 0. Con r pequeño pero distinto de cero, la tridente se rompe en una rama continua y una silla-nodo separada. Se dice que la bifurcación es **imperfecta**. En un experimento real, donde nunca hay simetría perfecta, lo que se observa es la versión imperfecta: un estado se elige de manera continua, y el otro aparece de golpe en una silla-nodo. Los dos parámetros juntos, r y ε, forman un diagrama con forma de cúspide, una de las figuras básicas de la llamada teoría de catástrofes.

## 11. Señales tempranas: la ralentización crítica

El ejercicio 6 de esta clase pregunta cómo detectar un colapso antes de que ocurra. La sección 2 ya contiene la respuesta. Cerca de un punto fijo estable, una perturbación pequeña decae como e^(f′(x\*) t), así que el tiempo de recuperación es 1 dividido entre el valor absoluto de f′(x\*). En una bifurcación, f′(x\*) se acerca a 0, y el tiempo de recuperación se hace infinito. Antes de la bifurcación, el equilibrio todavía existe y parece sano, pero se recupera cada vez más despacio de los empujones. A este fenómeno se le llama **ralentización crítica**.

En el modelo de pesca, el punto fijo estable es x\* = (1 + √(1 − 4h))/2 y la derivada allí es f′(x\*) = 1 − 2x\* = −√(1 − 4h). El tiempo de recuperación es 1/√(1 − 4h): vale 1 sin pesca, unos 2.2 con h = 0.2, 5 con h = 0.24 y casi 16 con h = 0.249. La población estable, en cambio, apenas cambia entre h = 0.2 y h = 0.24, de 0.72 a 0.6. Medir cuánto tarda el sistema en recuperarse es, por tanto, una manera mucho más sensible de saber que se acerca la bifurcación que medir dónde está.

En un sistema real nadie da empujones controlados, pero la naturaleza los da sola: el clima, las fluctuaciones de los nacimientos, el ruido de las mediciones. Cuando la recuperación se vuelve lenta, esos empujones se acumulan, y las mediciones del sistema se vuelven más variables y más parecidas a las del instante anterior. Un aumento de la varianza y de la autocorrelación en una serie de tiempo es, entonces, una posible señal de alerta. Esta idea ha sido estudiada con mucho detalle en ecología y en climatología desde la década de 2000, y se ha observado en experimentos de laboratorio con poblaciones de microorganismos y en registros del clima del pasado. Tiene límites importantes: no avisa en las transiciones causadas por un empujón grande, que no necesitan acercarse a ninguna bifurcación, y hace falta una serie de datos larga para distinguir la señal del ruido.

## 12. Ejercicios

1. Para x′ = r − x², encuentra los puntos fijos y su estabilidad. ¿Para qué valores de r existen?
2. Para x′ = rx − x², clasifica los puntos fijos con r = −1 y con r = 1. Explica en qué sentido "intercambian" la estabilidad.
3. En el modelo de pesca, ¿cuál es la población estable con h = 0.16?
4. Si el lago está en su equilibrio con h = 0.2 y una sequía baja la población a 0.25, ¿qué pasa?
5. Usa la función `diagrama` con x′ = r + x − x³ para r = −1, 0 y 1. ¿Cuántos puntos fijos hay en cada caso? ¿En qué valores de r crees que ocurre una silla-nodo?
6. ¿Por qué no se puede detectar un colapso inminente solo mirando que la población "va bien"? Responde con el cuello de botella.
7. En el modelo de pesca, haz el cambio de variable y = x − 1/2 y comprueba que la ecuación queda y′ = (1/4 − h) − y². ¿Qué forma normal es? ¿Qué papel hace 1/4 − h?
8. Calcula el tiempo de recuperación del equilibrio estable del modelo de pesca con h = 0.1, 0.2 y 0.24. ¿Por qué un administrador debería preocuparse más por ese número que por el tamaño de la población?
9. En x′ = r + x − x³, el estado está en la rama de abajo con r = −1. Se sube r despacio hasta 1 y después se baja despacio hasta −1. ¿En qué valores de r salta el estado, y hacia dónde? Dibuja el lazo.
10. Toma tres de los ejemplos de Maxwell en la lectura y, para cada uno, propón una variable de estado, un parámetro y la clase de punto singular: un estado sobre un punto fijo inestable o un parámetro cerca de una bifurcación.


## 13. Respuestas razonadas

1. x\* = ±√r, solo para r ≥ 0. Como f′(x) = −2x, el positivo es estable y el negativo es inestable. Es otra silla-nodo, ahora con los puntos fijos naciendo cuando r crece.
2. Los puntos fijos son 0 y r, y f′(x) = r − 2x. Con r = −1: en 0 la derivada vale −1, estable, y en −1 vale 1, inestable. Con r = 1: en 0 vale 1, inestable, y en 1 vale −1, estable. Los dos puntos fijos se cruzan en r = 0 y cada uno se queda con la estabilidad que tenía el otro.
3. x\* = (1 + √(1 − 0.64))/2 = (1 + 0.6)/2 = 0.8.
4. El umbral inestable con h = 0.2 es 0.276. Si la población baja a 0.25, queda por debajo del umbral y se extingue aunque la pesca no cambie.
5. Con r = −1 y r = 1 hay un solo punto fijo estable, cerca de −1.32 y de 1.32. Con r = 0 hay tres: −1 y 1 estables y 0 inestable. Las silla-nodo ocurren donde el punto inestable choca con uno de los estables. Eso pasa en r = ±2/(3√3) ≈ ±0.385, como puedes comprobar probando valores cercanos. Al variar r de un extremo a otro, el sistema salta de una rama a otra y no regresa por el mismo camino: eso se llama **histéresis**.
6. Antes de la bifurcación, la población estable baja poco, y después de ella, el estado pasa mucho tiempo cerca del fantasma del punto fijo, cambiando muy despacio. En los dos casos las mediciones parecen tranquilas. Por eso la investigación busca **señales tempranas de alerta**, como que el sistema tarde cada vez más en recuperarse de un empujón.
7. Con x = y + 1/2, x(1 − x) = (1/2 + y)(1/2 − y) = 1/4 − y², así que y′ = 1/4 − y² − h = (1/4 − h) − y². Es la forma normal de la silla-nodo, y′ = μ − y², con μ = 1/4 − h. Si μ > 0 hay dos puntos fijos, y = ±√μ, y si μ < 0 no hay ninguno: el parámetro 1/4 − h mide la distancia a la bifurcación, con el signo que dice de qué lado se está.
8. El tiempo es 1/√(1 − 4h): con h = 0.1, 1/√0.6, unos 1.29; con h = 0.2, unos 2.24; con h = 0.24, 5. El tamaño de la población estable baja solo de 0.89 a 0.6 en ese rango, pero el tiempo de recuperación casi se cuadruplica. Ese número avisa de la cercanía del colapso mucho antes que la población, y además dice cuánto tardará el lago en reponerse de una mala temporada.
9. Al subir r, el estado sigue la rama de abajo hasta r = 2/(3√3) ≈ 0.385, donde esa rama desaparece en una silla-nodo, y salta a la rama de arriba, cerca de x = 1.15. Al bajar r, se queda en la rama de arriba hasta r ≈ −0.385, donde salta a la rama de abajo, cerca de x = −1.15. El lazo es un paralelogramo curvo entre r = −0.385 y r = 0.385, recorrido en sentido contrario al de las agujas del reloj si r va en el eje horizontal y x en el vertical.
10. Hay varias respuestas razonables. La roca: el estado es su posición sobre la ladera y está sobre un punto fijo inestable, la cresta; cualquier perturbación decide a qué lado cae. La chispa en el bosque: el estado es la temperatura de una zona y el parámetro es qué tan seco está el bosque; el bosque seco está cerca de una bifurcación en la que el equilibrio sin fuego deja de tener margen, y una chispa basta para cruzar el umbral. La espora y las papas: el estado es la fracción de plantas sanas y el parámetro es la humedad o la densidad de los cultivos; cerca de la bifurcación, un agente pequeño empuja la población por debajo de un umbral de colapso, como en el efecto Allee.


## 14. Conexión con la investigación

Las bifurcaciones son el lenguaje con el que la neurociencia clasifica cómo empieza a disparar una neurona. Si al aumentar la corriente aparece una silla-nodo, la neurona puede disparar a frecuencias tan bajas como se quiera, porque el cuello de botella hace cada espiga lenta. Si aparece una bifurcación de Hopf, que veremos en el módulo 04, la neurona empieza a disparar de golpe con una frecuencia mínima. Esta clasificación viene de Hodgkin en 1948 y está desarrollada en el libro de Izhikevich citado abajo. En ecología y clima, las mismas ideas sirven para estudiar los **puntos de inflexión**, como el colapso de una pesquería o el deshielo de una capa de hielo.

En la neurociencia de la decisión, la histéresis de la sección 10 se usa para modelar la memoria de trabajo: una población de neuronas con dos estados, uno de actividad baja y otro de actividad alta, puede guardar un recuerdo después de que el estímulo desaparece, porque el estado no regresa por el mismo camino. Y en la climatología, la pregunta de si un componente del clima, como la circulación del océano Atlántico o la capa de hielo de Groenlandia, está cerca de una silla-nodo se estudia buscando ralentización crítica en las series de datos. Los resultados son discutidos, justamente por los límites que menciona la sección 11, pero muestran que las ideas de esta clase, nacidas en una línea, sirven para pensar sistemas enormes.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Campbell y Garnett, *The Life of James Clerk Maxwell*, en Project Gutenberg](https://www.gutenberg.org/ebooks/79044) — el ensayo de 1873 sobre el determinismo está en el capítulo XIV, "Last Essays at Cambridge" (inglés).

**Gratuitos**

- [Steven Strogatz, *Nonlinear Dynamics and Chaos*, clases en video](https://cosmolearning.org/courses/nonlinear-dynamics-chaos/) — las clases sobre la cuenta en un aro giratorio y el brote de insectos tratan bifurcaciones en una dimensión con ejemplos físicos y biológicos (inglés).

**Libros comerciales opcionales**

- Strogatz, *Nonlinear Dynamics and Chaos* — el capítulo 3 trata estas bifurcaciones, las formas normales, la bifurcación imperfecta y el modelo del brote de insectos, con su histéresis (inglés).
- Izhikevich, *Dynamical Systems in Neuroscience* — explica cómo las bifurcaciones deciden el tipo de disparo de una neurona (inglés).
- Scheffer, *Critical Transitions in Nature and Society* — un libro de divulgación técnica sobre los puntos de inflexión, la histéresis y las señales tempranas en ecología, clima y sociedad (inglés).
