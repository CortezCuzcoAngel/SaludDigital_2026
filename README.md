# Proyecto Big Data - Centro Médico Bienestar 2026

Análisis de pacientes y servicios de un centro médico usando Python, MongoDB, GitHub y Jenkins.

## Autor

Luis Angel Cortez Cuzco
Fecha: 14.12.2026

## Estructura del proyecto

- `data/`: archivos CSV generados (`base.csv`, `pacientes.csv`).
- `database/`: datos limpios (`pacientes_clean.csv`).
- `reports/`: gráficos y reporte final.
- `ci/`: capturas de Jenkins.
- `git/`: capturas de los commits.
- `scripts/`: notebooks de cada fase.

## Fase 1 - Creación de carpetas

Con `os` y `pathlib` se crean las carpetas del proyecto.

## Fase 2 - Esquema base

Se genera `data/base.csv` con las columnas: id_paciente, nombre, edad, sexo, distrito, servicio, fecha_atencion y monto.

## Fase 3 - Generación de datos aleatorios

Se generan 100000 registros simulados en `data/pacientes.csv`, con valores nulos, "NA", duplicados y datos inválidos.

## Fase 4 - ETL (limpieza)

- Se eliminan duplicados.
- Se rellenan valores nulos (mediana en edad y monto, "Desconocido" en texto).
- Se formatean las fechas y se validan los tipos de datos.
- Resultado: `database/pacientes_clean.csv`.

## Fase 5 - Carga en MongoDB
Los datos limpios se cargan en la base `SaludDigital_2026`, colección `pacientes`, en MongoDB local y en MongoDB Atlas (la cadena de conexión se guarda en un archivo `.env` que no se sube a GitHub; ver `.env.example`).

## Fase 6 - Visualización

Con pandas y matplotlib se generan en `reports/`:

- Gráfico de barras: pacientes atendidos por servicio.
- Gráfico circular: distribución por sexo.
- Histograma: distribución de edades.
- Reporte tabular: promedio de montos por distrito.

## Integración continua

Jenkins descarga el repositorio desde GitHub en cada cambio (job `SaludDigital_2026`). Las capturas están en `ci/`.

## Conclusiones

- Los servicios con más pacientes muestran dónde reforzar la atención.
- La distribución por sexo y por edad ayuda a planificar los servicios.
- El monto promedio por distrito permite comparar el gasto entre zonas.
- La limpieza ETL (duplicados, nulos y fechas) fue necesaria antes de analizar.
