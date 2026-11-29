# Documentación del script de solución

### Universidad Católica Luis Amigó

### Equipo CODERS2026

### Integrantes:

- Juan Felipe Rendón Herrera
- Juan José Sánchez Nuno
- Santiago Chavarría Valencia

Este documento contempla la explicación de como fue el proceso realizado para llegar a la respuesta del reto 1. Desde la carga de los datos hasta la construcción de los algoritmos que nos permitierón formular la respuesta.

### Contexto y condiciones del reto

En un concierto organizado por la productora C3 se tiene destinada una zona exclusiva VIP (la chocita) para figuras con influencia en redes sociales.

Se pide encontrar un grupo de 5 a 10 de estos usuarios que cumplan con las siguientes condiciones

1. Las figuras invitados deben de seguirse mutuamente
2. La combinación de estas figuras maximice la cantidad de seguidores únicos.

Estas condiciones son dependientes entre si. La primera nos permitirá definir cuales figuras conformaran el grupo y la segunda nos solicita cual de estos grupos alcanza mas gente.

## Carga de los datos

Luego de ingresar al endpoint protegido del staff, pudimos descargar los datos (follows.csv), el cual es una lista que nos permite saber si "A" sigue a "B".

En este punto, recorremos los datos y guardamos la siguiente información: 

- A quién sigue cada usuario
- Quién sigue a cada figura

Al hacer el recorrido, los seguidores de cada figura los guardamos como un bitset. Esta estrategia consiste guardar cada registro bajo una lógica booleana. Cada bit representa a un usuario, dónde un valor de 1 significa que el usuario sigue a la figura y 0 significa que no. Hacer esto, nos permite realizar dos operaciones que son necesarias para hallar la respuesta. Unir audiencias, por medio de sentencias "or" y contar seguidores contando la cantidad de "1".  

## Grafo de seguimiento mutuo

De las conexiones, unicamente nos interesan las que son recíprocas. Por ello, creamos la relación entre dos figuras si y solo si se siguen la una a la otra. Así obtenemos el grafo de las relaciones mutuas entre todas las figuras. Creando este grafo, logramos construir un conjunto de puntos (que representan a las figuras) unidos por líneas (las relaciones); permitiendonos determinar cuales combinaciones cumplen con la condición de reciprocidad y así delimitar las opciones.

## Encontrar los círculos válidos

Dada la restricción de que debemos de garantizar que el círculo de figuras esté conectado completamente de forma mutua, debemos de recurrir a un concepto llamado cliques. Dentro de un grafo, un clique es un grupo de puntos en el que todos estan conectados con todos. Es por esta razón, que nos centramos en encontrar los puntos que cuenten con esta característica.

Para lograr hallar los cliques, usamos el algoritmo **Bron–Kerbosch,** el cual es un estándar para este objetivo. Funciona de forma recursiva construyendo grupos añadiendo figuras que estén conectadas con todas las ya incluidas, mientras que también descarta las que no cumplen con esa condición.  Optamos por usar la variante del algoritmo que contempla la selección de pivote, evitando repetir trabajo al no explorar ramas que llevarían a grupos ya cubiertos. Esto nos devuelve todos los grupos mutuos posibles, y es en este conjunto donde encontraremos nuestra combinación válida.

## Contar los fans únicos

Ahora, debemos de encontrar cuál de todos los grupos es el mejor. La restricción clave es que un fan que sigue a varias figuras se cuenta solo una vez. Por ello, no sumamos directamente los seguidores, si no que calculamos la union de las audiencias del grupo y excluimos a las propias figuras, dado que una figura no es fan de sí misma.

## Encontrar el grupo óptimo

El número de posibles combinaciones hacía que probar una por una fuera inviable. En ese orden de ideas, nos basamos en dos ideas para guiar la búsqueda de la solución.  
La primera, es partir desde la premisa propia del mismo ejercicio. Añadir un miembro al grupo de figuras nunca reduce el alcance, como mucho lo mantiene. Por lo tanto, optamos por mantener el máximo de 10 figuras dentro del grupo, eso nos delimitó el orden de la búsqueda.

La segunda es una estrategia llamada ramificación y poda, la cual nos sirve para descartar opciones sin examinar una por una. Antes de analizar los subgrupos de un clique, se hace el cálculo del alcance del clique completo, que es el máximo que podría dar cualquiera de sus subgrupos. Si ese máximo no supera al mejor círculo ya encontrado, se descarta toda la rama de golpe. De esta manera, recorremos de mayor a menor alcance, ahorrando gran parte del trabajo y mapea solo las figuras que aportan a nuestra solucion.

## Solución

Finalmente, obtuvimos el círulo ganador: [80015, 80074, 80149, 80170, 80245, 80288, 80320, 80390, 80443, 80492].

Este circulo reune 18.624 fans distintos. A diferencia que si se hubiera optado por la opción mas directa: Usar las 10 figuras con mas seguidores, pero sin repetir fans, solo obtenemos 13.854 válidos.

En conclusión, la mejor combinación no es la de las figuras con mayor cantidad de seguidores, sino la que mejor aprovecha la estructura de conexiones de toda la comunidad.

