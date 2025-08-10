# Plan de estudio para la prueba

## Bloque 1 - Calentamiento y repaso de express

**Objetivo:** refrescar conceptos clave y fijar el flujo que se seguirá.

1. **Normalización y MER**
    - Repasar 1FN -> 3FN ([normalización](./recursos/normalizacion.md))
    - Crear un MER con LucidChart, Draw.io, dbdiagram.io o DrawDB ([MER](./recursos/MER.md))

2. **SQL base para creación**
    - Crear tablas con `PRIMARY KEY`, `FOREIGN KEY`, `AUTO_INCREMENT`.
    - Tener claro el uso de `ON DELETE CASCADE` y `ON UPDATE CASCADE`.

3. **Rutina Mental**
Haz un esquema en papel o Notion con este orden:
    - Analizar Excel y dividir entidades.
    - MER.
    - DDL.
    - CSV normalizados.
    - Importar.
    - Backend.
    - Frontend.
    - Test final

Te recomiendo seguir este orden en la prueba, este te permitirá ser mas eficiente a la hora de realizarla.

---

## Bloque 2 - Simulación rápida de normalización + MER

**Objetivo**: ganar velocidad en identificar entidades y relaciones.
1. Usa uno de los Excel de prueba y normalízalo en menos  de 20 minutos. (`./recursos/excels_prueba_facil/`)
2. Dibuja el MER **sin pausas** (no tiene que verse bien, solo tiene que funcionar)
3. Convierte el MER que hiciste en un script SQL **directo**:
  - Usa `CREATE TABLE` con todas las relaciones.
  - No uses datos aún.

_Meta: pasar de Excel a script DDL en menos de 40 minutos._

## Bloque 3 - Creación e importación de datos
**Objetivo**: dominar el paso de CSV  a Base de datos sin errores.
1. **Genera CSV normalizados** desde el Excel.
2. Importa con `LOAD DATA INFILE` (MySQL) o desde JavaScript con `fs`, `express` y `mysql2`
3. Haz consultas rápidas  (`SELECT *`, `JOIN`, `COUNT`) para validar.

_Meta: importar y validar todo en menos de 35 minutos_

---

## Bloque 4 - Backend listo para producción
**Objetivo:** tener un backend Express preparado para cual BD.
1. Prepara **una plantilla Express** con:
  - `.env` para credenciales.
  - `mysql2`.
  - Rutas GET para cada entidad (ej. ``GET /clientes`, `GET /productos`).
2. Haz que las rutas lean datos de la BD con `SELECT`.
3. Testea las peticiones API con Postman o Thunder Client desde Vs Code.

_**Consejo**: para un solo proyecto, es mejor que en la carpeta raíz tengas dos carpetas, `backend/` y `frontend/`. https://discord.com/channels/1403432897230147644/1404002017944404029._

---

## Bloque 5 - Frontend HTML + JS rápido.
**Objetivo**: mostrar datos de forma limpia.
1. HTML básico con tablas. (Bootstrap, Tailwind, Materialize, etc).
2. JS `fetch()` a la API para listar datos.
3. (Opcional) Pequeño buscador con `filter()` en JS.