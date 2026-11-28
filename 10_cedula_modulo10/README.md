# Validar cédula dominicana con el módulo 10

Nombre: Jordany Sosa | Matrícula: 100599903 | Sección: INF5170-1

## Qué hace
Una página web donde se escribe una cédula (con o sin guiones) y dice si es válida o inválida.

## Algoritmo del módulo 10
1. Se toman los primeros 10 dígitos y se multiplican por 1, 2, 1, 2, 1, 2, 1, 2, 1, 2.
2. Si un producto es de dos cifras, se suman sus cifras (por ejemplo 14 pasa a ser 1 + 4 = 5).
3. Se suman todos los resultados.
4. El dígito verificador es (10 - suma % 10) % 10.
5. Si ese número es igual al dígito 11 de la cédula, es válida.

## Ejemplo
Cédula 00101234563 (inventada para la prueba):
- Dígitos: 0 0 1 0 1 2 3 4 5 6
- Multiplicados: 0 0 1 0 1 4 3 8 5 12 -> el 12 pasa a ser 3
- Suma: 0+0+1+0+1+4+3+8+5+3 = 25
- Dígito verificador: (10 - 5) % 10 = 5

Como el dígito 11 de esa cédula es 3 y no 5, el sistema la marca inválida y dice que debería ser 5.

## Cómo usarlo
Abrir `index.html` en el navegador. También se puede publicar con GitHub Pages (Settings > Pages > main).

## Validaciones
- Debe tener exactamente 11 dígitos.
- Acepta guiones y espacios.

## Uso de inteligencia artificial
Usé Claude como apoyo para entender el algoritmo, escribir el código y comprobar los ejemplos. Después lo probé y lo ajusté.
