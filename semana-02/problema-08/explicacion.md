# Problema 08 — Daily Temperatures

## 1. Identificación
- **Número en el reto:** 8 (Semana 2)
- **Nombre del problema:** Daily Temperatures (LeetCode #739)
- **URL del problema:** https://leetcode.com/problems/daily-temperatures/
- **Dificultad:** Medium
- **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
Dado un arreglo de enteros `temperatures` que representa las temperaturas diarias, debemos devolver un arreglo `answer` donde `answer[i]` indica cuántos días hay que esperar después del día `i` para tener una temperatura más cálida. Si no existe un día futuro más cálido, `answer[i]` debe ser `0`.
- **Entrada:** Arreglo de números enteros `temperatures`.
- **Salida esperada:** Arreglo de enteros con la cantidad de días de espera por cada posición.
- **Restricciones principales:** La comparación es estrictamente mayor (`temperatures[j] > temperatures[i]` con `j > i`) y la solución debe evitar un recorrido cuadrático de fuerza bruta.

## 3. Estrategia de solución
Se utiliza una **pila monótona decreciente** (`stack`) que almacena los índices de los días que aún esperan una temperatura mayor:
1. Inicializamos `answer` con ceros de longitud `n` y una pila vacía `stack`.
2. Recorremos cada día `i`: mientras la pila no esté vacía y `temperatures[i]` sea mayor que la temperatura del índice en el tope de la pila, extraemos `prevIndex = stack.pop()` y calculamos `answer[prevIndex] = i - prevIndex`.
3. Apilamos el índice actual `i` para resolverlo cuando aparezca un día más cálido en el futuro.

Elegí una pila porque permite resolver en orden inverso todos los días previos pendientes en cuanto aparece una temperatura superior.

## 4. Complejidad temporal
- **Complejidad:** $O(n)$, donde $n$ es la longitud de `temperatures`.
- **Justificación:** Aunque hay un `while` dentro del `for`, cada índice se inserta (`push`) en la pila exactamente una vez y se extrae (`pop`) como máximo una vez, por lo que las operaciones totales son $O(n)$.

## 5. Complejidad espacial
- **Complejidad:** $O(n)$ (considerando el arreglo de salida y la pila).
- **Justificación:** En el peor caso (temperaturas estrictamente decrecientes), la pila almacena hasta $n$ índices sin resolver.

## 6. Casos relevantes
- **Caso normal:** `temperatures = [73,74,75,71,69,72,76,73]` -> retorna `[1,1,4,2,1,1,0,0]`.
- **Caso límite:** `temperatures = [90,80,70,60]` (estrictamente decreciente) -> retorna `[0,0,0,0]`, ya que ningún día tiene uno posterior más cálido.

## 7. Reflexión breve
Guardar índices en una pila monótona convierte la búsqueda del "siguiente elemento mayor" de $O(n^2)$ a $O(n)$ al procesar cada día pendiente una sola vez.

## 8. Evidencia y trazabilidad
- **Capturas:** `evidencias/Accepted - Problem8.png` y `evidencias/Identificador - Problema8.png`
- **URL del envío Accepted:** https://leetcode.com/submissions/detail/2211198393/
- **SHA del commit:** `d42f970`
- **Enlace permanente del commit:** https://github.com/<tu-usuario>/algorithm-challenge/commit/d42f970
- **Fecha y hora del Accepted (UTC-6):** 2026-12-06 23:07
- **Fecha y hora del commit (UTC-6):** 2026-12-06
