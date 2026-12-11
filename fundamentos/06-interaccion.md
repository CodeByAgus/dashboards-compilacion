# 6. Interacción: filtros, drill y tooltips

La interacción sirve para **sacar detalle de la pantalla** sin perderlo.

## Reglas

- **Filtros arriba o en un panel lateral**, siempre en el mismo lugar de cada página.
- **Pocos segmentadores**: los que responden a la pregunta del dashboard (período, región, categoría). El resto va al panel de filtros.
- **Jerarquías con drill** en lugar de ejes largos: Año → Trimestre → Mes. Un eje con 27 meses no se lee; uno con 3 años que se abre a meses, sí.
- **Tooltips de página** para el detalle: muestran el desglose al pasar el mouse sin ocupar lugar fijo (como el tooltip del [caso Bancario](../casos/bancario/)).
- **Navegación clara** entre páginas: botones con el nombre de la página, no flechas solas.
- **Que el estado se vea**: si hay un filtro aplicado, mostrarlo en un subtítulo ("Mostrando: 2022, Tecnología").

## Probar antes de publicar

- ¿Todas las interacciones entre visuales tienen sentido? (*Formato → Editar interacciones*)
- ¿Qué pasa si se filtra algo sin datos? ¿Las tarjetas muestran "(En blanco)"?
- ¿Se entiende en la vista de teléfono?
