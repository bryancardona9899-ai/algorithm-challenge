# Problema 04 — Group Anagrams

## 1. Identificación
- **Número en el reto:** 4 (Semana 1)
- **Nombre del problema:** Group Anagrams (LeetCode #49)
- **URL del problema:** https://leetcode.com/problems/group-anagrams/
- **Dificultad:** Medium
- **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
Dado un arreglo de cadenas de texto `strs`, debemos agrupar juntas aquellas palabras que sean anagramas entre sí (es decir, que contengan exactamente los mismos caracteres con las mismas frecuencias, aunque en distinto orden).
- **Entrada:** Arreglo de strings `strs`.
- **Salida esperada:** Arreglo de arreglos de strings, donde cada subarreglo contiene un grupo de anagramas.
- **Restricciones principales:** El orden de los grupos y de las palabras dentro de cada grupo no está restringido; al menos debe haber un elemento o cadenas vacías según las restricciones de entrada.

## 3. Estrategia de solución
Se utiliza un `Map` (`groups`) cuya clave canónica es cada palabra ordenada alfabéticamente:
1. Recorremos cada `word` en `strs`.
2. Generamos su clave `key = word.split('').sort().join('')`, de modo que todos los anagramas compartan exactamente la misma clave.
3. Si `key` aún no existe en `groups`, inicializamos un arreglo vacío; luego agregamos `word` al arreglo correspondiente.
4. Al finalizar el recorrido, convertimos los valores del `Map` en un arreglo con `Array.from(groups.values())`.

Elegí `Map` porque asocia de forma directa cada clave ordenada con su grupo de palabras en tiempo promedio constante.

## 4. Complejidad temporal
- **Complejidad:** $O(n \cdot k \log k)$, donde $n$ es la cantidad de palabras en `strs` y $k$ es la longitud máxima de una palabra.
- **Justificación:** Para cada una de las $n$ cadenas se ordenan sus caracteres en $O(k \log k)$ y se inserta en el `Map` en tiempo promedio $O(1)$.

## 5. Complejidad espacial
- **Complejidad:** $O(n \cdot k)$.
- **Justificación:** El `Map` y el arreglo de respuesta almacenan todas las $n$ palabras de longitud hasta $k$ agrupadas en sus respectivas listas.

## 6. Casos relevantes
- **Caso normal:** `strs = ["eat","tea","tan","ate","nat","bat"]` -> agrupa `["eat","tea","ate"]`, `["tan","nat"]` y `["bat"]`.
- **Caso límite:** `strs = [""]` -> devuelve `[[""]]`; `strs = ["a"]` -> devuelve `[["a"]]`.

## 7. Reflexión breve
Normalizar cada palabra ordenando sus letras crea una firma única por grupo de anagramas, evitando comparaciones carácter por carácter entre pares de palabras.

## 8. Evidencia y trazabilidad
- **Capturas:** `evidencias/Accepted - Problema4.png` y `evidencias/Identificador - Problema4.png`
- **URL del envío Accepted:** https://leetcode.com/submissions/detail/2210584909/
- **SHA del commit:** `f3ac168`
- **Enlace permanente del commit:** https://github.com/<tu-usuario>/algorithm-challenge/commit/f3ac168
- **Fecha y hora del Accepted (UTC-6):** 2026-12-06 00:36
- **Fecha y hora del commit (UTC-6):** 2026-12-06
