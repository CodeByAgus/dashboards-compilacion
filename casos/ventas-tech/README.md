# Caso: Ventas Tech

**Pregunta:** ¿qué marcas y qué meses explican la facturación, y cómo viene la tendencia?
**Datos:** ventas de una tienda de tecnología, junio 2020 a agosto 2022 ([`Ventas Tech.xlsx`](Ventas%20Tech.xlsx)).
**Archivo:** [`Ventas Tech.pbix`](Ventas%20Tech.pbix)

## Antes

![Ventas Tech, versión original con problemas marcados](antes-anotado.png)

## Diagnóstico

| # | Problema | Fundamento |
|---|---|---|
| 1 | El lugar más valioso de la pantalla lo ocupa un título genérico, "Análisis de Ventas". | [Jerarquía](../../fundamentos/02-jerarquia.md), [Texto](../../fundamentos/05-texto-y-numeros.md) |
| 2 | Los KPIs están apilados en una columna, con encabezados del mismo peso que el valor y sin tildes ("Facturacion", "mas vendido"). | [Jerarquía](../../fundamentos/02-jerarquia.md), [Texto](../../fundamentos/05-texto-y-numeros.md) |
| 3 | Mapa de burbujas para 6 continentes: ocupa un cuarto de la pantalla y no permite comparar tamaños con precisión. | [Elegir el visual](../../fundamentos/03-elegir-el-visual.md) |
| 4 | Eje con 27 etiquetas "2020 septiemb..." rotadas: no se pueden leer. | [Interacción](../../fundamentos/06-interaccion.md) |
| 5 | Facturación (USD) y unidades vendidas en el mismo gráfico, con el segundo eje oculto: la línea parece medirse en dólares. | [Elegir el visual](../../fundamentos/03-elegir-el-visual.md) |
| 6 | La tabla compara años incompletos (2020 tiene 7 meses, 2022 tiene 8), así que el 47% de 2021 exagera la diferencia. El resaltado violeta no sigue ninguna regla. | [Propósito](../../fundamentos/01-proposito.md), [Color](../../fundamentos/04-color.md) |

Además, la paleta mezcla violeta, celeste, rosa y gris sin significado.

## Boceto del después

![Boceto del rediseño de Ventas Tech](boceto-despues.png)

> Boceto de layout para guiar el rediseño en Power BI. La captura final del reporte reemplaza esta imagen.

## Qué cambia y por qué

- **El título cuenta el hallazgo**: Microsoft y Sonos explican el 56% de la facturación.
- **KPIs en fila arriba**, con el valor grande y la etiqueta chica.
- **Tendencia como visual principal**, con jerarquía Año → Mes y el pico de noviembre 2020 en el color de acento. Las unidades pasan al tooltip.
- **Barras ordenadas** en vez del mapa, y **color de acento solo para las dos marcas principales**.
- **Comparación por año con promedio mensual**, porque los años no están completos.
- **Tema único** ([`tema-dashboards.json`](../../tema/tema-dashboards.json)): un azul principal, un naranja de acento y grises.

## Hallazgos

- Microsoft ($2,15 M) y Sonos ($1,79 M) suman el 56% de los $7,0 M facturados.
- Noviembre 2020 es el mes de mayor facturación de todo el período.
- Con promedio mensual, la diferencia entre años es chica: $237 mil (2020), $277 mil (2021) y $252 mil (2022). La tabla original mostraba 24%, 47% y 29%.
