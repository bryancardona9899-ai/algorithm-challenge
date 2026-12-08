# Problema 06 — Product of Array Except Self

## 1. Identificación
- **Número en el reto:** 6 (Semana 2)
- **Nombre del problema:** Product of Array Except Self (LeetCode #238)
- **URL del problema:** https://leetcode.com/problems/product-of-array-except-self/
- **Dificultad:** Medium
- **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
Dado un arreglo de enteros `nums`, debemos devolver un nuevo arreglo `answer` tal que cada posición `answer[i]` sea igual al producto de todos los elementos de `nums` excepto `nums[i]`, sin utilizar la operación de división y en tiempo lineal.
- **Entrada:** Arreglo de números enteros `nums`.
- **Salida esperada:** Arreglo de enteros `answer` de la misma longitud con los productos correspondientes.
- **Restricciones principales:** No se permite dividir el producto total entre cada elemento (lo cual además fallaría cuando existen ceros) y el algoritmo debe ejecutarse en $O(n)$.

## 3. Estrategia de solución
Se utilizan **productos prefijos y sufijos acumulados** directamente sobre el arreglo de salida `answer`:
1. Creamos `answer` de tamaño `n` inicializado con `1`.
2. En una primera pasada de izquierda a derecha, mantenemos el producto acumulado de todos los elementos anteriores (`prefix`), asignándolo a `answer[i]` antes de actualizar `prefix *= nums[i]`.
3. En una segunda pasada de derecha a izquierda, mantenemos el producto acumulado de todos los elementos posteriores (`suffix`), multiplicándolo sobre `answer[i]` antes de actualizar `suffix *= nums[i]`.

Al reutilizar `answer` para almacenar primero los prefijos y luego multiplicarlos por los sufijos, evitamos arreglos intermedios adicionales.

## 4. Complejidad temporal
- **Complejidad:** $O(n)$, donde $n$ es la longitud de `nums`.
- **Justificación:** Se realizan exactamente dos recorridos lineales independientes sobre los $n$ elementos del arreglo, efectuando multiplicaciones y asignaciones en tiempo constante $O(1)$ en cada iteración.

## 5. Complejidad espacial
- **Complejidad:** $O(1)$ de memoria auxiliar (sin contar el arreglo `answer` requerido como salida).
- **Justificación:** Solo se emplean variables escalares (`n`, `prefix`, `suffix`, `i`) además del arreglo de resultado.

## 6. Casos relevantes
- **Caso normal:** `nums = [1, 2, 3, 4]` -> retorna `[24, 12, 8, 6]`.
- **Caso límite:** `nums = [-1, 1, 0, -3, 3]` -> retorna `[0, 0, 9, 0, 0]` (maneja correctamente un cero sin depender de divisiones; si hubiera dos o más ceros, toda la salida es `0`).

## 7. Reflexión breve
Descomponer el producto excepto el índice actual en el producto de la izquierda por el producto de la derecha resuelve tanto la prohibición de dividir como la presencia de ceros en dos pasadas limpias.

## 8. Evidencia y trazabilidad
- **Capturas:** `evidencias/Accepted - Problema6.png` y `evidencias/Identificador - Problema 6.png`
- **URL del envío Accepted:** https://leetcode.com/submissions/detail/2211042815/
- **SHA del commit:** `8df47df`
- **Enlace permanente del commit:** https://github.com/<tu-usuario>/algorithm-challenge/commit/8df47df
- **Fecha y hora del Accepted (UTC-6):** 2026-12-06 14:48
- **Fecha y hora del commit (UTC-6):** 2026-12-06
