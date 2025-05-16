# Investigación

Algoritmo de Floyd-Warshall

**Descripción del Algoritmo:**
El algoritmo de Floyd-Warshall es un algoritmo para encontrar las distancias más cortas entre todos los pares de nodos en un grafo ponderado. Es un algoritmo dinámico que utiliza una matriz para almacenar las distancias entre los nodos y actualiza esta matriz iterativamente.

**Pasos del Algoritmo:**
1. Inicializar una matriz de distancias, donde la distancia entre cada par de nodos se establece en el peso de la arista que los conecta, o infinito si no hay conexión directa.
2. Para cada nodo intermedio k, actualizar la matriz de distancias para cada par de nodos (i, j) de la siguiente manera:
   - Si la distancia de i a j es mayor que la distancia de i a k más la distancia de k a j, entonces actualizar la distancia de i a j.
3. Repetir el proceso para todos los nodos intermedios.

**Complejidad del Algoritmo:**
El algoritmo de Floyd-Warshall tiene una complejidad temporal de O(V^3), donde V es el número de nodos en el grafo. Esto lo hace menos eficiente para grafos muy grandes, pero es útil para grafos densos o cuando se necesita conocer las distancias entre todos los pares de nodos.

**Ejemplo de Aplicación:**
Supongamos que tenemos un grafo que representa un sistema de transporte público en una ciudad, donde los nodos son estaciones y las aristas son rutas de autobuses con tiempos de viaje. El algoritmo de Floyd-Warshall puede ayudar a determinar el tiempo más corto necesario para viajar entre cualquier par de estaciones.

## Ejemplo de implementación en Java
Esta [implementación del algoritmo de Floyd-Warshall](https://github.com/Hecta18/HT10/blob/main/FloydWarshall.java) es una forma sencilla de calcular las distancias más cortas entre todos los pares de nodos en un grafo ponderado.

### Explicación del Código

1. **Clase `FloydWarshall`:** Esta clase contiene la implementación del algoritmo de Floyd-Warshall. Tiene dos matrices: `dist` para almacenar las distancias más cortas y `next` para reconstruir los caminos.

2. **Constructor `FloydWarshall(int vertices)`:** 
   - Inicializa las matrices `dist` y `next`.
   - La matriz `dist` se inicializa con `0` para las distancias de un nodo a sí mismo y `INF` (infinito) para las distancias entre nodos diferentes.
   - La matriz `next` se inicializa con `-1`, lo que indica que no hay un camino conocido entre los nodos al principio.

3. **Método `addEdge(int u, int v, int weight)`:**
   - Este método permite agregar una arista al grafo. Se establece el peso de la arista entre los nodos `u` y `v` en la matriz `dist`.
   - También se actualiza la matriz `next` para indicar que el siguiente nodo en el camino desde `u` a `v` es `v`.

4. **Método `floydWarshall()`:**
   - Este es el núcleo del algoritmo. Utiliza tres bucles anidados para iterar sobre todos los pares de nodos `(i, j)` y un nodo intermedio `k`.
   - Si se encuentra un camino más corto a través del nodo intermedio `k`, se actualiza la distancia en la matriz `dist` y se actualiza la matriz `next` para reflejar el nuevo camino.

5. **Método `printSolution()`:**
   - Este método imprime la matriz de distancias más cortas. Si la distancia es `INF`, se imprime "INF" para indicar que no hay un camino entre esos nodos.

6. **Método `printPath(int u, int v)`:**
   - Este método reconstruye e imprime el camino más corto entre los nodos `u` y `v` utilizando la matriz `next`.
   - Si no hay un camino entre `u` y `v`, se informa al usuario.

7. **Método `main(String[] args)`:**
   - Este es el punto de entrada del programa. Se crea una instancia de la clase `FloydWarshall` con 4 nodos.
   - Se agregan varias aristas al grafo con sus respectivos pesos.
   - Se llama al método `floydWarshall()` para calcular las distancias más cortas.
   - Finalmente, se imprime la matriz de distancias y se muestran los caminos más cortos entre algunos pares de nodos.