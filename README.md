# De gráfico a decisión: fundamentos de diseño de dashboards en Power BI

Un dashboard no es una colección de gráficos: es una respuesta a una pregunta. En este repo junto los **fundamentos de diseño** que uso para armar y revisar dashboards, y los aplico a **mis propios reportes** de Power BI con un antes y un después.

<p align="center">
  <img src="casos/ventas-tech/antes-anotado.png" width="48%" alt="Ventas Tech antes, con problemas marcados">
  &nbsp;
  <img src="casos/ventas-tech/boceto-despues.png" width="48%" alt="Ventas Tech, boceto del rediseño">
</p>
<p align="center"><sub>Caso Ventas Tech: diagnóstico del original (izquierda) y boceto del rediseño (derecha).</sub></p>

## Fundamentos

| # | Fundamento | En una línea |
|---|---|---|
| 1 | [Propósito](fundamentos/01-proposito.md) | Una pregunta por dashboard, para un público concreto. |
| 2 | [Jerarquía](fundamentos/02-jerarquia.md) | Lo importante arriba a la izquierda; tamaño = importancia. |
| 3 | [Elegir el visual](fundamentos/03-elegir-el-visual.md) | Primero la relación que quiero mostrar, después el gráfico. |
| 4 | [Color](fundamentos/04-color.md) | Un color principal, un acento y grises. El color tiene que significar algo. |
| 5 | [Texto y números](fundamentos/05-texto-y-numeros.md) | Títulos que cuentan el hallazgo, formatos limpios. |
| 6 | [Interacción](fundamentos/06-interaccion.md) | Filtros, drill y tooltips para sacar el detalle de la pantalla. |

Para revisar cualquier dashboard: [**checklist de 15 preguntas**](checklist.md).

## Casos

| Caso | Pregunta | Estado |
|---|---|---|
| [Ventas Tech](casos/ventas-tech/) | ¿Qué marcas y meses explican la facturación? | Diagnóstico y boceto listos |
| [Productividad](casos/productividad/) | ¿Dónde se pierden horas productivas y por qué? | Próximamente |
| [Resumen Financiero](casos/resumen-financiero/) | ¿Qué regiones, equipos y clientes generan las ventas? | Próximamente |
| [Análisis Bancario](casos/bancario/) | ¿Qué bancos y meses explican la utilidad? | Próximamente |

## Tema de Power BI

[`tema/tema-dashboards.json`](tema/) aplica la paleta y el estilo de los rediseños en un paso.

## Estructura

```
fundamentos/   guías de diseño, una por tema
casos/         un dashboard por carpeta: .pbix, datos, antes, después y diagnóstico
tema/          tema JSON de Power BI
checklist.md   revisión rápida
```

**Herramientas:** Power BI Desktop · Power Query · DAX · Excel
**Autoría:** [CodeByAgus](https://github.com/CodeByAgus)
