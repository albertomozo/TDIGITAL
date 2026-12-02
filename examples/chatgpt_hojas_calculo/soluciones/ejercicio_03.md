# Ejercicio 03. Calcular el gasto total

[Índice de soluciones](README.md) · [Enunciados](../README.md)

## Enunciado

Localiza el total y pide una explicación de la fórmula.

## Prompt de ejemplo

```text
Explícame cómo se calcula el total de gastos de la celda D7. Muestra la fórmula en Excel en español y explica qué celdas intervienen. Comprueba el resultado.
```

## Solución y comprobación

```excel
=SUMA(D2:D5)
```

85 + 40 + 65 + 30 = **220 €**. El archivo almacena internamente `SUM(D2:D5)`. La fila 6 no forma parte del rango original.
