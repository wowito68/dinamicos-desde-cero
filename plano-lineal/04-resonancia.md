---
title: "04 · Osciladores forzados y resonancia"
layout: default
nav_order: 4
permalink: /plano-lineal/resonancia/
parent: "02 · Sistemas lineales en el plano"
---
# 04 · Osciladores amortiguados y forzados: la resonancia

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 01 a 03 de este módulo; los números complejos de la clase 02; las funciones seno y coseno.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Las tres clases anteriores estudiaron sistemas que, una vez soltados, evolucionan solos. Esta clase añade una fuerza exterior que empuja con un ritmo propio: un columpio al que alguien empuja, una cuerda de piano que recibe el sonido de otra, un puente sobre el que marcha gente. La respuesta depende de una manera muy marcada de la relación entre el ritmo de la fuerza y el ritmo propio del sistema. Cuando coinciden, una fuerza pequeña produce un movimiento grande: es la **resonancia**, que ya apareció en los soplos de Galileo de la clase 01.

Las secciones 1 a 6 calculan la respuesta de un oscilador amortiguado a una fuerza periódica y la resumen en dos números: la altura del pico de resonancia y su ancho. Haz a mano el ejemplo de la sección 4 antes de correr el código de la sección 7. La sección 8 es una lectura de Hermann von Helmholtz, de una conferencia de 1857, donde la resonancia sirve para explicar cómo el oído separa los sonidos, en traducción propia desde el alemán. Las secciones 9 a 12 se ocupan de los batidos, del oído como un banco de resonadores, de las resonancias peligrosas y de la energía que absorbe un oscilador forzado.

## Qué aprenderás

- Escribir la ecuación de un oscilador amortiguado y forzado y separar su solución en una parte transitoria y una estacionaria.
- Calcular la amplitud y la fase de la respuesta estacionaria en función de la frecuencia de la fuerza.
- Definir el factor de calidad Q y relacionarlo con la altura y el ancho del pico de resonancia.
- Explicar por qué una resonancia aguda tarda mucho en establecerse.
- Leer el texto de Helmholtz sobre el "mitschwingen", la vibración por simpatía, y relacionarlo con el oído interno.
- Explicar los batidos de dos diapasones casi iguales.
- Calcular la potencia que absorbe un oscilador forzado y su ancho de banda.

## 1. Intuición: empujar con el ritmo correcto

Un columpio se empuja mejor dándole un pequeño empujón cada vez que llega al punto más alto de su recorrido hacia atrás. Empujones del mismo tamaño dados en otros momentos sirven de poco, y empujones dados justo cuando el columpio viene hacia uno lo frenan. La clase 01 lo comprobó con los soplos de Galileo: soplos dados una vez por periodo acumulaban amplitud, y soplos dados con otro ritmo se cancelaban.

Una fuerza que empuja de manera continua, por ejemplo una onda de sonido que golpea una cuerda, hace lo mismo pero sin pausas. Cada ciclo, la fuerza a veces empuja a favor del movimiento y a veces en contra. Si su frecuencia coincide con la del oscilador, el balance es siempre a favor y la energía se acumula; si no, el balance se compensa a lo largo de los ciclos. El amortiguamiento, por su parte, se lleva una parte de la energía en cada ciclo. La amplitud final es el equilibrio entre lo que entra y lo que sale.

## 2. La ecuación del oscilador forzado

Un oscilador amortiguado con una fuerza periódica cumple

$$
x'' + B\, x' + \omega_0^2\, x = F \cos \Omega t,
$$

donde ω₀ es la frecuencia propia, B el amortiguamiento, F la intensidad de la fuerza y Ω su frecuencia. Como sistema de primer orden, x′ = v y v′ = F cos Ωt − B v − ω₀² x. Hay una diferencia importante con las clases anteriores: el lado derecho depende explícitamente del tiempo. El sistema no es **autónomo**, y su plano de fase ya no tiene un campo de flechas fijo, porque las flechas cambian con el tiempo.

Pero la ecuación sigue siendo lineal, y eso permite descomponer la solución. Si xₚ(t) es una solución particular cualquiera, todas las demás son xₚ(t) más una solución de la ecuación sin fuerza, que es la de las clases anteriores. Como esa ecuación sin fuerza tiene un foco o un nodo estable cuando B > 0, su contribución se desvanece con el tiempo. Lo que queda al final es una sola solución, la **respuesta estacionaria**, que oscila con la frecuencia de la fuerza. La parte que se desvanece se llama **transitorio**.

## 3. La respuesta estacionaria

Para encontrar la respuesta estacionaria se prueba x(t) = A cos(Ωt − φ). Es más corto hacerlo con números complejos: se reemplaza la fuerza por F e^(iΩt), se prueba x = X e^(iΩt), y la ecuación se convierte en (ω₀² − Ω² + iBΩ) X = F. El módulo y el argumento de X dan la amplitud y el retraso de fase:

$$
A(\Omega) = \frac{F}{\sqrt{(\omega_0^2 - \Omega^2)^2 + B^2 \Omega^2}}, \qquad \tan \varphi = \frac{B\,\Omega}{\omega_0^2 - \Omega^2}.
$$

La fórmula de la amplitud es la **curva de resonancia**. Para Ω mucho menor que ω₀, el denominador es casi ω₀² y la amplitud es F / ω₀²: el sistema sigue a la fuerza lentamente, como si fuera un resorte estático. Para Ω mucho mayor que ω₀, el denominador crece como Ω² y la amplitud se hace muy pequeña: la fuerza cambia tan rápido que el sistema no alcanza a responder. Cerca de Ω = ω₀, el primer término del denominador se anula y solo queda BΩ: la amplitud es F / (B ω₀), tanto mayor cuanto menor sea el amortiguamiento.

## 4. Ejemplo a mano

Con ω₀ = 1, B = 0.1 y F = 1, la amplitud en resonancia es 1 / (0.1 · 1) = 10. Con Ω = 0.5, el denominador es √((1 − 0.25)² + 0.05²) = √(0.5625 + 0.0025) ≈ 0.752, y la amplitud es 1.33. Con Ω = 2, es √(9 + 0.04) ≈ 3.007, y la amplitud es 0.333. Con Ω = 0.9, apenas un 10 % por debajo de la resonancia, el denominador es √(0.0361 + 0.0081) ≈ 0.210, y la amplitud es 4.76, menos de la mitad del pico.

La fase también cambia mucho. Con Ω = 0.5, tan φ = 0.05 / 0.75 y el retraso es de unos 3.8°: el oscilador va casi a la par de la fuerza. En resonancia, el denominador de tan φ es cero y el retraso es de 90°: el oscilador pasa por el centro justo cuando la fuerza es máxima, que es el momento en que la fuerza va a favor de la velocidad durante todo el ciclo. Con Ω = 2, el retraso es de unos 176°: el oscilador va casi a la contra de la fuerza.

## 5. El factor de calidad

Una manera de resumir un oscilador es su **factor de calidad**, Q = ω₀ / B. Con él, la amplitud en resonancia es Q veces la amplitud a frecuencia muy baja, F / ω₀². En el ejemplo, Q = 10 y la amplitud pasa de 1 a 10. Un diapasón de acero bien hecho puede tener un Q de varios miles; una cuerda de piano, de unos cientos; un columpio con un niño, de unas decenas.

El mismo número mide otras dos cosas. La primera es el ancho del pico: la resonancia ocupa una franja de frecuencias de ancho aproximado B = ω₀ / Q alrededor de ω₀, y la sección 12 da una definición exacta. Un Q alto quiere decir un pico alto y angosto, que responde mucho a la frecuencia exacta y casi nada a las vecinas. La segunda es el tiempo: sin fuerza, la amplitud decae como e^(−Bt/2), así que el oscilador tarda unos 2 / B en olvidar su estado, alrededor de Q / π oscilaciones. Un Q alto quiere decir que el oscilador suena mucho tiempo después de golpearlo.

Las dos cosas van juntas, y no por casualidad. Un oscilador que distingue frecuencias muy próximas tiene que comparar muchos ciclos de la fuerza para notar que se desfasan, y para eso necesita recordar mucho tiempo. Es una forma del principio de incertidumbre entre el tiempo y la frecuencia: el ancho del pico por el tiempo de respuesta es del orden de 1, y no se pueden hacer los dos pequeños a la vez.

## 6. El transitorio

Si el oscilador empieza en reposo, la solución completa es la estacionaria más un transitorio que la compensa al principio. Fuera de resonancia, las dos partes oscilan con frecuencias distintas, Ω y casi ω₀, y su suma produce **batidos**: la amplitud sube y baja varias veces antes de asentarse. En resonancia no hay batidos; la amplitud crece de manera monótona, como 1 − e^(−Bt/2), y tarda un tiempo del orden de 2 / B en llegar a su valor final. Con B = 0.1, la amplitud llega al 90 % del valor estacionario cuando e^(−0.05 t) = 0.1, en t ≈ 46.

Galileo lo había dicho: hacen falta muchos soplos para llevar el péndulo a una gran amplitud. Y la fórmula dice cuántos: un número de ciclos proporcional a Q. Es la contracara del pico alto. El sistema que más se mueve con una fuerza pequeña es también el que más tarda en hacerlo.

## 7. Ejemplo en Python sin dependencias

El programa integra el oscilador con ω₀ = 1, B = 0.1 y F = 1, partiendo del reposo, para cinco frecuencias de la fuerza. Compara la amplitud que alcanza al final con la de la fórmula y mide cuándo supera por primera vez el 90 % de esa amplitud.

```python
import math

W0, B, F = 1.0, 0.1, 1.0   # frecuencia propia, amortiguamiento y fuerza

def formula(om):
    return F / math.sqrt((W0 * W0 - om * om) ** 2 + (B * om) ** 2)

def simular(om, t_final=200.0, h=0.01):
    """Integra x'' + B x' + W0² x = F cos(om t) desde el reposo.
    Devuelve la amplitud medida al final y el primer tiempo en que |x| supera
    el 90 % de la amplitud estacionaria."""
    def f(t, x, v):
        return v, F * math.cos(om * t) - B * v - W0 * W0 * x
    t, x, v = 0.0, 0.0, 0.0
    maximo, llegada = 0.0, None
    meta = 0.9 * formula(om)
    while t < t_final:
        k1 = f(t, x, v)
        k2 = f(t + h / 2, x + h / 2 * k1[0], v + h / 2 * k1[1])
        k3 = f(t + h / 2, x + h / 2 * k2[0], v + h / 2 * k2[1])
        k4 = f(t + h, x + h * k3[0], v + h * k3[1])
        x += h / 6 * (k1[0] + 2 * k2[0] + 2 * k3[0] + k4[0])
        v += h / 6 * (k1[1] + 2 * k2[1] + 2 * k3[1] + k4[1])
        t += h
        if llegada is None and abs(x) >= meta:
            llegada = t
        if t > t_final - 2 * math.pi / om * 3:
            maximo = max(maximo, abs(x))
    return maximo, llegada

for om in (0.5, 0.9, 1.0, 1.1, 2.0):
    a, llegada = simular(om)
    print(om, round(formula(om), 3), round(a, 3), round(llegada, 1))
# 0.5 1.33 1.331 2.0
# 0.9 4.757 4.756 11.4
# 1.0 10.0 10.0 48.5
# 1.1 4.218 4.218 12.9
# 2.0 0.333 0.333 1.0   (frecuencia, amplitud de la fórmula, amplitud simulada, tiempo de llegada)
```

Las amplitudes simuladas coinciden con la fórmula en tres cifras en los cinco casos. Los tiempos de llegada muestran lo que dice la sección 6. En resonancia, la amplitud tarda 48.5 unidades de tiempo en llegar al 90 %, cerca de los 46 de la cuenta a mano, porque además hay que esperar al pico de un ciclo. Fuera de resonancia, la amplitud estacionaria es menor y se alcanza mucho antes, en uno a trece unidades de tiempo; con Ω = 0.9 y Ω = 1.1, los batidos con el transitorio la hacen pasar por encima del valor final antes de asentarse.

## 8. Lectura: Helmholtz, *Sobre las causas fisiológicas de la armonía musical*

**Contexto.** Hermann von Helmholtz fue médico, fisiólogo y físico, uno de los científicos más completos del siglo XIX: midió por primera vez la velocidad del impulso nervioso, inventó el oftalmoscopio y formuló con precisión el principio de conservación de la energía. En 1857 dio en Bonn, la ciudad de Beethoven, una conferencia para público general sobre una pregunta antigua: por qué ciertos intervalos musicales suenan consonantes. Para responderla necesitaba explicar primero cómo el oído separa un sonido complejo en sus componentes, y su explicación se apoyaba en la resonancia. Seis años después desarrolló estas ideas en *Die Lehre von den Tonempfindungen*, un tratado sobre la percepción del sonido que fundó la acústica fisiológica.

> Todos ustedes habrán observado en los instrumentos musicales, sobre todo en las cuerdas, el fenómeno de la resonancia por simpatía. La cuerda de un piano, por ejemplo, a la que se le ha levantado el apagador, entra en vibración en cuanto su propio tono se da cerca de ella con fuerza suficiente. Cuando cesa el tono que la excita, se oye todavía un rato el mismo tono resonando en la cuerda. Si se ponen pedacitos de papel sobre la cuerda, salen despedidos en cuanto se da su tono. […]
>
> Cada cresta de onda del aire que pasa junto a la cuerda actúa, desde luego, con demasiada debilidad para producir un movimiento perceptible de la cuerda. Pero si una larga serie de crestas golpea la cuerda de modo que cada una aumente la pequeña sacudida que dejaron las anteriores, el efecto termina por hacerse perceptible. Es un proceso del mismo tipo que el de una campana de un peso de metal enorme, que bajo el empujón del hombre más fuerte apenas se mueve de modo perceptible, mientras que un muchacho puede ponerla poco a poco en las más violentas oscilaciones tirando de la cuerda a compás, con el mismo ritmo con el que la campana hace sus oscilaciones de péndulo. […] Si el muchacho quisiera aplicar su fuerza a intervalos irregulares, unas veces de manera que reforzara el movimiento de la campana y otras de manera que lo contrarrestara, no conseguiría ningún efecto considerable.
>
> […] Si se golpea un diapasón, al cabo de pocos segundos se encuentra sonando también el segundo [de igual afinación]. […] Pero si se pega solo un poco de cera en los extremos de uno de los diapasones, con lo que su tono se hace apenas perceptiblemente distinto para el oído del tono del otro, cesa la vibración por simpatía del segundo diapasón, porque los tiempos de oscilación ya no son iguales. Los golpes […] serán durante un tiempo del mismo sentido que los movimientos de este segundo diapasón y los reforzarán, pero al cabo de poco tiempo dejarán de serlo y destruirán de nuevo el efecto producido antes.
>
> En los cuerpos sonoros más ligeros y móviles, por ejemplo las cuerdas, bastará un número menor de golpes de aire para ponerlos en movimiento. Por eso esos cuerpos entran en vibración por simpatía mucho más fácilmente que los diapasones, incluso con un unísono menos exacto entre el tono que excita y el propio.
>
> Cuando cerca de un piano se dan varios tonos a la vez, cada una de sus cuerdas solo puede vibrar por simpatía si entre los tonos dados está el suyo propio. Imaginen ustedes levantados todos los apagadores del piano y puestos pedacitos de papel sobre todas las cuerdas […]; si cerca suenan varias voces humanas o instrumentos, los papelitos saltarán de todas aquellas cuerdas, y solo de aquellas, cuyo tono se dé. Ven ustedes, pues, que también el piano descompone el enredo de ondas del aire en sus componentes. Lo que ocurre en nuestro oído en el mismo caso es quizá muy parecido a lo que acabamos de describir en el piano.
>
> — Hermann von Helmholtz, "Ueber die physiologischen Ursachen der musikalischen Harmonie", conferencia dada en Bonn en 1857, en *Vorträge und Reden*, Brunswick, 1903 (traducción propia desde el alemán)

**Preguntas guía.**

1. En el ejemplo de la campana, ¿qué papel juegan el peso enorme de la campana y la fuerza pequeña del muchacho? Relaciónalos con la fórmula de la amplitud en resonancia.
2. Helmholtz dice que el segundo diapasón empieza a sonar "al cabo de pocos segundos". Según la sección 6, ¿qué determina ese tiempo?
3. Con un poco de cera, los diapasones se desafinan "apenas perceptiblemente" y la resonancia desaparece. ¿Qué dice eso del factor de calidad de un diapasón?
4. ¿Por qué las cuerdas responden "con un unísono menos exacto"? Usa la relación entre el ancho del pico y el amortiguamiento.
5. El piano con los apagadores levantados "descompone el enredo de ondas en sus componentes". ¿Qué operación matemática hace? Piensa en qué cuerda responde a cada componente de un sonido complejo.

**Comentario.** El texto de Helmholtz contiene, dicha en palabras, toda la teoría de esta clase. La campana pesada y el muchacho débil son un oscilador con poco amortiguamiento y una fuerza pequeña: en resonancia, la amplitud es F / (B ω₀), y si B es pequeño, F puede ser muy pequeña. La condición de tirar "a compás" es la condición Ω = ω₀, y la observación de que tirones irregulares no consiguen nada es el balance que se anula fuera de resonancia. Que el diapasón tarde "pocos segundos" en sonar es el transitorio: un diapasón de alto Q necesita muchos ciclos para acumular amplitud.

La parte sobre la cera es la más fina. Un diapasón de acero tiene un factor de calidad de miles, y su pico de resonancia es tan angosto que una desafinación de una parte en mil basta para sacarlo del pico. Una cuerda, más ligera y más amortiguada por el aire y el resonador, tiene un Q mucho menor, y su pico es ancho: responde aunque el tono no sea exacto. Helmholtz describe así, sin fórmulas, la relación entre el amortiguamiento y el ancho del pico que el código de la sección 12 calcula, y su explicación, "durante un tiempo los golpes van a favor y luego dejan de ir", es la explicación correcta en términos de batidos.

La última frase es la hipótesis que hizo famosa la conferencia. Si el oído contiene un conjunto de resonadores, cada uno afinado a una frecuencia, un sonido complejo pondrá a vibrar a los resonadores de sus componentes, y cada nervio informará de un componente. Es la **teoría de la resonancia** de la audición. La operación que hace el piano, y la que Helmholtz atribuye al oído, es descomponer una señal en sus frecuencias, el análisis de Fourier, y la hace un banco de osciladores forzados. La sección 10 cuenta cuánto de esa hipótesis resultó cierto.

## 9. Batidos: dos tonos casi iguales

Cuando se suman dos oscilaciones de frecuencias cercanas, Ω₁ y Ω₂, la suma oscila con la frecuencia promedio, y su amplitud sube y baja con la frecuencia de la diferencia:

$$
\cos \Omega_1 t + \cos \Omega_2 t = 2 \cos\!\left(\frac{\Omega_1 - \Omega_2}{2}\, t\right) \cos\!\left(\frac{\Omega_1 + \Omega_2}{2}\, t\right).
$$

El factor lento es la envolvente. Como el oído percibe la intensidad, que sube y baja dos veces por cada ciclo del coseno lento, se oyen Ω₁ − Ω₂ batidos por segundo, en las unidades que se usan para las frecuencias en hercios. Dos diapasones de 440 y 441 Hz dan un batido por segundo; los afinadores de pianos los usan para ajustar las cuerdas de oído, contando batidos, y los dos péndulos acoplados de la clase 02 eran un batido mecánico.

Los batidos explican también la observación de Helmholtz sobre la cera. Un diapasón afinado a ω₀ y forzado a una frecuencia Ω un poco distinta recibe golpes que van a favor durante un tiempo y en contra durante otro, con un ritmo igual a la diferencia de frecuencias. Si esa diferencia es mayor que el ancho de su pico, el diapasón no llega a acumular amplitud antes de que los golpes cambien de sentido. Esa es la misma cuenta del ancho del pico por el tiempo de respuesta de la sección 5, vista desde otro lado.

## 10. El oído como banco de resonadores

Helmholtz imaginó que los resonadores del oído eran las estructuras que el anatomista italiano Alfonso Corti había descrito en 1851 en la cóclea, el caracol del oído interno: unos 3,000 arcos microscópicos alineados como las teclas de un piano, según dice en la misma conferencia. Más tarde pensó que el resonador era la membrana basilar, la membrana sobre la que se apoyan, cuyo ancho y rigidez cambian a lo largo del caracol, de modo que cada lugar respondería a una frecuencia.

La idea general resultó cierta, y los detalles no. Georg von Békésy, que recibió el premio Nobel de medicina en 1961, observó en cócleas de cadáveres que la membrana basilar no tiene resonadores independientes, sino que un sonido produce una onda que viaja a lo largo de ella y alcanza su máximo en un lugar que depende de la frecuencia: los graves cerca del final del caracol y los agudos cerca de la entrada. Ese mapa de frecuencias a lugares, la **tonotopía**, es la parte de Helmholtz que sobrevivió, y se repite en todas las etapas del sistema auditivo, hasta la corteza.

Békésy encontró, además, que la respuesta de la membrana en cadáveres era mucho más ancha de lo que exige la finura del oído humano, que distingue tonos que difieren en un 0.2 %. La solución llegó con la idea de una cóclea **activa**, propuesta por el astrofísico Thomas Gold en 1948 y confirmada en los años setenta y ochenta: unas células del oído, las células ciliadas externas, empujan a la membrana en fase con su movimiento, compensando el amortiguamiento y aumentando el Q efectivo. Una prueba asombrosa es que el oído emite sonidos propios, débiles, que se pueden registrar con un micrófono en el canal auditivo: las emisiones otoacústicas que David Kemp descubrió en 1978. El oído no es solo un banco de resonadores; es un banco de resonadores con amplificación, al borde de oscilar por su cuenta.

## 11. Resonancias peligrosas

En la ingeniería, la resonancia es a menudo un problema. En 1831, el puente colgante de Broughton, cerca de Manchester, se derrumbó mientras lo cruzaba un grupo de soldados marchando al paso; desde entonces se ordena a las tropas romper el paso al cruzar un puente. Los edificios se diseñan para que sus frecuencias propias no coincidan con las de los terremotos típicos de la región, y los motores se montan sobre soportes que alejan las frecuencias peligrosas.

El ejemplo más citado, el colapso del puente de Tacoma Narrows en Estados Unidos en 1940, filmado mientras se retorcía con el viento, suele presentarse como un caso de resonancia, y no lo es en el sentido de esta clase. El viento era constante, sin un ritmo propio que coincidiera con el del puente. Lo que ocurrió es que el movimiento del puente cambiaba el flujo del aire de manera que el viento le devolvía energía en cada ciclo: un amortiguamiento negativo, un foco inestable en el lenguaje de la clase 03. Ese fenómeno, llamado flameo aeroelástico, es una oscilación autoexcitada, como las del módulo 03, y no una respuesta forzada.

Un caso más reciente mezcla las dos cosas. El Puente del Milenio de Londres empezó a balancearse de lado el día de su inauguración, en junio de 2000. El balanceo era pequeño, pero los peatones, para no perder el equilibrio, ajustaban su paso al movimiento del puente, y al sincronizarse lo empujaban todos a la vez, con su ritmo propio. El puente tuvo que cerrarse dos días después de abierto y se le añadieron amortiguadores. Es un ejemplo de sincronización, el tema del módulo 07.

## 12. La energía que absorbe un oscilador

En el estado estacionario, la amplitud no cambia, así que la energía que entra por la fuerza en cada ciclo es exactamente la que sale por el amortiguamiento. Esa potencia media se calcula a partir de la amplitud. La fricción quita energía a un ritmo B v², y el promedio de v² en un ciclo es Ω² A² / 2, así que la potencia media es

$$
P(\Omega) = \tfrac{1}{2}\, B\, \Omega^2 A(\Omega)^2.
$$

En resonancia, P vale F² / (2B). Una propiedad notable es que el ancho de la curva de potencia, medido entre las dos frecuencias donde P cae a la mitad de su máximo, es exactamente B, para cualquier valor de B. Por eso el ancho de una resonancia se define así, el **ancho de media potencia**, y por eso Q = ω₀ / B se puede medir directamente como el cociente entre la frecuencia del pico y su ancho. El código siguiente, independiente del de la sección 7, lo comprueba y compara un diapasón con una cuerda ante un tono desafinado un 0.1 %, la situación de la cera de Helmholtz.

```python
import math

def amplitud(om, w0, b, f=1.0):
    return f / math.sqrt((w0 * w0 - om * om) ** 2 + (b * om) ** 2)

def potencia(om, w0, b, f=1.0):
    """Potencia media que absorbe el oscilador forzado."""
    return 0.5 * b * (om * amplitud(om, w0, b, f)) ** 2

def ancho_media_potencia(w0, b):
    """Distancia entre las dos frecuencias donde la potencia cae a la mitad."""
    p_max = potencia(w0, w0, b)
    def corte(a, c):
        for _ in range(100):
            m = (a + c) / 2
            if (potencia(m, w0, b) - p_max / 2) * (potencia(a, w0, b) - p_max / 2) <= 0:
                c = m
            else:
                a = m
        return (a + c) / 2
    return corte(w0, 3 * w0) - corte(1e-9, w0)

for b in (0.1, 0.02):
    print(b, round(ancho_media_potencia(1.0, b), 6), round(potencia(1.0, 1.0, b), 1))
# 0.1 0.1 5.0
# 0.02 0.02 25.0

# Un diapasón y una cuerda, con la misma frecuencia propia y distinto amortiguamiento.
# El tono que llega está desafinado un 0.1 %.
for nombre, q in (("diapasón", 10000), ("cuerda", 100)):
    b = 1.0 / q
    razon = amplitud(1.001, 1.0, b) / amplitud(1.0, 1.0, b)
    print(nombre, q, round(razon, 3), round(2 / b))
# diapasón 10000 0.05 20000
# cuerda 100 0.98 200
```

El ancho de media potencia es 0.1 con B = 0.1 y 0.02 con B = 0.02, exactamente, y el pico de potencia sube de 5 a 25 al reducir el amortiguamiento cinco veces. La segunda parte reproduce la observación de Helmholtz. Ante un tono desafinado un 0.1 %, el diapasón, con Q = 10,000, responde con solo el 5 % de su amplitud en resonancia, mientras que la cuerda, con Q = 100, responde con el 98 %. El precio está en la última columna, el tiempo que tarda cada uno en responder, 2 / B medido en unidades de 1 / ω₀: 20,000 para el diapasón y 200 para la cuerda. Para un diapasón de 440 Hz, eso son unos 7 segundos, y para la cuerda, unas siete centésimas de segundo. Los "pocos segundos" de Helmholtz.

## 13. Ejercicios

1. Para x″ + 0.2 x′ + 4x = cos Ωt, calcula el factor de calidad, la amplitud en resonancia y la amplitud con Ω = 1.
2. Comprueba que, con F e^(iΩt), la solución X e^(iΩt) da (ω₀² − Ω² + iBΩ) X = F, y obtén de ahí la fórmula de A(Ω).
3. ¿Con qué frecuencia Ω es máxima la amplitud? Demuestra que es √(ω₀² − B²/2), un poco menor que ω₀. ¿Cuánto vale con ω₀ = 1 y B = 0.1?
4. Un oscilador con Q = 50 se suelta sin fuerza. ¿Cuántas oscilaciones tarda su amplitud en reducirse a la décima parte?
5. Con ω₀ = 1, B = 0.1 y F = 1, ¿con qué frecuencia de la fuerza el retraso de fase es de 45°?
6. Dos diapasones de 256 y 258 Hz suenan juntos. ¿Cuántos batidos por segundo se oyen? ¿Cuál es la frecuencia del tono que se escucha?
7. Cambia el primer programa para que B = 0.02. ¿Cuál es la nueva amplitud en resonancia? ¿Cuánto tarda en llegar al 90 %?
8. Un columpio tiene un periodo de 3 segundos y Q = 20. Si un niño lo empuja con su ritmo propio, ¿unos cuántos empujones hacen falta para acercarse a la amplitud final?
9. Helmholtz dice que el oído humano tiene unos 3,000 arcos de Corti. Si cubrieran con espaciamiento logarítmico uniforme las frecuencias de 20 a 20,000 Hz, ¿qué fracción de frecuencia separaría a dos vecinos? Compárala con el 0.2 % que distingue el oído.
10. Explica con el lenguaje de la clase 03 por qué el colapso de Tacoma Narrows no fue una resonancia forzada. ¿Qué signo tenía la traza de la linealización?

## 14. Respuestas razonadas

1. ω₀ = 2, B = 0.2 y Q = 10. En resonancia, A = 1 / (0.2 · 2) = 2.5. Con Ω = 1, A = 1 / √((4 − 1)² + 0.04) ≈ 1 / 3.007 ≈ 0.333.
2. Derivar e^(iΩt) multiplica por iΩ, así que X e^(iΩt) da −Ω² X + iBΩ X + ω₀² X = F. El módulo de X es F dividido entre el módulo de ω₀² − Ω² + iBΩ, que es la raíz de (ω₀² − Ω²)² + B²Ω².
3. La amplitud es máxima donde el denominador es mínimo. Con u = Ω², el radicando es (ω₀² − u)² + B² u, cuya derivada −2(ω₀² − u) + B² se anula en u = ω₀² − B²/2. Con ω₀ = 1 y B = 0.1, Ω = √0.995 ≈ 0.9975, a solo 0.25 % de ω₀.
4. La amplitud decae como e^(−Bt/2) y una oscilación dura 2π / ω₀. Reducirse a la décima parte exige t = 2 ln 10 / B = 2 Q ln 10 / ω₀, es decir, Q ln 10 / π ≈ 50 · 2.303 / 3.14 ≈ 37 oscilaciones.
5. tan φ = 1 exige BΩ = 1 − Ω², es decir, Ω² + 0.1 Ω − 1 = 0, con raíz positiva Ω ≈ 0.951. Del otro lado, el retraso de 135° está en Ω ≈ 1.051. Entre las dos frecuencias hay exactamente B = 0.1, el ancho del pico.
6. Se oyen 2 batidos por segundo, con un tono de 257 Hz cuya intensidad sube y baja.
7. La amplitud en resonancia es 1 / 0.02 = 50. Llegar al 90 % exige e^(−0.01 t) = 0.1, unas 230 unidades de tiempo; el programa necesita un t_final mayor, por ejemplo 800, para medirlo bien.
8. El transitorio decae como e^(−Bt/2), con B = ω₀ / Q. Después de n periodos el factor es e^(−πn / Q). Para que sea 0.1 hacen falta n = Q ln 10 / π ≈ 15 empujones, unos 45 segundos.
9. El cociente entre 20,000 y 20 es 1,000. Repartido en 3,000 pasos iguales en escala logarítmica, cada paso multiplica la frecuencia por 1000^(1/3000) ≈ 1.0023, una separación del 0.23 %, notablemente cercana al 0.2 % que distingue el oído. La coincidencia es en parte casual, porque la cóclea no tiene resonadores independientes, pero indica que su resolución está ajustada a ese orden.
10. En una resonancia forzada, el sistema sin fuerza es estable y la amplitud grande viene de una fuerza con el ritmo justo. En Tacoma, el viento era constante, y lo que cambió fue el sistema mismo: la interacción con el aire hizo que el amortiguamiento efectivo fuera negativo. La traza de la linealización era positiva, el origen era un foco inestable, y la oscilación creció por su cuenta hasta que la estructura falló.

## 15. Conexión con la investigación

La resonancia está detrás de muchas de las tecnologías más precisas que existen. Un reloj de cuarzo usa un cristal que vibra 32,768 veces por segundo con un Q de decenas de miles, y un reloj atómico de cesio, que define el segundo, usa una resonancia de los átomos con un Q de más de diez mil millones. La resonancia magnética nuclear, en la que se basan las imágenes médicas de resonancia, detecta la absorción de energía de los núcleos de hidrógeno cuando una onda de radio coincide con su frecuencia propia en un campo magnético, y la sintonía de una radio es un circuito eléctrico, una bobina y un condensador, que funciona como un oscilador forzado de Q alto.

En neurociencia, la resonancia es una propiedad de muchas neuronas. Algunas responden con más fuerza a estímulos que llegan con cierta frecuencia, gracias a corrientes iónicas que actúan como un resorte, y se las llama neuronas resonadoras, en contraste con las integradoras, que solo suman. La diferencia corresponde a que el reposo de la neurona sea un foco o un nodo, en el lenguaje de la clase 03, y se estudia con las mismas herramientas de la clase 05 del curso de neurocomputación, sobre planos de fase. Y la cóclea activa de la sección 10 se estudia hoy como un sistema que funciona cerca de una bifurcación de Hopf, el paso de un foco estable a un ciclo límite, que es el tema del módulo 04 de este curso.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Helmholtz, "Ueber die physiologischen Ursachen der musikalischen Harmonie", en Projekt Gutenberg](https://projekt-gutenberg.org/authors/hermann-ludwig-ferdinand-von-helmholtz/books/ueber-die-physiologischen-ursachen-der-musikalischen-harmonie/) — la conferencia completa de 1857, con las figuras de la sirena, los diapasones y la cóclea (alemán).

**Gratuitos**

- [MIT OpenCourseWare, 18.03 Differential Equations](https://ocw.mit.edu/courses/18-03-differential-equations-spring-2010/) — las clases sobre la respuesta forzada y la resonancia usan el mismo método complejo de la sección 3 (inglés).
- [Steven Strogatz, *Nonlinear Dynamics and Chaos*, clases en video](https://cosmolearning.org/courses/nonlinear-dynamics-chaos/) — la clase sobre osciladores y la de sincronización discuten el Puente del Milenio (inglés).

**Libro comercial opcional**

- Strogatz, *Nonlinear Dynamics and Chaos* — el capítulo 7 trata los osciladores no lineales y el capítulo 8 su forzamiento (inglés).
