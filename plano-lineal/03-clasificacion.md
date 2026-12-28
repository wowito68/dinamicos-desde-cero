---
title: "03 · La clasificación de los puntos fijos"
layout: default
nav_order: 3
permalink: /plano-lineal/clasificacion/
parent: "02 · Sistemas lineales en el plano"
---
# 03 · La clasificación de los puntos fijos: nodos, focos, sillas y centros

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 01 y 02 de este módulo, sobre todo el cálculo de valores propios con la traza y el determinante.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

La clase 02 dio un método para resolver cualquier sistema lineal del plano. Esta clase da algo más útil: una manera de saber cómo es el plano de fase sin resolver nada, con solo dos números de la matriz. El resultado es un mapa, el plano de la traza y el determinante, dividido en regiones, cada una con un tipo de dibujo. Son muy pocos tipos, y tienen nombres que se usan en toda la dinámica: sillas, nodos, focos y centros.

Las secciones 1 a 6 recorren el mapa región por región. Haz a mano los ejemplos antes de correr el código de la sección 7, que clasifica matrices automáticamente y mide qué tan comunes son los distintos tipos. La sección 8 es una lectura de Henri Poincaré, de 1881, donde los cuatro nombres aparecen por primera vez, en traducción propia desde el francés. Las secciones 9 a 12 se ocupan de los bordes del mapa, de por qué los centros son frágiles y de qué tanto se puede confiar en la clasificación lineal cuando el sistema no es lineal.

## Qué aprenderás

- Clasificar el punto fijo de un sistema lineal del plano a partir de su traza y su determinante.
- Dibujar el plano de la traza y el determinante e identificar sus regiones y fronteras.
- Reconocer en un dibujo una silla, un nodo, un foco y un centro, estables o inestables.
- Saber hacia qué dirección se acercan las trayectorias en un nodo y en qué sentido giran en un foco.
- Leer el texto de Poincaré de 1881 y relacionar sus cuatro casos con los valores propios.
- Explicar por qué las sillas, los nodos y los focos son robustos y los centros no.
- Saber cuándo la linealización decide el tipo de un punto fijo de un sistema no lineal y cuándo no.

## 1. Intuición: pocos dibujos posibles

Un sistema lineal del plano tiene cuatro números, las entradas de su matriz. Uno podría esperar que hubiera una variedad enorme de planos de fase. No es así. Lo que decide la forma del dibujo son los dos valores propios, y lo que decide los valores propios son dos combinaciones de las cuatro entradas: la traza τ = a + d y el determinante Δ = ad − bc. Dos matrices con la misma traza y el mismo determinante tienen el mismo tipo de dibujo, aunque esté girado o deformado.

Por eso todos los sistemas lineales del plano caben en un plano de dos dimensiones, con τ en un eje y Δ en el otro. Cada punto de ese plano es un tipo de comportamiento. Las fronteras entre los tipos son curvas sencillas: el eje Δ = 0, la semirrecta τ = 0 con Δ > 0, y la parábola τ² = 4Δ.

## 2. El mapa de la traza y el determinante

Los valores propios son las raíces de λ² − τλ + Δ = 0. Su producto es Δ y su suma es τ, y la cantidad τ² − 4Δ, el **discriminante**, decide si son reales o complejos. Con esas tres observaciones se arma el mapa:

- Si Δ < 0, el producto de los valores propios es negativo, así que son reales y de signos opuestos. El origen es una **silla**.
- Si Δ > 0 y τ² > 4Δ, son reales y del mismo signo, el de τ. El origen es un **nodo**: estable si τ < 0, inestable si τ > 0.
- Si Δ > 0 y τ² < 4Δ, son complejos conjugados con parte real τ / 2. El origen es un **foco**, estable si τ < 0 e inestable si τ > 0.
- Si Δ > 0 y τ = 0, son imaginarios puros. El origen es un **centro**.

En el dibujo del mapa, la parábola τ² = 4Δ separa los nodos, que están afuera de ella, de los focos, que están adentro. El eje vertical, τ = 0, separa lo estable, a la izquierda, de lo inestable, a la derecha. Todo lo que está debajo del eje horizontal es silla.

## 3. Sillas

En una silla, un valor propio es positivo y el otro negativo. Sobre la dirección del vector propio negativo, las trayectorias llegan al origen; sobre la del positivo, salen. Esas dos rectas se llaman la **variedad estable** y la **variedad inestable** de la silla. Todas las demás trayectorias llegan cerca del origen siguiendo la dirección estable y se van siguiendo la inestable, con forma de hipérbola.

Una silla es siempre inestable: basta una perturbación mínima fuera de la variedad estable para que el estado termine alejándose. Pero su importancia no está en ella misma, sino en sus variedades, que dividen el plano en regiones con destinos distintos. En el péndulo de la clase 01, las variedades de la silla de arriba son la separatriz entre oscilar y dar vueltas.

Ejemplo: la matriz de filas (1, 3) y (3, 1) tiene τ = 2 y Δ = 1 − 9 = −8. Es una silla, con valores propios 4 y −2 y vectores propios (1, 1) y (1, −1).

## 4. Nodos

En un nodo, los dos valores propios son reales y del mismo signo. Si son negativos, todas las trayectorias llegan al origen sin girar. Pero no llegan de cualquier manera. Si los valores propios son λ₁ y λ₂ con λ₂ < λ₁ < 0, la componente en la dirección de λ₂ decae más rápido, y al final solo queda la otra. Casi todas las trayectorias llegan al origen tangentes a la dirección **lenta**, la del valor propio más cercano a cero. Lejos del origen, en cambio, se mueven paralelas a la dirección **rápida**.

Ejemplo: la matriz de filas (−3, 1) y (1, −3) tiene τ = −6 y Δ = 8, con discriminante 36 − 32 = 4. Es un nodo estable, con valores propios −2 y −4. La dirección lenta es (1, 1), del valor −2, y la rápida es (1, −1). Una trayectoria que empieza en (1, 0) se acerca primero a la diagonal x = y y luego baja por ella hacia el origen.

Un nodo inestable es el mismo dibujo recorrido al revés. En la frontera τ² = 4Δ, los dos valores propios coinciden y el nodo se llama **degenerado**: si hay un solo vector propio, como en la sección 6 de la clase 02, las trayectorias llegan todas tangentes a él, dando un pequeño giro; si todo vector es propio, son rectas y el nodo se llama **estrella**.

## 5. Focos y centros

Dentro de la parábola, los valores propios son α ± iβ. Las trayectorias giran alrededor del origen con frecuencia β y se acercan o se alejan según el signo de α = τ / 2. Un **foco estable** es una espiral que se cierra; un **foco inestable**, una que se abre. Sobre el eje τ = 0 la espiral no se abre ni se cierra, y las trayectorias son elipses: un **centro**.

El sentido de giro no lo dan τ ni Δ, pero se ve en la matriz. En el punto (1, 0), la velocidad es (a, c). Si c > 0, el estado sube al pasar por el eje x positivo, y el giro es contrario a las manecillas del reloj; si c < 0, a favor. En un foco o un centro, b y c tienen siempre signos opuestos, así que basta mirar uno de los dos.

Ejemplo: la matriz de filas (−1, −4) y (1, −1) tiene τ = −2, Δ = 5 y discriminante 4 − 20 = −16. Es un foco estable con valores propios −1 ± 2i. Como c = 1, gira en sentido contrario a las manecillas del reloj; la amplitud se reduce a e^(−1) en cada unidad de tiempo, y cada vuelta tarda π.

## 6. Los bordes del mapa

Las fronteras del mapa son los casos que no caen en ninguna región. Son tres:

- **La parábola**, τ² = 4Δ: nodos degenerados y estrellas, en el paso de nodo a foco.
- **El eje vertical positivo**, τ = 0 con Δ > 0: los centros, en el paso de foco estable a foco inestable.
- **El eje horizontal**, Δ = 0: al menos un valor propio es cero, y el origen deja de ser un punto fijo aislado. Hay toda una recta de puntos fijos, la dirección del vector propio con valor cero, y las trayectorias se mueven paralelas a la otra dirección hacia esa recta o lejos de ella.

En una familia de sistemas que depende de un parámetro, el punto (τ, Δ) se mueve por el mapa, y cada vez que cruza una frontera el tipo cambia. El oscilador amortiguado x″ + B x′ + 4x = 0 es una buena ilustración: su determinante es siempre 4 y su traza es −B. Al aumentar B desde 0, el punto parte del eje vertical, un centro, entra en la región de los focos estables, toca la parábola en B = 4, el amortiguamiento crítico, y sale a la región de los nodos estables. Si en lugar del amortiguamiento se cambia el signo del resorte, como al poner el péndulo de cabeza, el determinante se vuelve negativo y el punto cae en la región de las sillas.

## 7. Ejemplo en Python sin dependencias

El programa define una función que clasifica el origen de cualquier sistema lineal del plano con las reglas de la sección 2, la aplica a los ejemplos del módulo y después sortea 200,000 matrices con entradas al azar entre −1 y 1 para medir qué tan frecuente es cada tipo.

```python
import random

def clasificar(a, b, c, d):
    """Tipo de punto fijo del origen para X' = A X, con A de filas (a, b) y (c, d)."""
    tau, delta = a + d, a * d - b * c
    disc = tau * tau - 4 * delta
    if delta < 0:
        return "silla"
    if delta == 0:
        return "no aislado"
    if disc > 0:
        return "nodo estable" if tau < 0 else "nodo inestable"
    if disc == 0:
        return "nodo degenerado estable" if tau < 0 else "nodo degenerado inestable"
    if tau == 0:
        return "centro"
    return "foco estable" if tau < 0 else "foco inestable"

ejemplos = {
    "sección 4 de la clase 02": (1, 1, 4, 1),
    "oscilador sin fricción": (0, 1, -4, 0),
    "oscilador con B = 1": (0, 1, -4, -1),
    "oscilador con B = 4": (0, 1, -4, -4),
    "oscilador con B = 5": (0, 1, -4, -5),
    "péndulo de cabeza": (0, 1, 1, 0),
    "fuente en espiral": (1, -2, 2, 1),
}
for nombre, A in ejemplos.items():
    print(nombre, "->", clasificar(*A))
# sección 4 de la clase 02 -> silla
# oscilador sin fricción -> centro
# oscilador con B = 1 -> foco estable
# oscilador con B = 4 -> nodo degenerado estable
# oscilador con B = 5 -> nodo estable
# péndulo de cabeza -> silla
# fuente en espiral -> foco inestable

# ¿Qué tan común es cada tipo? Matrices con entradas al azar entre -1 y 1.
random.seed(1)
cuenta = {}
N = 200000
for _ in range(N):
    A = [random.uniform(-1, 1) for _ in range(4)]
    tipo = clasificar(*A).split()[0]
    cuenta[tipo] = cuenta.get(tipo, 0) + 1
for tipo in sorted(cuenta):
    print(tipo, round(cuenta[tipo] / N, 3))
# foco 0.32
# nodo 0.18
# silla 0.5
```

La clasificación reproduce lo que las clases anteriores obtuvieron con más trabajo: el ejemplo de la clase 02 es una silla, el oscilador recorre centro, foco, nodo degenerado y nodo al aumentar el amortiguamiento, y el péndulo de cabeza es una silla. El sorteo da un resultado que vale la pena pensar. La mitad exacta de las matrices son sillas, un 32 % son focos y un 18 % son nodos. Ninguna de las 200,000 cayó en un centro ni en un nodo degenerado: esos casos exigen que una combinación de las entradas valga exactamente cero, y la probabilidad de que eso pase al azar es nula. La sección 10 explica por qué esto importa.

## 8. Lectura: Poincaré, *Memoria sobre las curvas definidas por una ecuación diferencial*

**Contexto.** Henri Poincaré tenía 27 años, y la revista lo presentaba como ingeniero de minas, cuando empezó a publicar, entre 1881 y 1886, una memoria en cuatro partes que fundó la teoría cualitativa de las ecuaciones diferenciales. La idea central era nueva: dejar de buscar fórmulas para las soluciones, que casi nunca existen, y estudiar en cambio la forma de las curvas que las soluciones dibujan. El primer fragmento es la apertura de la memoria. El segundo, de su segundo capítulo, estudia lo que pasa cerca de un punto donde las dos componentes del campo se anulan, un **punto singular**, y da a los cuatro casos los nombres que se usan desde entonces. Poincaré llama características a las trayectorias, escribe X e Y para las componentes del campo y desarrolla cada una alrededor del punto singular: X = a₁(x − α) + a₂(y − β) + …, Y = b₁(x − α) + b₂(y − β) + …. La curva del caso del nodo es la que en el texto sale de dx/x = dy/2y.

> Una teoría completa de las funciones definidas por las ecuaciones diferenciales sería de una gran utilidad en un gran número de cuestiones de matemáticas puras o de mecánica. Desgraciadamente, es evidente que, en la gran generalidad de los casos que se presentan, no se pueden integrar esas ecuaciones con ayuda de las funciones ya conocidas, por ejemplo con ayuda de las funciones definidas por cuadraturas. Si se quisiera, pues, restringirse a los casos que se pueden estudiar con integrales definidas o indefinidas, el campo de nuestras investigaciones quedaría singularmente disminuido, y la inmensa mayoría de las cuestiones que se presentan en las aplicaciones quedarían insolubles. Es, pues, necesario estudiar las funciones definidas por ecuaciones diferenciales en sí mismas y sin tratar de reducirlas a funciones más simples. […] El estudio completo de una función comprende dos partes: primero, la parte cualitativa, por así decirlo, o estudio geométrico de la curva definida por la función; segundo, la parte cuantitativa, o cálculo numérico de los valores de la función.
>
> […] Si la ecuación (a₁ − λ)(b₂ − λ) − b₁a₂ = 0 tiene dos raíces diferentes, λ₁ y λ₂ […]. Primer caso subordinado. […] λ₁ y λ₂ son reales y su razón es positiva. […] Se sigue que todas las características van a pasar por el punto singular. […] Un punto singular semejante se llamará un **nodo**. […]
>
> Segundo caso subordinado. […] La razón λ₁ / λ₂ es real y negativa. […] Los señores Briot y Bouquet han hecho ver […] que pasan por el punto dos características y solo dos. Un punto singular semejante se llamará un **puerto**. […]
>
> Tercer caso subordinado. […] λ₁ y λ₂ son dos imaginarias conjugadas. […] Estas características no son otra cosa que espirales; un punto que recorre esas espirales en cierto sentido va acercándose indefinidamente al origen. Un punto singular semejante se llamará un **foco**. […]
>
> Cuarto caso subordinado. […] λ₁ y λ₂ son imaginarias conjugadas, pero su razón es igual a −1. […] O bien las características serán espirales, y un punto que las recorriera giraría alrededor del punto acercándose a él indefinidamente, y el punto sería entonces todavía un foco; o bien las características forman un sistema de curvas de nivel del que el punto es una cima, y entonces el punto es un **centro**.
>
> — Henri Poincaré, "Mémoire sur les courbes définies par une équation différentielle", *Journal de mathématiques pures et appliquées*, 3.ª serie, tomo 7, 1881, pp. 375–376 y 386–391 (traducción propia desde el francés)

**Preguntas guía.**

1. ¿Qué es la ecuación (a₁ − λ)(b₂ − λ) − b₁a₂ = 0? Compárala con la ecuación característica de la clase 02. ¿Cuál es la matriz?
2. Poincaré clasifica los puntos por la **razón** de los valores propios, no por sus signos. ¿Por qué no distingue entre nodos estables e inestables? Piensa en que él estudia curvas, dx / X = dy / Y, y no movimientos en el tiempo.
3. El nombre que Poincaré da al segundo caso, "col", es el paso entre dos montañas, el puerto de montaña. ¿Por qué es una buena imagen de una silla?
4. ¿Por qué en el cuarto caso Poincaré no puede decidir entre foco y centro? ¿Qué pasa con la razón λ₁ / λ₂ cuando los valores propios son ± iβ?
5. Poincaré dice que el cuarto caso "no se presentará si X e Y son los polinomios más generales de su grado". ¿Qué tiene que ver esto con el sorteo de la sección 7?

**Comentario.** La primera página de la memoria es un programa de investigación, y uno de los más influyentes de las matemáticas. Desde Newton, resolver una ecuación diferencial había significado encontrar una fórmula para la solución. Poincaré observa que casi nunca hay fórmula, y propone otra pregunta: no cuánto vale la solución en cada instante, sino qué forma tienen sus curvas. Es exactamente lo que este curso ha hecho desde la línea de fase del módulo 01. La distinción entre una parte cualitativa y una cuantitativa sigue organizando la disciplina: los métodos numéricos de la clase 02 del módulo 01 se ocupan de la segunda, y la clasificación de esta clase, de la primera.

La ecuación de Poincaré es la ecuación característica de la matriz de filas (a₁, a₂) y (b₁, b₂), la matriz de las derivadas del campo en el punto singular. Sus cuatro casos son los de la sección 2, con una diferencia instructiva. Poincaré estudia curvas en el plano, sin tiempo: la ecuación dx / X = dy / Y no cambia si se cambian a la vez los signos de X e Y. Por eso para él un nodo estable y uno inestable son el mismo nodo, y por eso clasifica por la razón λ₁ / λ₂ y no por los signos. La pregunta 2 apunta a esa diferencia: la estabilidad es una propiedad del movimiento, no de la curva.

Las preguntas 4 y 5 llevan al punto más fino del texto. Si los valores propios son imaginarios puros, la parte lineal del campo da elipses, pero los términos de orden superior que Poincaré escribió con puntos suspensivos pueden convertirlas en espirales, que se cierran o se abren muy despacio. La linealización no decide. Y Poincaré observa que ese caso no aparece en un sistema "general": es la versión, con polinomios, del resultado del sorteo de la sección 7. Esa observación es el germen de una idea que Aleksandr Andrónov y Lev Pontriaguin formalizaron en 1937, la **estabilidad estructural**: hay dibujos que sobreviven a cualquier perturbación pequeña del sistema y dibujos que no.

## 9. Los nombres en otras lenguas

Los nombres de Poincaré se tradujeron de maneras distintas, y conviene reconocerlos en libros de varias lenguas. Su "col" se tradujo al inglés como "saddle", silla de montar, y así pasó al español y a casi todas las lenguas: es la imagen de una superficie que sube en una dirección y baja en otra, la misma de la energía potencial del péndulo de cabeza. "Nœud", nudo, se quedó como nodo; "foyer" se tradujo como foco, aunque en inglés también se dice "spiral"; y "centre" se quedó igual en todas partes.

Las imágenes de Poincaré son topográficas: sus "sistemas topográficos" son las curvas de nivel de un mapa, y un centro es la cima de una colina rodeada de curvas cerradas. Esa imagen tiene un contenido preciso. En los sistemas que conservan una cantidad, como la energía del oscilador o del péndulo, las trayectorias son curvas de nivel de esa cantidad, y los puntos fijos son sus máximos, mínimos y puntos de silla. Los centros aparecen en los mínimos y máximos, y las sillas en los puertos entre dos cimas. Por eso los sistemas conservativos están llenos de centros, aunque en un sistema elegido al azar los centros no aparezcan nunca: la conservación de la energía es justamente una de esas condiciones exactas que el azar no cumple.

## 10. La fragilidad de los centros

Que un tipo sea **robusto** quiere decir que una perturbación pequeña de la matriz no lo cambia. Las sillas, los nodos y los focos están en regiones abiertas del mapa: si la matriz cambia un poco, el punto (τ, Δ) se mueve un poco y sigue en la misma región. Los centros están sobre una semirrecta: cualquier perturbación que cambie la traza los convierte en focos. Un oscilador sin fricción es un centro, pero cualquier fricción, por pequeña que sea, lo vuelve un foco estable.

La fragilidad es todavía mayor cuando el sistema no es lineal. El código siguiente, independiente del de la sección 7, estudia el sistema

$$
x' = -y + \mu\, x\,(x^2 + y^2), \qquad y' = x + \mu\, y\,(x^2 + y^2).
$$

Su linealización en el origen es la misma para cualquier μ, la de un centro, con valores propios ± i. Pero en coordenadas polares el sistema es r′ = μ r³ y θ′ = 1: el radio crece si μ > 0 y decrece si μ < 0, aunque muy despacio cerca del origen. La fórmula exacta es r(t) = r₀ / √(1 − 2μ r₀² t).

```python
import math

def campo(x, y, mu):
    r2 = x * x + y * y
    return -y + mu * x * r2, x + mu * y * r2

def rk4(x, y, mu, h, pasos):
    for _ in range(pasos):
        k1 = campo(x, y, mu)
        k2 = campo(x + h / 2 * k1[0], y + h / 2 * k1[1], mu)
        k3 = campo(x + h / 2 * k2[0], y + h / 2 * k2[1], mu)
        k4 = campo(x + h * k3[0], y + h * k3[1], mu)
        x += h / 6 * (k1[0] + 2 * k2[0] + 2 * k3[0] + k4[0])
        y += h / 6 * (k1[1] + 2 * k2[1] + 2 * k3[1] + k4[1])
    return x, y

# Los tres sistemas tienen la misma linealización en el origen: filas (0, -1) y (1, 0).
for mu in (-0.1, 0.0, 0.1):
    x, y = rk4(0.5, 0.0, mu, 0.001, 10000)
    exacto = 0.5 / math.sqrt(1 - 2 * mu * 0.25 * 10)
    print(mu, round(math.hypot(x, y), 4), round(exacto, 4))
# -0.1 0.4082 0.4082
# 0.0 0.5 0.5
# 0.1 0.7071 0.7071   (mu, radio simulado en t = 10, radio exacto)
```

Partiendo de un radio de 0.5, después de 10 unidades de tiempo el radio es 0.408 con μ = −0.1, sigue en 0.5 con μ = 0 y es 0.707 con μ = 0.1. Tres sistemas con la misma linealización tienen tres comportamientos distintos: un foco estable, un centro y un foco inestable. La parte lineal no alcanzaba para decidir, tal como advirtió Poincaré en su cuarto caso. Hace falta mirar los términos de orden superior, y el módulo 03 da herramientas para hacerlo.

## 11. Cuándo la linealización decide

La clasificación de esta clase se usa todo el tiempo para sistemas no lineales: cerca de un punto fijo, se reemplaza el campo por su parte lineal, se calcula la matriz de derivadas, la **matriz jacobiana**, y se clasifica. El resultado que justifica este procedimiento es el **teorema de Hartman y Grobman**, demostrado por David Grobman en 1959 y por Philip Hartman en 1960. Dice que si ningún valor propio de la jacobiana tiene parte real cero, el plano de fase del sistema no lineal cerca del punto fijo es una versión deformada, pero con la misma forma, del plano de fase lineal. A esos puntos fijos se les llama **hiperbólicos**.

En el plano, eso quiere decir que las sillas, los nodos y los focos de la linealización son también sillas, nodos y focos del sistema no lineal. Hay una sutileza. El teorema conserva la forma en el sentido de la topología, que no distingue un nodo de un foco, porque en los dos todo llega al punto. Para distinguirlos hace falta que el campo sea suave: entonces los nodos con valores propios distintos y los focos se conservan, pero un nodo degenerado o una estrella, que están sobre la frontera del mapa, pueden convertirse en focos al añadir términos no lineales. Para la estabilidad, que es lo que más se pregunta, no hay sutileza: un punto fijo hiperbólico es estable si y solo si su linealización lo es.

Los casos no hiperbólicos son los bordes del mapa: los centros y los puntos con un valor propio cero. Ahí la linealización no decide nada, como mostró la sección 10, y es justo ahí donde ocurren las bifurcaciones, los cambios cualitativos que el módulo 04 estudia en dos dimensiones. Que los casos frágiles sean también los interesantes no es una casualidad: un cambio de comportamiento solo puede ocurrir al cruzar una frontera.

## 12. Más allá del plano

En tres o más dimensiones, la idea es la misma, pero el catálogo crece. Una matriz de 3 por 3 tiene tres valores propios, y además de los tipos del plano aparecen combinaciones: un punto puede atraer en espiral en un plano y repeler a lo largo de una recta, lo que se llama una **silla foco**. Esos puntos tienen un papel importante en el caos: Leonid Shilnikov mostró en 1965 que una trayectoria que sale de una silla foco y regresa a ella puede producir comportamiento caótico alrededor.

La regla de estabilidad, en cambio, no cambia con la dimensión. Un punto fijo hiperbólico es estable si y solo si todos los valores propios de su jacobiana tienen parte real negativa. Para sistemas grandes, como una red de mil neuronas o un modelo del clima, eso se comprueba numéricamente, calculando los valores propios con algoritmos como el QR de la clase 02. El mapa de la traza y el determinante, en cambio, es un privilegio del plano: con dos números alcanza.

## 13. Ejercicios

1. Clasifica el origen para la matriz de filas (−3, 1) y (1, −3). ¿Cuál es la dirección lenta?
2. Clasifica el origen para la matriz de filas (2, −5) y (1, −2).
3. Clasifica el origen para la matriz de filas (1, 3) y (3, 1) y da sus variedades estable e inestable.
4. Para la matriz de filas (−1, −4) y (1, −1), di el tipo, el sentido de giro y cuánto tarda una vuelta.
5. Para x″ + 0.5 x′ + k x = 0, describe el recorrido del punto (τ, Δ) en el mapa cuando k va de −1 a 1. ¿Qué tipos atraviesa y en qué valores de k cambia de tipo?
6. Para la familia de matrices de filas (a, 1) y (−1, a), calcula los valores propios y describe qué pasa al variar a de −1 a 1.
7. Explica por qué en el sorteo de la sección 7 la fracción de sillas es exactamente la mitad. Pista: ¿qué le pasa al determinante si se cambia el signo de la primera fila?
8. El ejemplo de nodo de Poincaré es dx / x = dy / 2y. Escribe dos sistemas, uno estable y otro inestable, que tengan esas curvas como trayectorias, y comprueba que las curvas son y = k x².
9. El ejemplo de foco de Poincaré es dx / (x − y) = dy / (x + y). Escribe el sistema correspondiente, clasifícalo y comprueba que sus trayectorias son espirales logarítmicas.
10. En el sistema de la sección 10 con μ = −0.1, ¿cuánto tarda el radio en reducirse a la mitad si empieza en 0.5? ¿Y si empieza en 0.05?

## 14. Respuestas razonadas

1. τ = −6, Δ = 8 y τ² − 4Δ = 4 > 0: nodo estable, con valores propios −2 y −4. La dirección lenta es la del valor −2, el vector (1, 1).
2. τ = 0 y Δ = −4 + 5 = 1: un centro, con valores propios ± i. Como c = 1, el giro es contrario a las manecillas del reloj, y cada vuelta tarda 2π.
3. Δ = −8: silla. Los valores propios son 4 y −2, con vectores (1, 1) y (1, −1). La variedad inestable es la recta y = x y la estable, la recta y = −x.
4. τ = −2, Δ = 5 y τ² − 4Δ = −16: foco estable, con valores propios −1 ± 2i. El giro es contrario a las manecillas del reloj porque c = 1 > 0. Cada vuelta tarda 2π / 2 = π.
5. La matriz tiene filas (0, 1) y (−k, −0.5), con τ = −0.5 y Δ = k. El punto se mueve hacia arriba por la recta vertical τ = −0.5. Para k < 0 es una silla; en k = 0 cruza el eje horizontal; para 0 < k < 0.0625 es un nodo estable, porque τ² = 0.25 > 4k; en k = 0.0625 toca la parábola, y para k > 0.0625 es un foco estable.
6. La ecuación característica es (a − λ)² + 1 = 0, con λ = a ± i. Para a < 0 es un foco estable, en a = 0 un centro y para a > 0 un foco inestable. La frecuencia de giro es siempre 1; lo único que cambia es si la espiral se cierra o se abre.
7. Cambiar el signo de la primera fila cambia el signo del determinante. Como las entradas son simétricas alrededor de cero, una matriz y la que tiene la primera fila cambiada de signo son igual de probables, así que hay tantas matrices con Δ > 0 como con Δ < 0. Las que tienen Δ = 0 exacto tienen probabilidad cero.
8. Los sistemas x′ = x, y′ = 2y y x′ = −x, y′ = −2y tienen las mismas curvas: en los dos, dy / dx = 2y / x, cuya solución es y = k x². El primero es un nodo inestable y el segundo, uno estable. Las curvas son parábolas tangentes al eje x en el origen, que es la dirección lenta, la del valor propio de menor valor absoluto.
9. El sistema es x′ = x − y, y′ = x + y, con τ = 2, Δ = 2 y τ² − 4Δ = −4: foco inestable, con valores propios 1 ± i. En polares, r′ = r y θ′ = 1, así que dr / dθ = r y r = C e^θ, una espiral logarítmica. Es lo que Poincaré escribe como ρ² e^(−2ω) = constante.
10. Con μ = −0.1 y r₀ = 0.5, r(t) = 0.5 / √(1 + 0.05 t). El radio es la mitad cuando 1 + 0.05 t = 4, es decir, en t = 60. Con r₀ = 0.05 la cuenta es 1 + 0.0005 t = 4, con t = 6,000. Cerca del origen, el foco es tan lento que parece un centro durante casi mil vueltas.

## 15. Conexión con la investigación

La memoria de Poincaré fundó lo que hoy se llama la teoría cualitativa de los sistemas dinámicos, y su programa sigue abierto. Uno de los problemas que David Hilbert propuso en 1900 como desafíos para el siglo, el decimosexto, pregunta cuántos ciclos límite, órbitas cerradas aisladas, puede tener un sistema polinomial del plano de grado dado. Todavía no se sabe ni siquiera para grado 2. Los puntos fijos de esta clase son el primer paso de cualquier ataque al problema, porque los ciclos límite rodean siempre algún punto fijo.

En las aplicaciones, la clasificación de los puntos fijos es la herramienta diaria del modelado. Los neurocientíficos clasifican el reposo de una neurona como un nodo o un foco, y eso predice si la neurona responderá con oscilaciones amortiguadas a un estímulo pequeño, como en la clase 05 del curso de neurocomputación. Los ecólogos linealizan modelos de presas y depredadores para saber si las poblaciones vuelven al equilibrio oscilando o no, y los ingenieros de control eligen los parámetros de un sistema para colocar sus valores propios en la región deseada del mapa.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Poincaré, "Mémoire sur les courbes définies par une équation différentielle", 1881, en Numdam](https://numdam.org/item/JMPA_1881_3_7__375_0/) — la primera parte de la memoria; los cuatro tipos de puntos singulares están en el capítulo II, pp. 386–391 (francés).

**Gratuitos**

- [MIT OpenCourseWare, 18.03 Differential Equations](https://ocw.mit.edu/courses/18-03-differential-equations-spring-2010/) — las clases sobre sistemas lineales incluyen el plano de la traza y el determinante (inglés).
- [Steven Strogatz, *Nonlinear Dynamics and Chaos*, clases en video](https://cosmolearning.org/courses/nonlinear-dynamics-chaos/) — la clase sobre la clasificación de los sistemas lineales dibuja el mismo mapa (inglés).

**Libro comercial opcional**

- Strogatz, *Nonlinear Dynamics and Chaos* — la sección 5.2 presenta la clasificación y la sección 6.3 discute cuándo la linealización decide (inglés).
