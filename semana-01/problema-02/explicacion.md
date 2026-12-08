# Problema 02 — Container With Most Water

## 1. Identificación
- **Número en el reto:** 2 (Semana 1)
- **Nombre del problema:** Container With Most Water (LeetCode #11)
- **URL del problema:** https://leetcode.com/problems/container-with-most-water/
- **Dificultad:** Medium
- **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
Dado un arreglo `height` de enteros no negativos donde cada valor representa la altura de una línea vertical en su índice, debemos escoger dos líneas que junto con el eje x formen un recipiente con la mayor área de agua posible.
- **Entrada:** Arreglo de números enteros no negativos `height`.
- **Salida esperada:** Número entero con el área máxima obtenida.
- **Restricciones principales:** El ancho entre dos índices `i` y `j` es `j - i` (con `i < j`) y la altura está limitada por la línea más baja (`Math.min(height[i], height[j])`).

## 3. Estrategia de solución
Se aplica la técnica de **dos punteros** iniciando en los extremos del arreglo (`left = 0` y `right = height.length - 1`):
1. Calculamos el área actual como `(right - left) * Math.min(height[left], height[right])` y actualizamos `maxWater` si supera el máximo previo.
2. Avanzamos hacia adentro el puntero con menor altura (`height[left] < height[right] ? left++ : right--`), ya que mover la línea más alta no puede aumentar la altura limitante mientras el ancho disminuye.
3. Repetimos hasta que `left` deje de ser menor que `right`.

No se usan estructuras auxiliares grandes; solo variables escalares para punteros y cálculos.

## 4. Complejidad temporal
- **Complejidad:** $O(n)$, donde $n$ es la longitud de `height`.
- **Justificación:** Los dos punteros se mueven hacia el centro en cada paso y se cruzan como máximo tras $n - 1$ iteraciones, realizando operaciones constantes en cada ciclo.

## 5. Complejidad espacial
- **Complejidad:** $O(1)$.
- **Justificación:** Solo se utilizan unas cuantas variables escalares (`left`, `right`, `maxWater`, `width`, `minHeight`, `area`), sin memoria adicional proporcional a `n`.

## 6. Casos relevantes
- **Caso normal:** `height = [1,8,6,2,5,4,8,3,7]` -> retorna `49` (entre índices `1` y `8`, con altura mínima `7` y ancho `7`).
- **Caso límite:** `height = [1,1]` -> retorna `1` (ancho `1` y altura mínima `1`).

## 7. Reflexión breve
Mover siempre el puntero de menor altura descarta de forma segura pares que no pueden mejorar el área actual y permite resolver el problema en tiempo lineal en lugar de revisar todos los pares en $O(n^2)$.

## 8. Evidencia y trazabilidad
- **Capturas:** `evidencias/Accepted - Problema2.png` y `evidencias/Identificador - Problema2.png`
- **URL del envío Accepted:** https://leetcode.com/submissions/detail/2210539631/
- **SHA del commit:** `18fe8d2`
- **Enlace permanente del commit:** https://github.com/<tu-usuario>/algorithm-challenge/commit/18fe8d2
- **Fecha y hora del Accepted (UTC-6):** 2026-12-05 23:11
- **Fecha y hora del commit (UTC-6):** 2026-12-05
