# Ejercicio 05. Calcular medias y porcentajes

[Índice de soluciones](README.md) · [Enunciados](../README.md)

## Enunciado

Calcula el gasto medio y el peso de cada categoría.

## Prompt de ejemplo

```text
Calcula el importe medio por movimiento y el porcentaje del gasto total de cada categoría. Muestra los resultados con dos decimales y explica las fórmulas en Excel en español.
```

## Solución y comprobación

Media: 220 / 4 = **55 €**.

| Categoría | Porcentaje |
|---|---:|
| Alimentación | 38,64 % |
| Deporte | 18,18 % |
| Hogar | 29,55 % |
| Transporte | 13,64 % |

```excel
=PROMEDIO(D2:D5)
=G2/$D$7
```

La segunda fórmula se puede introducir en H2, copiar hasta H5 y aplicar formato de porcentaje. La suma de los porcentajes mostrados es 100,01 % debido al redondeo.
