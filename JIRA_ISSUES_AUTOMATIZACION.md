# 🎫 Issues Jira - Automatización de Notebooks Climate Data Downloader

---

## 📋 EPIC-001: Automatización de Pipeline de Descarga de Datos Climáticos

**Tipo:** Epic
**Prioridad:** Alta
**Componente:** Automatización, Scripts
**Estimación:** 21 Story Points

### Descripción

Convertir los notebooks interactivos de Jupyter (00-setup.ipynb, 01_download_mswep.ipynb, 02_download_cds.ipynb, 03_download_gee.ipynb) en scripts Python ejecutables desde línea de comandos para permitir la automatización completa del pipeline de descarga de datos climáticos.

### Objetivo de Negocio

Permitir la ejecución programada (cron jobs, schedulers) y la integración en pipelines CI/CD para descargas automatizadas de datos climáticos sin intervención manual.

### Alcance

- Convertir 4 notebooks a scripts Python standalone
- Implementar manejo de argumentos CLI con argparse
- Agregar logging robusto y manejo de errores
- Crear documentación de uso para cada script
- Implementar validación de parámetros de entrada
- Agregar tests unitarios básicos

### Criterios de Aceptación General

- [x] Todos los scripts se ejecutan desde CLI sin dependencias de Jupyter
- [x] Argumentos de entrada están documentados (--help)
- [x] Los scripts mantienen la misma funcionalidad que los notebooks
- [x] Logs estructurados se guardan en archivos
- [x] Manejo de errores con códigos de salida apropiados (exit codes)
- [x] README actualizado con instrucciones de uso de scripts

### Issues Hijos

- CLIMATE-101: Script de setup automatizado
- CLIMATE-102: Script de descarga MSWEP automatizado
- CLIMATE-103: Script de descarga Copernicus CDS automatizado
- CLIMATE-104: Script de descarga Google Earth Engine automatizado
- CLIMATE-105: Script maestro de orquestación

---

## 🎫 CLIMATE-101: Convertir notebook de setup en script automatizado

**Tipo:** Story
**Prioridad:** Alta
**Epic:** EPIC-001
**Componente:** Setup, Inicialización
**Estimación:** 3 Story Points
**Asignado a:** [Sin asignar]

### Descripción

Convertir el notebook `00-setup.ipynb` en un script Python `setup.py` que inicialice el entorno del proyecto, cree la estructura de carpetas necesaria e instale dependencias automáticamente.

### Contexto Técnico

**Archivo origen:** `notebooks/00-setup.ipynb`
**Archivo destino:** `scripts/setup.py`

**Funcionalidad actual del notebook:**
- Agrega la ruta del proyecto a sys.path
- Crea estructura de carpetas (data/raw, data/interim, data/processed) por fuente
- Instala dependencias desde requirements.txt
- Define variables de rutas globales

### Requisitos Funcionales

1. El script debe crear automáticamente la estructura de carpetas:
   ```
   data/
   ├── raw/
   │   ├── mswep/
   │   ├── copernicus/
   │   └── gee/
   ├── interim/
   │   ├── mswep/
   │   ├── copernicus/
   │   └── gee/
   └── processed/
       ├── mswep/
       ├── copernicus/
       └── gee/
   ```

2. Debe permitir argumentos CLI:
   - `--project-root`: Ruta base del proyecto (default: directorio actual)
   - `--install-deps`: Flag para instalar dependencias (default: True)
   - `--force`: Recrear carpetas si ya existen
   - `--verbose`: Modo verboso

3. Debe validar que requirements.txt existe antes de instalar

4. Debe generar un archivo de configuración `.climate_config.json` con rutas

### Criterios de Aceptación

- [x] Script se ejecuta sin errores: `python scripts/setup.py`
- [x] Crea todas las carpetas necesarias
- [x] Instala dependencias correctamente
- [x] Flag `--help` muestra documentación clara
- [x] Genera archivo de configuración con rutas absolutas
- [x] Logs informativos durante la ejecución
- [x] Exit code 0 en éxito, 1 en error
- [x] Modo idempotente (ejecutar múltiples veces no genera errores)

### Tareas Técnicas

- [ ] Crear archivo `scripts/setup.py`
- [ ] Implementar función `create_directory_structure()`
- [ ] Implementar función `install_dependencies()`
- [ ] Agregar argparse para manejo de argumentos
- [ ] Implementar logging con módulo logging
- [ ] Crear función `generate_config_file()`
- [ ] Agregar validaciones de permisos de escritura
- [ ] Documentar uso en README

### Ejemplo de Uso Esperado

```bash
# Uso básico
python scripts/setup.py

# Especificar ruta del proyecto
python scripts/setup.py --project-root /path/to/project

# Sin instalación de dependencias
python scripts/setup.py --install-deps False

# Modo verboso con recreación forzada
python scripts/setup.py --force --verbose
```

### Notas Técnicas

- Usar `pathlib.Path` para compatibilidad multiplataforma
- Implementar validación de permisos antes de crear carpetas
- Considerar uso de `subprocess.run()` para pip install
- Agregar timeout a instalación de dependencias

---

## 🎫 CLIMATE-102: Script de descarga MSWEP automatizado

**Tipo:** Story
**Prioridad:** Alta
**Epic:** EPIC-001
**Componente:** Descarga, MSWEP
**Estimación:** 5 Story Points
**Asignado a:** [Sin asignar]
**Dependencias:** CLIMATE-101

### Descripción

Convertir el notebook `01_download_mswep.ipynb` en un script Python `download_mswep_cli.py` que descargue y procese datos de precipitación diaria desde MSWEP de forma automatizada desde línea de comandos.

### Contexto Técnico

**Archivo origen:** `notebooks/01_download_mswep.ipynb`
**Archivo destino:** `scripts/download_mswep_cli.py`
**Módulos utilizados:** `download/mswep.py`

**Funcionalidad actual:**
- Autenticación OAuth2 con Google Drive API
- Búsqueda de archivos por fecha en carpetas específicas de Drive
- Descarga de archivos NetCDF (.nc)
- Recorte espacial usando shapefile del área de interés
- Guardado en carpeta `data/processed/mswep/`

**APIs externas:**
- Google Drive API (requiere credenciales OAuth2)
- Carpetas Drive:
  - `FOLDER_ID_PAST`: Datos hasta 2020
  - `FOLDER_ID_CURRENT`: Datos desde 2021

### Requisitos Funcionales

1. **Argumentos de línea de comandos:**
   - `--start-date`: Fecha inicio (formato: YYYY-MM-DD) [REQUERIDO]
   - `--end-date`: Fecha fin (formato: YYYY-MM-DD) [REQUERIDO]
   - `--shapefile`: Ruta al shapefile del área de interés [REQUERIDO]
   - `--output-dir`: Directorio de salida (default: data/processed/mswep)
   - `--client-secret`: Ruta a credentials.json de Google (default: data/auxiliary/tokens/client.json)
   - `--overwrite`: Flag para sobrescribir archivos existentes
   - `--max-retries`: Número de reintentos en caso de error de descarga (default: 3)
   - `--log-file`: Archivo de log (default: logs/mswep_download.log)

2. **Validaciones:**
   - Fecha inicio <= fecha fin
   - Shapefile existe y es válido (GeoDataFrame)
   - Credenciales OAuth2 válidas
   - Directorio de salida tiene permisos de escritura

3. **Manejo de errores:**
   - Archivos no encontrados en Drive
   - Errores de autenticación
   - Errores de red/timeout
   - Errores de procesamiento espacial
   - Reintentos automáticos con exponential backoff

4. **Logging:**
   - Progreso de descarga por fecha
   - Archivos descargados exitosamente
   - Archivos omitidos (ya existen)
   - Errores y excepciones detalladas

### Criterios de Aceptación

- [x] Script se ejecuta desde CLI: `python scripts/download_mswep_cli.py --start-date 2023-01-01 --end-date 2023-01-31 --shapefile path/to/shape.shp`
- [x] Autentica correctamente con Google Drive
- [x] Descarga y recorta archivos NetCDF correctamente
- [x] Guarda archivos en la carpeta especificada
- [x] Maneja errores de forma robusta (reintentos automáticos)
- [x] Genera logs detallados en archivo y consola
- [x] Flag `--overwrite` funciona correctamente
- [x] Progress bar muestra avance de descarga
- [x] Exit codes apropiados (0: éxito, 1: error general, 2: error validación)
- [x] Funciona en modo desatendido (sin interacción manual)

### Tareas Técnicas

- [ ] Crear archivo `scripts/download_mswep_cli.py`
- [ ] Implementar función `parse_arguments()` con argparse
- [ ] Implementar función `validate_inputs(args)`
- [ ] Configurar logging a archivo y consola
- [ ] Implementar función `authenticate_drive(client_secret_path)`
- [ ] Wrapper para `download_mswep_range()` con manejo de errores
- [ ] Agregar progress bar con tqdm
- [ ] Implementar retry logic con exponential backoff
- [ ] Crear función `main()` como entry point
- [ ] Agregar tests unitarios básicos
- [ ] Documentar en README con ejemplos

### Ejemplo de Uso Esperado

```bash
# Descarga básica
python scripts/download_mswep_cli.py \
  --start-date 2023-06-01 \
  --end-date 2023-06-15 \
  --shapefile data/auxiliary/shapefiles/valle/valle.shp

# Con todos los parámetros
python scripts/download_mswep_cli.py \
  --start-date 2023-01-01 \
  --end-date 2023-01-31 \
  --shapefile data/auxiliary/shapefiles/custom_area.shp \
  --output-dir /custom/output/path \
  --client-secret /path/to/client.json \
  --overwrite \
  --max-retries 5 \
  --log-file logs/custom_mswep.log

# Modo verboso
python scripts/download_mswep_cli.py \
  --start-date 2023-01-01 \
  --end-date 2023-01-31 \
  --shapefile data/auxiliary/shapefiles/valle/valle.shp \
  --verbose
```

### Salida Esperada

```
🌧️ Climate Data Downloader - MSWEP
=====================================
📅 Rango de fechas: 2023-06-01 a 2023-06-15
🗺️  Shapefile: data/auxiliary/shapefiles/valle/valle.shp
📂 Directorio salida: data/processed/mswep
🔐 Autenticando con Google Drive...
✅ Autenticación exitosa

Descargando archivos: 100%|██████████| 15/15 [05:32<00:00, 22.1s/archivo]

✅ Descarga completada exitosamente
📊 Archivos descargados: 15
⏭️  Archivos omitidos: 0
❌ Errores: 0
📝 Log guardado en: logs/mswep_download.log
```

### Notas Técnicas

- Reutilizar funciones existentes en `download/mswep.py`
- Token OAuth2 se guarda en `token.json` automáticamente
- Considerar límites de rate limiting de Google Drive API
- Archivos temporales deben limpiarse siempre (usar context managers)
- Implementar señal handling (SIGINT/SIGTERM) para limpieza en interrupción

### Dependencias Externas

- Google Drive API habilitada en proyecto GCP
- Credenciales OAuth2 (`client.json`)
- Shapefile válido en formato ESRI

---

## 🎫 CLIMATE-103: Script de descarga Copernicus CDS automatizado

**Tipo:** Story
**Prioridad:** Alta
**Epic:** EPIC-001
**Componente:** Descarga, Copernicus
**Estimación:** 5 Story Points
**Asignado a:** [Sin asignar]
**Dependencias:** CLIMATE-101

### Descripción

Convertir el notebook `02_download_cds.ipynb` en un script Python `download_copernicus_cli.py` que descargue variables climáticas desde Copernicus Climate Data Store (CDS) de forma automatizada.

### Contexto Técnico

**Archivo origen:** `notebooks/02_download_cds.ipynb`
**Archivo destino:** `scripts/download_copernicus_cli.py`
**Módulos utilizados:** `download/copernicus.py`

**Funcionalidad actual:**
- Configuración de credenciales CDS desde .env
- Descarga de variables climáticas (temperatura, humedad, radiación, etc.)
- Formato de descarga: .zip con archivos NetCDF
- Extracción y organización automática
- Fuente: ERA5 AgERA5

**Variables disponibles:**
- Temperatura máxima/mínima/media
- Humedad relativa
- Radiación solar
- Precipitación
- Velocidad del viento
- Presión atmosférica

### Requisitos Funcionales

1. **Argumentos de línea de comandos:**
   - `--variable`: Variable climática a descargar [REQUERIDO]
     - Opciones: `temp_max`, `temp_min`, `humidity`, `radiation`, `precipitation`, `wind_speed`
   - `--statistic`: Estadística (para variables con agregación)
     - Opciones: `24_hour_mean`, `24_hour_maximum`, `24_hour_minimum`
   - `--year`: Año de descarga [REQUERIDO]
   - `--month`: Mes de descarga [REQUERIDO] (1-12)
   - `--area`: Área geográfica en formato [N, W, S, E] (lat/lon)
   - `--output-dir`: Directorio de salida (default: data/raw/copernicus)
   - `--product`: Producto CDS (default: sis-agrometeorological-indicators)
   - `--api-key`: CDS API Key (puede venir de .env)
   - `--extract`: Flag para extraer archivos .zip automáticamente
   - `--log-file`: Archivo de log

2. **Configuración de credenciales:**
   - Leer `CDSAPI_KEY` desde .env
   - Crear/actualizar archivo `~/.cdsapirc` automáticamente
   - Validar formato de API key

3. **Validaciones:**
   - API key presente y válida
   - Variable es una opción válida
   - Año y mes en rangos válidos
   - Área geográfica en formato correcto

4. **Procesamiento post-descarga:**
   - Extraer archivos .zip automáticamente
   - Organizar en carpetas por variable y fecha
   - Opcionalmente mover a data/interim/copernicus

### Criterios de Aceptación

- [x] Script se ejecuta desde CLI con argumentos
- [x] Configura credenciales CDS automáticamente
- [x] Descarga variables correctamente desde CDS
- [x] Extrae archivos .zip si flag `--extract` está activo
- [x] Organiza archivos en estructura de carpetas
- [x] Maneja errores de API (rate limits, autenticación, etc.)
- [x] Genera logs detallados
- [x] Soporta descarga de múltiples variables en batch
- [x] Exit codes apropiados
- [x] Documentación de variables disponibles en --help

### Tareas Técnicas

- [ ] Crear archivo `scripts/download_copernicus_cli.py`
- [ ] Implementar función `parse_arguments()` con argparse
- [ ] Implementar función `configure_cdsapi(api_key)`
- [ ] Implementar función `validate_variable_config()`
- [ ] Wrapper para funciones de `download/copernicus.py`
- [ ] Implementar extracción automática de .zip
- [ ] Implementar función `organize_downloaded_files()`
- [ ] Agregar manejo de rate limiting de CDS API
- [ ] Configurar logging estructurado
- [ ] Crear función para descarga batch de múltiples meses
- [ ] Documentar variables disponibles en README

### Ejemplo de Uso Esperado

```bash
# Descarga básica de temperatura máxima
python scripts/download_copernicus_cli.py \
  --variable temp_max \
  --statistic 24_hour_maximum \
  --year 2023 \
  --month 6 \
  --area "[5.0, -77.0, 3.0, -75.0]"

# Descarga de humedad relativa
python scripts/download_copernicus_cli.py \
  --variable humidity \
  --year 2023 \
  --month 6 \
  --area "[5.0, -77.0, 3.0, -75.0]" \
  --extract \
  --output-dir /custom/output

# Descarga con API key explícita
python scripts/download_copernicus_cli.py \
  --variable precipitation \
  --year 2023 \
  --month 6 \
  --area "[5.0, -77.0, 3.0, -75.0]" \
  --api-key "123456:abcdefgh-1234-5678-90ab-cdefghijklmn"

# Descarga batch de varios meses
python scripts/download_copernicus_cli.py \
  --variable temp_max \
  --statistic 24_hour_maximum \
  --year 2023 \
  --month-range 1-12 \
  --area "[5.0, -77.0, 3.0, -75.0]" \
  --extract
```

### Salida Esperada

```
☀️ Climate Data Downloader - Copernicus CDS
============================================
📊 Variable: Temperature Maximum (24h)
📅 Período: 2023-06
🌍 Área: [5.0, -77.0, 3.0, -75.0]
🔐 Configurando API CDS...
✅ Credenciales configuradas correctamente

⬇️  Enviando solicitud a CDS...
⏳ Solicitud en cola (esto puede tardar varios minutos)...
📦 Descargando archivo... 100%|██████████| 45.2MB/45.2MB [02:15<00:00, 334kB/s]
✅ Descarga completada

📦 Extrayendo archivos...
✅ Extraídos 30 archivos NetCDF

📂 Archivos guardados en: data/raw/copernicus/temp_max/2023/06/
📝 Log guardado en: logs/copernicus_download.log
```

### Notas Técnicas

- CDS API puede tener colas largas (varias horas en hora pico)
- Implementar polling status de la solicitud
- Considerar descargas asíncronas para múltiples variables
- Validar formato de área geográfica (NSWE)
- Documentar límites de la API CDS

### Dependencias Externas

- Cuenta en Copernicus CDS: https://cds.climate.copernicus.eu
- API Key válida
- Paquete `cdsapi` instalado
- Archivo `.env` con CDSAPI_KEY

---

## 🎫 CLIMATE-104: Script de descarga Google Earth Engine automatizado

**Tipo:** Story
**Prioridad:** Alta
**Epic:** EPIC-001
**Componente:** Descarga, GEE
**Estimación:** 5 Story Points
**Asignado a:** [Sin asignar]
**Dependencias:** CLIMATE-101

### Descripción

Convertir el notebook `03_download_gee.ipynb` en un script Python `download_gee_cli.py` que descargue y calcule índices de vegetación (NDVI) y agua (NDWI) desde Google Earth Engine de forma automatizada.

### Contexto Técnico

**Archivo origen:** `notebooks/03_download_gee.ipynb`
**Archivo destino:** `scripts/download_gee_cli.py`
**Módulos utilizados:** `download/gee.py`

**Funcionalidad actual:**
- Autenticación con Google Earth Engine
- Descarga de imágenes MODIS (MOD09GA)
- Cálculo de índices espectrales:
  - **NDVI**: (NIR - RED) / (NIR + RED)
  - **NDWI**: (NIR - SWIR) / (NIR + SWIR)
- Recorte a área de interés usando shapefile
- Exportación como GeoTIFF (.tif)
- Resolución: 500m

### Requisitos Funcionales

1. **Argumentos de línea de comandos:**
   - `--index`: Índice a calcular [REQUERIDO]
     - Opciones: `ndvi`, `ndwi`, `both`
   - `--start-date`: Fecha inicio (YYYY-MM-DD) [REQUERIDO]
   - `--end-date`: Fecha fin (YYYY-MM-DD) [REQUERIDO]
   - `--shapefile`: Ruta al shapefile del área de interés [REQUERIDO]
   - `--output-dir`: Directorio de salida (default: data/processed/gee)
   - `--project-id`: ID del proyecto GEE [REQUERIDO en primera ejecución]
   - `--scale`: Resolución en metros (default: 500)
   - `--cloud-cover`: Umbral de cobertura de nubes (0-100, default: 50)
   - `--composite`: Crear composites semanales/mensuales (opcional)
   - `--log-file`: Archivo de log

2. **Autenticación:**
   - Detectar si es primera ejecución (no existen credenciales)
   - Ejecutar `ee.Authenticate()` si es necesario
   - Inicializar Earth Engine con project_id
   - Validar credenciales antes de procesar

3. **Validaciones:**
   - Credenciales GEE válidas
   - Project ID registrado en GCP
   - Shapefile válido y en CRS compatible
   - Fechas en formato correcto y rango válido
   - Índice es una opción válida

4. **Procesamiento:**
   - Filtrar colección MODIS por fechas y área
   - Calcular índices espectrales
   - Recortar a geometría del shapefile
   - Exportar cada imagen con fecha en nombre
   - Formato: `{INDICE}_MODIS_{YYYY-MM-DD}.tif`

### Criterios de Aceptación

- [x] Script se ejecuta desde CLI con argumentos
- [x] Autentica correctamente con Google Earth Engine
- [x] Descarga y calcula índices NDVI/NDWI correctamente
- [x] Recorta imágenes al área de interés
- [x] Exporta archivos GeoTIFF con nombres descriptivos
- [x] Maneja errores de autenticación y API
- [x] Soporta descarga de ambos índices en una sola ejecución
- [x] Progress bar muestra avance de descarga
- [x] Genera logs detallados
- [x] Exit codes apropiados
- [x] Funciona sin interacción manual después de autenticación inicial

### Tareas Técnicas

- [ ] Crear archivo `scripts/download_gee_cli.py`
- [ ] Implementar función `parse_arguments()` con argparse
- [ ] Implementar función `check_gee_authentication(project_id)`
- [ ] Implementar función `validate_inputs(args)`
- [ ] Wrapper para `inicializar_gee()`
- [ ] Wrapper para `descargar_ndvi_modis()` y `descargar_ndwi_modis()`
- [ ] Implementar función `download_both_indices()` cuando --index=both
- [ ] Agregar progress bar para múltiples imágenes
- [ ] Implementar manejo de errores de API de Earth Engine
- [ ] Configurar logging estructurado
- [ ] Agregar validación de shapefile (CRS, geometría válida)
- [ ] Documentar proceso de autenticación inicial en README

### Ejemplo de Uso Esperado

```bash
# Primera ejecución (requiere autenticación)
python scripts/download_gee_cli.py \
  --index ndvi \
  --start-date 2023-06-01 \
  --end-date 2023-06-30 \
  --shapefile data/auxiliary/shapefiles/valle/valle.shp \
  --project-id my-gee-project-123456

# Descarga NDVI
python scripts/download_gee_cli.py \
  --index ndvi \
  --start-date 2023-06-01 \
  --end-date 2023-06-30 \
  --shapefile data/auxiliary/shapefiles/valle/valle.shp

# Descarga NDWI con resolución personalizada
python scripts/download_gee_cli.py \
  --index ndwi \
  --start-date 2023-06-01 \
  --end-date 2023-06-30 \
  --shapefile data/auxiliary/shapefiles/valle/valle.shp \
  --scale 250

# Descarga ambos índices
python scripts/download_gee_cli.py \
  --index both \
  --start-date 2023-06-01 \
  --end-date 2023-06-30 \
  --shapefile data/auxiliary/shapefiles/valle/valle.shp \
  --output-dir /custom/output \
  --cloud-cover 30

# Crear composites mensuales
python scripts/download_gee_cli.py \
  --index ndvi \
  --start-date 2023-01-01 \
  --end-date 2023-12-31 \
  --shapefile data/auxiliary/shapefiles/valle/valle.shp \
  --composite monthly
```

### Salida Esperada

```
🛰️ Climate Data Downloader - Google Earth Engine
=================================================
📊 Índice: NDVI (Normalized Difference Vegetation Index)
📅 Rango de fechas: 2023-06-01 a 2023-06-30
🗺️  Shapefile: data/auxiliary/shapefiles/valle/valle.shp
📏 Resolución: 500 metros
🔐 Inicializando Google Earth Engine...
✅ Autenticación exitosa (proyecto: my-gee-project-123456)

🔍 Filtrando colección MODIS/061/MOD09GA...
📦 Imágenes encontradas: 30

Calculando y descargando imágenes: 100%|██████████| 30/30 [15:45<00:00, 31.5s/img]

✅ Descarga completada exitosamente
📊 Archivos exportados: 30
📂 Ubicación: data/processed/gee/ndvi/
📝 Log guardado en: logs/gee_download.log

Archivos generados:
  - NDVI_MODIS_2023-06-01.tif
  - NDVI_MODIS_2023-06-02.tif
  ...
  - NDVI_MODIS_2023-06-30.tif
```

### Notas Técnicas

- Primera ejecución requiere autenticación web (abre navegador)
- Credenciales se guardan en `~/.config/earthengine/credentials`
- MODIS tiene cobertura diaria pero puede haber gaps por nubes
- Considerar implementar filtrado por calidad de píxeles (QA bands)
- geemap puede generar muchos logs, considerar filtrar
- Earth Engine tiene límites de computación (considerar batch processing)

### Dependencias Externas

- Cuenta de Google Cloud Platform con Earth Engine habilitado
- Proyecto GCP registrado en Earth Engine
- Paquete `earthengine-api` instalado
- Paquete `geemap` instalado
- Shapefile válido en formato ESRI

---

## 🎫 CLIMATE-105: Script maestro de orquestación del pipeline

**Tipo:** Story
**Prioridad:** Media
**Epic:** EPIC-001
**Componente:** Orquestación, Automatización
**Estimación:** 3 Story Points
**Asignado a:** [Sin asignar]
**Dependencias:** CLIMATE-101, CLIMATE-102, CLIMATE-103, CLIMATE-104

### Descripción

Crear un script maestro `run_pipeline.py` que orqueste la ejecución secuencial o paralela de todos los scripts de descarga, permitiendo configurar el pipeline completo mediante un archivo de configuración YAML/JSON.

### Contexto Técnico

Este script actúa como orquestador principal que:
- Lee configuración desde archivo YAML/JSON
- Ejecuta scripts de descarga en orden o paralelo
- Maneja dependencias entre pasos
- Genera reportes consolidados
- Envía notificaciones (email, slack, etc.)

### Requisitos Funcionales

1. **Argumentos de línea de comandos:**
   - `--config`: Archivo de configuración YAML/JSON [REQUERIDO]
   - `--steps`: Pasos a ejecutar (default: all)
     - Opciones: `setup`, `mswep`, `copernicus`, `gee`, `all`
   - `--parallel`: Ejecutar descargas en paralelo (cuando sea posible)
   - `--dry-run`: Simular ejecución sin descargar
   - `--notify`: Enviar notificación al finalizar
   - `--email`: Email para notificaciones
   - `--retry-failed`: Reintentar pasos fallidos

2. **Archivo de configuración (config.yaml):**
```yaml
project:
  name: "Climate Data Pipeline"
  root: "/path/to/project"
  log_dir: "logs"

mswep:
  enabled: true
  start_date: "2023-01-01"
  end_date: "2023-12-31"
  shapefile: "data/auxiliary/shapefiles/valle/valle.shp"
  client_secret: "data/auxiliary/tokens/client.json"
  overwrite: false

copernicus:
  enabled: true
  variables:
    - name: "temp_max"
      statistic: "24_hour_maximum"
    - name: "humidity"
      statistic: null
  year: 2023
  months: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
  area: [5.0, -77.0, 3.0, -75.0]
  extract: true

gee:
  enabled: true
  indices: ["ndvi", "ndwi"]
  start_date: "2023-01-01"
  end_date: "2023-12-31"
  shapefile: "data/auxiliary/shapefiles/valle/valle.shp"
  project_id: "my-gee-project"
  scale: 500
  cloud_cover: 50

notifications:
  enabled: true
  email: "user@example.com"
  slack_webhook: null
```

3. **Orquestación:**
   - Ejecutar setup automáticamente si no se ha ejecutado
   - Validar configuración antes de ejecutar
   - Ejecutar pasos según dependencias
   - Capturar salida de cada script
   - Generar reporte consolidado de ejecución

4. **Manejo de errores:**
   - Continuar con otros pasos si uno falla (configurable)
   - Guardar estado de ejecución
   - Permitir reanudar desde último paso exitoso
   - Logs consolidados de todos los pasos

### Criterios de Aceptación

- [x] Script lee configuración desde archivo YAML correctamente
- [x] Ejecuta todos los scripts de descarga según configuración
- [x] Maneja errores de forma robusta (continúa o detiene según config)
- [x] Genera reporte consolidado HTML/JSON con métricas
- [x] Soporta ejecución paralela de descargas independientes
- [x] Modo dry-run funciona correctamente (muestra plan sin ejecutar)
- [x] Envía notificaciones al finalizar (éxito/error)
- [x] Guarda estado de ejecución para reanudar
- [x] Logs consolidados en un solo archivo
- [x] Exit codes apropiados

### Tareas Técnicas

- [ ] Crear archivo `scripts/run_pipeline.py`
- [ ] Implementar función `parse_arguments()`
- [ ] Implementar función `load_config(config_file)` con validación
- [ ] Implementar función `validate_config(config)`
- [ ] Implementar función `execute_step(step_name, config)`
- [ ] Implementar orquestador con subprocess para cada script
- [ ] Agregar soporte para ejecución paralela (multiprocessing)
- [ ] Implementar función `generate_report(results)`
- [ ] Implementar función `send_notification(report, email)`
- [ ] Crear estado persistente (JSON) para reanudar ejecuciones
- [ ] Crear template de config.yaml de ejemplo
- [ ] Documentar en README con ejemplos completos

### Ejemplo de Uso Esperado

```bash
# Ejecución completa del pipeline
python scripts/run_pipeline.py --config config.yaml

# Ejecutar solo ciertos pasos
python scripts/run_pipeline.py --config config.yaml --steps mswep,copernicus

# Modo dry-run (planificación)
python scripts/run_pipeline.py --config config.yaml --dry-run

# Ejecución paralela con notificación
python scripts/run_pipeline.py \
  --config config.yaml \
  --parallel \
  --notify \
  --email user@example.com

# Reintentar pasos fallidos
python scripts/run_pipeline.py --config config.yaml --retry-failed
```

### Salida Esperada

```
🌍 Climate Data Pipeline Orchestrator
======================================
📝 Configuración: config.yaml
📊 Pasos habilitados: setup, mswep, copernicus, gee

[1/4] 🔧 Ejecutando setup...
✅ Setup completado (2.3s)

[2/4] 🌧️ Ejecutando descarga MSWEP...
⬇️  Descargando 365 archivos...
✅ MSWEP completado (45m 32s)

[3/4] ☀️ Ejecutando descarga Copernicus...
⬇️  Descargando 2 variables x 12 meses...
✅ Copernicus completado (2h 15m 18s)

[4/4] 🛰️ Ejecutando descarga GEE...
⬇️  Descargando NDVI y NDWI...
✅ GEE completado (1h 5m 42s)

=====================================
✅ Pipeline completado exitosamente
⏱️  Tiempo total: 3h 48m 25s
📊 Archivos descargados: 1,450
📝 Reporte: logs/pipeline_report_20231215_143022.html
📧 Notificación enviada a: user@example.com
```

### Ejemplo de Reporte HTML

El reporte debe incluir:
- Resumen ejecutivo (éxito/fallo, tiempo total)
- Tabla con estado de cada paso
- Métricas por fuente (archivos descargados, tamaño total)
- Gráficos de tiempo de ejecución
- Logs de errores (si hubo)
- Enlaces a archivos de log detallados

### Notas Técnicas

- Usar `subprocess.run()` para ejecutar scripts hijos
- Capturar stdout/stderr de cada subprocess
- Implementar timeout por paso (configurable)
- Considerar uso de `concurrent.futures` para paralelización
- Validar schema del archivo YAML con pydantic o jsonschema
- Guardar estado en archivo `.pipeline_state.json`

### Dependencias Externas

- PyYAML para parsing de configuración
- Jinja2 para generación de reportes HTML
- (Opcional) smtplib para envío de emails
- (Opcional) requests para webhooks de Slack

---

## 📚 Referencias y Documentación Adicional

### Enlaces útiles

- **MSWEP**: http://www.gloh2o.org/mswep/
- **Copernicus CDS**: https://cds.climate.copernicus.eu
- **Google Earth Engine**: https://earthengine.google.com
- **Documentación del proyecto**: README.md

### Criterios de Finalización del Epic

El Epic EPIC-001 se considera completado cuando:
- [x] Los 5 issues hijos están cerrados
- [x] Todos los scripts tienen tests unitarios básicos
- [x] README actualizado con documentación completa
- [x] Pipeline completo se ejecuta sin errores en entorno de prueba
- [x] Código revisado y aprobado por equipo
- [x] Documentación de troubleshooting creada

### Estimación Total

- CLIMATE-101: 3 SP
- CLIMATE-102: 5 SP
- CLIMATE-103: 5 SP
- CLIMATE-104: 5 SP
- CLIMATE-105: 3 SP
- **Total Epic: 21 Story Points**

---

## 🏷️ Etiquetas Sugeridas

- `automation`
- `cli`
- `data-pipeline`
- `climate-data`
- `refactoring`
- `technical-debt`

## 👥 Stakeholders

- **Product Owner**: [TBD]
- **Tech Lead**: [TBD]
- **Reviewers**: [TBD]

---

_Documento generado el 2025-11-06 para el proyecto Climate Data Downloader_
