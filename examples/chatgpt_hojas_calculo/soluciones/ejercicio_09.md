# Ejercicio 09. Modificar y actualizar el Excel

[Índice de soluciones](README.md) · [Enunciados](../README.md)

## Enunciado

Añade un gasto de farmacia de 25 € y actualiza las fórmulas.

## Prompt de ejemplo

```text
Añade al Excel original un gasto de Farmacia de 25 €, con fecha 12/11/2026 y categoría Salud. Usa la fila 6, actualiza el total y todas las fórmulas del resumen por categoría. Conserva los demás registros y genera una copia descargable sin sobrescribir el original.
```

## Solución y comprobación

El nuevo registro ocupa A6:D6 y el total sigue en D7, ahora con **245 €**. Añade Salud en F6 y su fórmula en G6.

```excel
=SUMA(D2:D6)
=SUMAR.SI($C$2:$C$6;F2;$D$2:$D$6)
```

Copia la segunda fórmula de G2 a G6. Los totales por categoría deben ser 85, 40, 65, 30 y 25 €. Comprueba que las fórmulas se amplían correctamente.
