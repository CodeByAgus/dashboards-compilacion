# 4. Color con significado

El color es la herramienta más fuerte para dirigir la mirada, y por eso se gasta rápido. Si todo está coloreado, nada se destaca.

## Reglas

- **Paleta corta**: 1 color principal, 1 de acento y una escala de grises. Más colores solo si representan categorías distintas.
- **El acento señala lo importante**: el valor máximo, el mes problemático, la categoría que se analiza. El resto queda en gris o en el color principal suave.
- **El color significa lo mismo en todo el reporte.** Si verde es "aumento" en la cascada, no puede ser "Banco X" en otro gráfico.
- **Semáforo solo para estados** (crítico, deficiente, eficiente) y siempre con texto o ícono al lado: cerca del 8% de los hombres no distingue rojo de verde.
- **Fondo neutro.** El fondo claro u oscuro está bien; lo que molesta es el gris de Power BI por defecto con cajas de otro color encima.
- **Resaltados con criterio.** Pintar una celda de la tabla tiene que responder a una regla (por ejemplo, el máximo), no a una decisión puntual.

## Cómo aplicarlo en Power BI

Usá un **tema JSON** en lugar de pintar visual por visual: *Vista → Temas → Buscar temas*. En este repo hay uno listo: [`tema/tema-dashboards.json`](../tema/tema-dashboards.json).
