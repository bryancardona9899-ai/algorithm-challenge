# Problema 03 — 3Sum

## 1. Identificación
- **Número en el reto:** 3 (Semana 1)
- **Nombre del problema:** 3Sum (LeetCode #15)
- **URL del problema:** https://leetcode.com/problems/3sum/
- **Dificultad:** Medium
- **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
Dado un arreglo de números enteros `nums`, debemos devolver todas las tripletas únicas `[nums[i], nums[j], nums[k]]` con índices distintos (`i != j`, `i != k`, `j != k`) tales que `nums[i] + nums[j] + nums[k] == 0`.
- **Entrada:** Arreglo de enteros `nums`.
- **Salida esperada:** Arreglo de arreglos con las tripletas válidas sin duplicados.
- **Restricciones principales:** La solución no debe contener tripletas repetidas y el orden de los elementos dentro de la salida no importa.

## 3. Estrategia de solución
Se combina **ordenamiento ascendente** con la técnica de **dos punteros**:
1. Ordenamos `nums` de menor a mayor (`nums.sort((a, b) => a - b)`).
2. Fijamos un primer elemento `nums[i]` y omitimos valores repetidos (`i > 0 && nums[i] === nums[i - 1]`) para evitar tripletas duplicadas; si `nums[i] > 0`, terminamos porque no es posible sumar cero.
3. Con dos punteros (`left = i + 1` y `right = nums.length - 1`), evaluamos `sum = nums[i] + nums[left] + nums[right]`:
   - Si `sum === 0`, guardamos la tripleta y avanzamos ambos punteros saltando valores iguales adyacentes.
   - Si `sum < 0`, incrementamos `left` para aumentar la suma.
   - Si `sum > 0`, decrementamos `right` para reducirla.

## 4. Complejidad temporal
- **Complejidad:** $O(n^2)$, donde $n$ es la longitud de `nums`.
- **Justificación:** Ordenar el arreglo toma $O(n \log n)$ y para cada uno de los $n$ elementos fijados por `i`, los punteros `left` y `right` recorren el subarreglo restante en $O(n)$, dando $O(n \log n + n^2) = O(n^2)$.

## 5. Complejidad espacial
- **Complejidad:** $O(1)$ auxiliar (o $O(\log n)$ considerando la pila del algoritmo de ordenamiento, sin contar el arreglo de salida).
- **Justificación:** No se utilizan tablas hash ni conjuntos auxiliares; únicamente variables de control e índices sobre el mismo arreglo ordenado.

## 6. Casos relevantes
- **Caso normal:** `nums = [-1, 0, 1, 2, -1, -4]` -> retorna `[[-1, -1, 2], [-1, 0, 1]]`.
- **Caso límite:** `nums = [0, 0, 0, 0]` -> retorna `[[0, 0, 0]]` sin duplicar la tripleta; `nums = [1, 2, 3]` -> retorna `[]` porque todos son positivos.

## 7. Reflexión breve
Ordenar previamente el arreglo simplifica tanto la búsqueda en $O(n)$ con dos punteros como el descarte inmediato de elementos duplicados sin depender de estructuras extra para filtrar repeticiones.

## 8. Evidencia y trazabilidad
- **Capturas:** `evidencias/Accepted - Problema3.png` y `evidencias/Identificador - Problema3.png`
- **URL del envío Accepted:** https://leetcode.com/submissions/detail/2210559479/
- **SHA del commit:** `8ea58b1`
- **Enlace permanente del commit:** https://github.com/<tu-usuario>/algorithm-challenge/commit/8ea58b1
- **Fecha y hora del Accepted (UTC-6):** 2026-12-05 23:50
- **Fecha y hora del commit (UTC-6):** 2026-12-06
