# Problema 01 — Longest Substring Without Repeating Characters

## 1. Identificación
- **Número en el reto:** 1 (Semana 1)
- **Nombre del problema:** Longest Substring Without Repeating Characters (LeetCode #3)
- **URL del problema:** https://leetcode.com/problems/longest-substring-without-repeating-characters/
- **Dificultad:** Medium
- **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
Dado un string `s`, debemos encontrar la longitud de la subcadena contigua más larga sin caracteres repetidos.
- **Entrada:** Cadena de caracteres `s`.
- **Salida esperada:** Número entero con la longitud máxima válida.
- **Restricciones principales:** La subcadena debe ser contigua y no puede tener duplicados dentro de la ventana actual.

## 3. Estrategia de solución
Se usa ventana deslizante con dos punteros (`left` y `right`) y un `Map` (`lastSeen`) para registrar el último índice de cada carácter:
1. Recorremos `s` con `right` de izquierda a derecha.
2. Si `s[right]` ya está en `lastSeen` con índice mayor o igual a `left`, movemos `left` a `lastSeen.get(char) + 1` para quitar el duplicado de la ventana activa.
3. Actualizamos `lastSeen` con `right` y calculamos `maxLength` con `right - left + 1`.

## 4. Complejidad temporal
- **Complejidad:** $O(n)$, donde $n$ es la longitud de `s`.
- **Justificación:** `right` recorre `s` una sola vez y `left` solo avanza sin retroceder, con operaciones de `Map` en tiempo promedio $O(1)$.

## 5. Complejidad espacial
- **Complejidad:** $O(\min(n, m))$, donde $n$ es la longitud de `s` y $m$ es el tamaño del conjunto de caracteres posibles.
- **Justificación:** El `Map` almacena como máximo una entrada por carácter distinto encontrado.

## 6. Casos relevantes
- **Caso normal:** `s = "abcabcbb"` -> retorna `3` (`"abc"`).
- **Caso límite:** `s = ""` -> retorna `0`; en `s = "abba"`, validar `lastSeen.get(char) >= left` evita que `left` retroceda fuera de la ventana actual.

## 7. Reflexión breve
Revisar `lastSeen.get(char) >= left` antes de mover `left` evita que un carácter repetido fuera de la ventana activa haga retroceder el inicio del rango.

## 8. Evidencia y trazabilidad
- **Capturas:** `evidencias/Accepted - Problema1.png` y `evidencias/Identificador - Problema1.png`
- **URL del envío Accepted:** https://leetcode.com/submissions/detail/2210405739/
- **SHA del commit:** `84b7c49`
- **Enlace permanente del commit:** https://github.com/<tu-usuario>/algorithm-challenge/commit/84b7c49
- **Fecha y hora del Accepted (UTC-6):** 2026-12-05 20:28
- **Fecha y hora del commit (UTC-6):** 2026-12-05
