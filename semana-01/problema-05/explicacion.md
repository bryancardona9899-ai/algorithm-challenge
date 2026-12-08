# Problema 05 — Merge Intervals

## 1. Identificación
- **Número en el reto:** 5 (Semana 1)
- **Nombre del problema:** Merge Intervals (LeetCode #56)
- **URL del problema:** https://leetcode.com/problems/merge-intervals/
- **Dificultad:** Medium
- **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
Dado un arreglo de intervalos `intervals` donde cada elemento es `[start_i, end_i]`, debemos fusionar todos los intervalos que se superpongan y devolver un arreglo con los intervalos disjuntos resultantes.
- **Entrada:** Arreglo de pares `[start, end]` de números enteros.
- **Salida esperada:** Arreglo de intervalos combinados sin traslapes.
- **Restricciones principales:** Dos intervalos se consideran superpuestos si el inicio del siguiente es menor o igual al final del intervalo acumulado (`current[0] <= last[1]`).

## 3. Estrategia de solución
Se combina **ordenamiento por inicio** con un recorrido lineal acumulando intervalos fusionados:
1. Ordenamos `intervals` de forma ascendente según su límite inferior (`a[0] - b[0]`).
2. Inicializamos `merged` con el primer intervalo `[intervals[0]]`.
3. Recorremos desde el índice `1` comparando `current` con `last` (el último intervalo en `merged`):
   - Si `current[0] <= last[1]`, hay superposición, así que extendemos `last[1] = Math.max(last[1], current[1])`.
   - En caso contrario, agregamos `current` como un nuevo intervalo independiente en `merged`.

## 4. Complejidad temporal
- **Complejidad:** $O(n \log n)$, donde $n$ es la cantidad de intervalos en `intervals`.
- **Justificación:** Ordenar los $n$ intervalos toma $O(n \log n)$ y el recorrido posterior para fusionar toma tiempo lineal $O(n)$, dominando el término $O(n \log n)$.

## 5. Complejidad espacial
- **Complejidad:** $O(n)$ (o $O(\log n)$ auxiliar si no se cuenta el arreglo de salida).
- **Justificación:** El arreglo `merged` almacena hasta $n$ intervalos en el peor caso cuando no existen superposiciones, además del espacio de ordenamiento.

## 6. Casos relevantes
- **Caso normal:** `intervals = [[1,3],[2,6],[8,10],[15,18]]` -> fusiona `[1,3]` y `[2,6]` en `[1,6]`, devolviendo `[[1,6],[8,10],[15,18]]`.
- **Caso límite:** `intervals = [[1,4],[4,5]]` -> al tener `4 <= 4` (extremo tocándose), se fusionan en `[[1,5]]`.

## 7. Reflexión breve
Ordenar por el inicio permite que cualquier intervalo que se traslape con el grupo actual aparezca contiguo, reduciendo la fusión a una sola pasada lineal.

## 8. Evidencia y trazabilidad
- **Capturas:** `evidencias/Accepted - Problema5.png` y `evidencias/Identificador - Problema5.png`
- **URL del envío Accepted:** https://leetcode.com/submissions/detail/2210600944/
- **SHA del commit:** `45eefcd`
- **Enlace permanente del commit:** https://github.com/<tu-usuario>/algorithm-challenge/commit/45eefcd
- **Fecha y hora del Accepted (UTC-6):** 2026-12-06 01:05
- **Fecha y hora del commit (UTC-6):** 2026-12-06
