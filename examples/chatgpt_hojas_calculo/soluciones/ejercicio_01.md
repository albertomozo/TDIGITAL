# Ejercicio 01. Crear un Excel desde cero

[Índice de soluciones](README.md) · [Enunciados](../README.md)

## Enunciado

Crea una plantilla de gastos mensuales con fecha, concepto, categoría e importe.

## Prompt de ejemplo

```text
Crea un archivo Excel para controlar mis gastos mensuales. Incluye las columnas Fecha, Concepto, Categoría e Importe (€), filas para introducir gastos y una fórmula que calcule el total automáticamente. Aplica un formato claro y proporciona el archivo descargable.
```

## Solución y comprobación

Una plantilla .xlsx con los cuatro encabezados y una fórmula de suma. Por ejemplo, si se reservan las filas 2 a 31 para los registros, el total puede situarse en D32 con `=SUMA(D2:D31)`. Introduce 85 y 40 en dos filas: el total debe ser 125 €. El diseño concreto puede variar.
