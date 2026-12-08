# Problema 07 — Top K Frequent Elements

## 1. Identificación
- **Número en el reto:** 7 (Semana 2)
- **Nombre del problema:** Top K Frequent Elements (LeetCode #347)
- **URL del problema:** https://leetcode.com/problems/top-k-frequent-elements/
- **Dificultad:** Medium
- **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
Dado un arreglo de números enteros `nums` y un entero `k`, debemos devolver los `k` elementos que aparecen con mayor frecuencia en `nums`.
- **Entrada:** Arreglo de enteros `nums` y entero `k`.
- **Salida esperada:** Arreglo con los `k` elementos más frecuentes (en cualquier orden).
- **Restricciones principales:** La respuesta es única en los casos de prueba y el algoritmo debe ser más eficiente que ordenar todo el arreglo cuando sea posible.

## 3. Estrategia de solución
Se combina un `Map` de frecuencias con **ordenamiento por cubetas (bucket sort)** indexado por frecuencia:
1. Recorremos `nums` y contamos cuántas veces aparece cada número usando `freqMap`.
2. Creamos un arreglo `buckets` de tamaño `nums.length + 1` donde el índice representa la frecuencia y cada posición guarda los números que tienen esa frecuencia.
3. Recorremos `buckets` desde la frecuencia más alta (`nums.length`) hacia abajo, agregando elementos a `result` hasta completar `k` elementos.

Elegí cubetas indexadas por frecuencia porque ninguna frecuencia puede exceder `nums.length`, evitando ordenar pares `[elemento, frecuencia]`.

## 4. Complejidad temporal
- **Complejidad:** $O(n)$, donde $n$ es la longitud de `nums`.
- **Justificación:** Contar frecuencias toma $O(n)$, distribuir en `buckets` toma $O(n)$ y recorrer las cubetas en orden descendente toma como máximo $O(n)$ en total.

## 5. Complejidad espacial
- **Complejidad:** $O(n)$.
- **Justificación:** `freqMap`, `buckets` y `result` almacenan a lo sumo $n$ elementos o cubetas proporcionales al tamaño de `nums`.

## 6. Casos relevantes
- **Caso normal:** `nums = [1, 1, 1, 2, 2, 3]`, `k = 2` -> retorna `[1, 2]`.
- **Caso límite:** `nums = [1]`, `k = 1` -> retorna `[1]`.

## 7. Reflexión breve
Acotar la frecuencia máxima a `nums.length` permite usar un arreglo de cubetas para obtener los `k` elementos más frecuentes en tiempo lineal.

## 8. Evidencia y trazabilidad
- **Capturas:** `evidencias/Accepted - Problema7.png` y `evidencias/Identificador - Problema7.png`
- **URL del envío Accepted:** https://leetcode.com/submissions/detail/2211170479
- **SHA del commit:** `e1cedc7`
- **Enlace permanente del commit:** https://github.com/<tu-usuario>/algorithm-challenge/commit/e1cedc7
- **Fecha y hora del Accepted (UTC-6):** 2026-12-06 22:21
- **Fecha y hora del commit (UTC-6):** 2026-12-06
