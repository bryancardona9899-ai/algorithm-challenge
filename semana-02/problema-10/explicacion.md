# Problema 10 — Binary Tree Level Order Traversal

## 1. Identificación
- **Número en el reto:** 10 (Semana 2)
- **Nombre del problema:** Binary Tree Level Order Traversal (LeetCode #102)
- **URL del problema:** https://leetcode.com/problems/binary-tree-level-order-traversal/
- **Dificultad:** Medium
- **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
Dado el nodo raíz `root` de un árbol binario, debemos devolver el recorrido por niveles (level-order traversal) de los valores de sus nodos, agrupados de izquierda a derecha nivel por nivel en un arreglo de arreglos.
- **Entrada:** Nodo raíz `root` de un árbol binario (`TreeNode | null`).
- **Salida esperada:** Arreglo bidimensional `number[][]` donde cada subarreglo representa un nivel del árbol desde la raíz hacia las hojas.
- **Restricciones principales:** Si el árbol está vacío (`root === null`), se debe devolver un arreglo vacío `[]`.

## 3. Estrategia de solución
Se utiliza un recorrido en anchura (**BFS — Breadth-First Search**) apoyado en una cola FIFO (`queue`):
1. Si `root` es nulo, retornamos `[]` de inmediato.
2. Inicializamos `queue = [root]` y un arreglo `result = []`.
3. Mientras `queue` no esté vacía, capturamos la cantidad exacta de nodos del nivel actual (`levelSize = queue.length`) y creamos `currentLevel = []`.
4. Procesamos exactamente `levelSize` nodos extrayéndolos del frente de la cola (`queue.shift()`), guardando `node.val` en `currentLevel` y encolando sus hijos izquierdo y derecho si existen.
5. Al terminar el ciclo del nivel, agregamos `currentLevel` a `result`.

Elegí una cola FIFO porque garantiza procesar todos los nodos de profundidad $d$ antes de pasar a los de profundidad $d + 1$.

## 4. Complejidad temporal
- **Complejidad:** $O(n)$, donde $n$ es el número total de nodos del árbol binario (o $O(n^2)$ en el peor caso teórico usando `Array.prototype.shift()` sobre un arreglo nativo de JavaScript, aunque $O(n)$ en número de visitas de nodos para las restricciones de LeetCode).
- **Justificación:** Cada nodo del árbol se encola y desencola exactamente una vez, realizando operaciones constantes por nodo.

## 5. Complejidad espacial
- **Complejidad:** $O(n)$.
- **Justificación:** En el peor caso (un árbol binario completo o balanceado), el último nivel contiene hasta $\lceil n / 2 \rceil$ nodos simultáneamente dentro de `queue`, además del arreglo `result` que almacena los $n$ valores.

## 6. Casos relevantes
- **Caso normal:** `root = [3, 9, 20, null, null, 15, 7]` -> retorna `[[3], [9, 20], [15, 7]]`.
- **Caso límite:** `root = []` -> retorna `[]`; `root = [1]` -> retorna `[[1]]`.

## 7. Reflexión breve
Fijar `levelSize = queue.length` al inicio de cada iteración separa con precisión cada nivel del árbol sin necesidad de almacenar pares `[nodo, nivel]` en la cola.

## 8. Evidencia y trazabilidad
- **Capturas:** `evidencias/Accepted - Problema10.png` y `evidencias/Identificador - Problema10.png`
- **URL del envío Accepted:** https://leetcode.com/submissions/detail/2211935732/
- **SHA del commit:** `75578fb`
- **Enlace permanente del commit:** https://github.com/<tu-usuario>/algorithm-challenge/commit/75578fb
- **Fecha y hora del Accepted (UTC-6):** 2026-12-07 21:21
- **Fecha y hora del commit (UTC-6):** 2026-12-07
