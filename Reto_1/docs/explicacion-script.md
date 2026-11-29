# Explicación del script de solución

<<<<<<< HEAD:Reto 1/docs/explicacion-script.md
Este documento explica el procesamiento que llevó del CSV de conexiones a la respuesta final:
qué diez figuras colocar en la zona VIP para alcanzar a la mayor cantidad de gente distinta.
=======
Este documento explica el procesamiento aplicado al CSV de conexiones obtenido del endpoint follows del reto: ¿Cuáles y cuántos usuarios colocar en la zona VIP para alcanzar a la mayor cantidad de gente distinta?
>>>>>>> bf3633ca31e9aec37ad8ca78fcd26cccd59ac9a1:Reto_1/docs/explicacion-script.md

## Condiciones del ejercicio

Elegir **de 5 a 10 figuras** con dos condiciones:

1. Que **se sigan todas entre sí**, en ambos sentidos. Un seguimiento unidireccional no cuenta.
2. Que juntas lleguen al **mayor número de fans diferentes**. Si un fan sigue a varios del grupo,
se cuenta una sola vez.

Las dos condiciones se condicionan entre sí: la primera define con quién se puede formar grupo; la
segunda, cuál de esos grupos alcanza a más gente. El script resuelve las dos a la vez.

## Carga de los datos

Leemos `follows.csv`, que es una lista de "A sigue a B". Lo recorremos una vez y guardamos dos
cosas: a quién sigue cada usuario y quién sigue a cada figura.

Los seguidores de cada figura se guardan como *bitsets*. Un **bitset** es un número usado como una
fila de casillas encendidas o apagadas: cada posición (bit) representa a un usuario, y vale 1 si
ese usuario sigue a la figura y 0 si no. Guardar la audiencia así permite dos operaciones muy
rápidas: unir dos audiencias es combinar sus casillas con un "o" lógico, y contar seguidores es
contar las casillas en 1. Lo usamos porque después hay que **unir audiencias muchas veces** para
contar fans únicos; con bitsets esa unión y ese recuento son inmediatos, y eso mantiene el tiempo
de ejecución en minutos.

## Grafo de seguimiento mutuo

De todas las conexiones nos quedamos solo con las recíprocas: ponemos una línea entre dos figuras
**solo si cada una sigue a la otra**. Con eso construimos un grafo de relaciones mutuas entre las
600 figuras. Un **grafo** es simplemente un conjunto de puntos (las figuras) unidos por líneas
(las relaciones); aquí cada línea significa "estas dos figuras se siguen en ambos sentidos".

Usamos este grafo porque el reto exige reciprocidad, no popularidad. Trabajar sobre el total de
seguidores no sirve; hay que trabajar sobre las relaciones mutuas.

## Los círculos son *cliques*

Un **clique** es, dentro de un grafo, un grupo de puntos en el que **todos están conectados con
todos**, sin que falte ninguna línea. Es exactamente lo que pide el enunciado: un círculo donde
nadie queda fuera. Por eso el problema de "encontrar círculos válidos" se reduce a "encontrar
cliques".

Para obtenerlos todos usamos **Bron–Kerbosch**, un algoritmo estándar para encontrar todos los
cliques de un grafo. Funciona de forma recursiva: va formando grupos añadiendo figuras que estén
conectadas con todas las ya incluidas, y descarta las que rompen esa condición. Usamos su variante
con **selección de pivote**, que evita repetir trabajo al no explorar ramas que llevarían a grupos
ya cubiertos. Devuelve todos los grupos mutuos posibles: más de cien mil, el mayor de 14
integrantes. Cualquier círculo válido está contenido en ese conjunto.

## Medir los fans únicos

Falta decidir cuál de esos grupos es el mejor. La condición clave es que un fan compartido por
varias figuras no se cuenta más de una vez. Por eso no sumamos seguidores: calculamos la **unión**
de las audiencias del grupo (la gente distinta a la que llega en total) y descontamos a los
propios miembros, porque una figura no es fan de sí misma.

Esto es el problema de **cobertura máxima**: dado un conjunto de grupos de personas, elegir unos
pocos de forma que, juntos, cubran a la mayor cantidad de gente distinta posible. Coincide con la
advertencia del enunciado de no guiarse por las cifras más altas: no importa quién tiene más
seguidores, sino qué combinación aprovecha mejor al conjunto de la comunidad.

## Encontrar el óptimo sin probarlo todo

Probar todas las combinaciones era inviable por el número de casos. Para obtener la mejor solución
sin ese coste usamos dos ideas.

La primera es una propiedad del problema: **añadir un miembro nunca reduce el alcance** de un
grupo, como mucho lo mantiene (es lo que se llama monotonía). Por tanto el grupo óptimo tiende a
usar el máximo de 10, y eso orienta el orden de búsqueda.

La segunda es **ramificación y poda**, una estrategia para descartar opciones sin examinarlas una
por una. Antes de analizar los subgrupos de un clique, calculamos el alcance del clique completo,
que es el máximo que podría dar cualquiera de sus subgrupos. Si ese máximo no supera al mejor
círculo ya encontrado, descartamos toda la rama de golpe. Recorriendo los candidatos de mayor a
menor alcance, esto elimina casi todo el trabajo y deja solo los que pueden ganar. El resultado es
el **óptimo exacto**, no una aproximación, en un par de minutos.

## Resultado

El círculo ganador es:

```
[80015, 80074, 80149, 80170, 80245, 80288, 80320, 80390, 80443, 80492]
```

Reúne **18.624 fans distintos**. Comparado con la opción directa: las 10 figuras más populares
suman muchos más seguidores sobre el papel, pero sin repetir gente se quedan en unos 13.854
reales, porque comparten buena parte de su audiencia. El círculo óptimo está formado por figuras
con públicos casi sin solapamiento: menos fama individual, más gente distinta en total.

La conclusión del reto: la mejor combinación no es la de los nombres más grandes, sino la que
mejor aprovecha la estructura de conexiones de toda la comunidad.
