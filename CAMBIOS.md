# Cambios del tablero

## Fase 1 - Auditoría de datos

La fuente pública es `records.json`, que se expone al navegador mediante `data.js`. No hay conexión activa a una hoja de cálculo ni API en la experiencia pública.

| Campo requerido | Estado | Fuente o cálculo |
| --- | --- | --- |
| Nadador | Disponible | `nombre`, normalizado para búsquedas y agrupaciones |
| Rama | Disponible | `genero` (`Damas` o `Varones`) |
| Categoría | Disponible | `categoria` |
| Edad / fecha de nacimiento | Falta | Requerido para bandas Masters de cinco años |
| Fecha del torneo | Falta | Solo existe `sesion` y `sesionNombre` |
| Número de evento | Disponible | `evento` |
| Prueba | Disponible | `prueba` |
| Distancia y estilo | Derivables | Se extraen del nombre de la prueba |
| Individual / posta | Parcial | No hay campo explícito; se infiere cuando exista `relay` |
| Tiempo | Disponible | `tiempo` y `displayTime` |
| Puesto | Disponible | `pos` |
| Puntaje oficial | Disponible | `puntosOficiales` |
| Estado | Disponible | `status`, `dq`, `ns`, `nt`, `exhibition` |

### Datos pendientes de cargar

- Fecha de nacimiento o edad verificada para cada nadador Master. Sin ese dato no se habilitan bandas 25-29, 30-34, etc.
- Fecha de calendario de cada jornada. Permitirá gráficos por fecha real y comparaciones de asistencia por periodo.
- Total de alumnos activos por categoría y archivo de renovación para las métricas privadas de gerencia.

### Fórmulas previstas

- Mejora porcentual: `(primer tiempo - mejor tiempo) / primer tiempo`.
- Índice de Rendimiento Deporclub (IRD): `1000 × (T_ref / T_nadador)^3`. `T_ref` será el mejor tiempo válido de la temporada en la misma prueba, rama y categoría. No son puntos FINA oficiales.
- Muestra mínima para rankings de eficiencia: cuatro pruebas válidas.

### Duplicados e inconsistencias detectadas

Se revisaron nombres quitando tildes, diferencias de mayúsculas y espacios repetidos. No se encontraron nombres duplicados activos en el dataset publicado.

## Fase 2 en adelante

### Fase 2 - Navegación y filtros compartibles

- Barra única de filtros para Fecha, Rama, Categoría y modo Categorías/Absoluto.
- El estado se conserva al cambiar de pestaña y se refleja en la URL: `fecha`, `rama`, `cat` y `modo`.
- El botón `Limpiar` recupera la vista general del torneo.
- En mobile, los selectores se muestran en dos columnas y los controles táctiles mantienen una altura mínima de 42 px.

### Fase 3 - Ficha compartible

- Todo nombre mostrado como enlace de atleta abre su ficha.
- La ficha muestra categoría, rama, asistencia, pruebas, puntaje oficial, medallas, mejor marca e historial completo.
- La URL compartible usa `?nadador=<slug>` y abre directamente la ficha al cargar el tablero.

Las siguientes fases cubrirán progreso, IRD, Masters y vistas privadas.

### Fase 4 - Marcas, progreso e IRD

- Las mejores marcas se calculan solo con tiempos válidos; EXH, DQ, NS y NT quedan fuera.
- La ficha muestra primera marca, mejor marca, segundos ganados y porcentaje de mejora por prueba.
- El IRD compara cada tiempo con la mejor marca de temporada en la misma prueba, rama y categoría. Solo se considera comparable a partir de cuatro pruebas válidas.

### Fase 5 - Mayores / Masters

- La ficha de Mayores usa lenguaje personal y calcula un objetivo contra la siguiente marca más rápida de su categoría y rama.
- Las bandas Masters estándar no se activan aún: falta fecha de nacimiento o edad validada al 31 de diciembre de 2026.

### Experiencia pública - entrada de temporada

- Nueva portada con titulares de la fecha, liderazgo de temporada y progreso destacado.
- Buscador directo de fichas de nadadores desde el encabezado.
- Guía de tres pasos para primeras visitas y acceso permanente mediante `¿Cómo funciona?`.
- Una sola barra de filtros compartida entre todas las vistas; los filtros repetidos por pestaña se retiran de la lectura visual.
