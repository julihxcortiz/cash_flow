# Dashboard Personal — Felipe

Dashboard personal de una sola página (`dashboard_felipe_v8.html`) para llevar control de físico, academia, finanzas y estado emocional/salud. Todo el HTML, CSS y JavaScript vive en un único archivo autocontenido, sin backend ni build.

## Contenido

El dashboard se organiza en 4 pestañas:

- **💪 Físico** — seguimiento de salud y ejercicio.
- **📚 Academia** — asignaturas y pendientes/tareas, con etiquetas (`examen`, `entrega`, `estudio`).
- **💰 Finanzas** — ingresos, gastos variables, deudas, ahorro y categorías.
- **🧠 Emocional & Salud** — estado de ánimo, medicamentos y citas médicas.

En la parte superior hay un **semáforo** con 4 indicadores resumen (uno por sección), con código de colores verde/ámbar/rojo.

## Tecnología

- **Sin dependencias instaladas**: usa [Chart.js](https://www.chartjs.org/) y Google Fonts vía CDN.
- **Sin backend**: todos los datos se guardan en `localStorage` del navegador.
- **Importar/exportar datos**: soporta cargar/guardar los datos de cada sección (`finanzas`, `academia`, `fisico`, `emocional`, `todos`, `notas`) en formato JSON.
- **Reset por sección**: cada área puede reiniciarse de forma independiente.

## Uso

Abre `dashboard_felipe_v8.html` directamente en un navegador. No requiere instalación, servidor ni proceso de build.

> ⚠️ Los datos se guardan localmente en el navegador (`localStorage`). Si cambias de navegador o borras el caché, perderás la información salvo que la hayas exportado antes.
