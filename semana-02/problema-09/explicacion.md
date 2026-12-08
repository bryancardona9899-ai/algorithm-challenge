# Problema 09 — Koko Eating Bananas

## 1. Identificación
- **Número en el reto:** 9 (Semana 2)
- **Nombre del problema:** Koko Eating Bananas (LeetCode #875)
- **URL del problema:** https://leetcode.com/problems/koko-eating-bananas/
- **Dificultad:** Medium
- **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
Dado un arreglo `piles` donde cada valor indica la cantidad de plátanos en una pila y un entero `h` con el total de horas disponibles, debemos encontrar la velocidad mínima entera `k` (plátanos por hora) que permita comer todas las pilas en `h` horas o menos. En cada hora se elige una pila y se comen hasta `k` plátanos; si la pila tiene menos de `k`, se termina y no se continúa con otra pila en esa misma hora.
- **Entrada:** Arreglo de enteros positivos `piles` y entero `h` (`h >= piles.length`).
- **Salida esperada:** Entero positivo correspondiente a la velocidad mínima válida `k`.
- **Restricciones principales:** Cada pila requiere `Math.ceil(pile / k)` horas y la suma total de horas no debe superar `h`.

## 3. Estrategia de solución
Se aplica **búsqueda binaria sobre el espacio de respuestas** (`[1, max(piles)]`):
1. Definimos el rango de velocidades posibles entre `left = 1` y `right = Math.max(...piles)`.
2. Calculamos el punto medio `mid = Math.floor((left + right) / 2)` y sumamos las horas necesarias para comer todas las pilas a velocidad `mid` (`hoursNeeded += Math.ceil(pile / mid)`).
3. Si `hoursNeeded <= h`, la velocidad `mid` es factible y buscamos una aún menor ajustando `right = mid`; de lo contrario, descartamos velocidades lentas con `left = mid + 1`.
4. Cuando `left === right`, devolvemos `left` como la velocidad mínima factible.

No se requieren estructuras auxiliares; la monotonicidad de la función de tiempo respecto a la velocidad permite usar búsqueda binaria directamente.

## 4. Complejidad temporal
- **Complejidad:** $O(n \log m)$, donde $n$ es la cantidad de pilas en `piles` y $m$ es el tamaño máximo de una pila (`Math.max(...piles)`).
- **Justificación:** La búsqueda binaria realiza $O(\log m)$ iteraciones y en cada una recorre las $n$ pilas en $O(n)$ para calcular las horas requeridas.

## 5. Complejidad espacial
- **Complejidad:** $O(1)$.
- **Justificación:** Solo se utilizan variables escalares (`left`, `right`, `mid`, `hoursNeeded`, `pile`), sin estructuras de datos adicionales.

## 6. Casos relevantes
- **Caso normal:** `piles = [3, 6, 7, 11]`, `h = 8` -> retorna `4` (`1 + 2 + 2 + 3 = 8` horas).
- **Caso límite:** `piles = [30, 11, 23, 4, 20]`, `h = 5` (cuando `h` es exactamente igual al número de pilas) -> retorna `30`, que es la pila más grande.

## 7. Reflexión breve
Identificar que el espacio de velocidades tiene comportamiento monótono permite reemplazar una búsqueda lineal de velocidades por búsqueda binaria, reduciendo drásticamente el tiempo cuando las pilas son muy grandes.

## 8. Evidencia y trazabilidad
- **Capturas:** `evidencias/Accepted - Problema9.png` y `evidencias/Identificador - Problema9.png`
- **URL del envío Accepted:** https://leetcode.com/submissions/detail/2211918183/
- **SHA del commit:** `6c2f6f5`
- **Enlace permanente del commit:** https://github.com/<tu-usuario>/algorithm-challenge/commit/6c2f6f5
- **Fecha y hora del Accepted (UTC-6):** 2026-12-07 20:37
- **Fecha y hora del commit (UTC-6):** 2026-12-07
