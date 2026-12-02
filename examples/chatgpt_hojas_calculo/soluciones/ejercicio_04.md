# Ejercicio 04. Agrupar gastos por categoría

[Índice de soluciones](README.md) · [Enunciados](../README.md)

## Enunciado

Obtén una tabla resumen por categoría y aprende a interpretar su fórmula.

## Prompt de ejemplo

```text
Agrupa los gastos de la hoja por categoría. Muestra una tabla con el total de cada categoría y explica la fórmula de G2. No modifiques el archivo.
```

## Solución y comprobación

| Categoría | Total |
|---|---:|
| Alimentación | 85 € |
| Deporte | 40 € |
| Hogar | 65 € |
| Transporte | 30 € |
| **Total** | **220 €** |

```excel
=SUMAR.SI($C$2:$C$5;F2;$D$2:$D$5)
```

Busca la categoría de F2 en C2:C5 y suma los importes correspondientes de D2:D5. Los signos `$` fijan los rangos al copiar la fórmula.
