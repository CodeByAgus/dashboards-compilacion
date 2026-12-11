# 2. Jerarquía visual: qué se lee primero

La vista recorre una pantalla en forma de **Z**: arriba a la izquierda, arriba a la derecha, abajo a la izquierda, abajo a la derecha. El diseño tiene que acompañar ese recorrido.

## Reglas

- **Arriba a la izquierda va lo más importante**: el KPI principal o el título que cuenta el hallazgo.
- **Fila de KPIs arriba**, de 3 a 5 tarjetas como mucho, del mismo tamaño y alineadas.
- **Tamaño = importancia.** El visual que responde la pregunta principal ocupa más lugar que los de contexto.
- **De lo general a lo particular**: totales arriba, desglose en el medio, detalle (tablas) abajo o en un tooltip.
- **Grilla y márgenes iguales.** Elegí un espaciado (por ejemplo 16 px) y repetilo en todo el lienzo. La desalineación se nota aunque no se sepa explicar por qué.

## Patrón base (16:9)

```
┌──────────────────────────────────────────────────┐
│ Título con el hallazgo                  Filtros  │
├──────────┬──────────┬──────────┬─────────────────┤
│  KPI 1   │  KPI 2   │  KPI 3   │  KPI 4          │
├──────────┴──────────┴──────────┼─────────────────┤
│                                │                 │
│   Visual principal (tendencia) │  Ranking        │
│                                │                 │
├────────────────────────────────┴─────────────────┤
│   Detalle / desglose                             │
└──────────────────────────────────────────────────┘
```

## Errores comunes

- KPIs apilados en una columna lateral: compiten con los gráficos y se leen como un bloque de texto.
- Un título genérico ("Análisis de Ventas") en el lugar más valioso de la pantalla.
- Todos los visuales del mismo tamaño: el ojo no sabe por dónde empezar.
