# Proyecto Orca

Aplicación de escritorio en Python para analizar entrenamientos deportivos, inicialmente natación en pileta, a partir de archivos FIT generados por relojes COROS.

El objetivo es transformar datos registrados por el dispositivo en análisis trazables: detectar bloques, calcular métricas, comparar entrenamientos planificados y ejecutados, identificar tendencias y asistir al atleta con observaciones basadas en evidencia.

## Estado

Proyecto en etapa inicial de definición y arquitectura.

## Principios

- Separar datos originales, métricas calculadas e interpretaciones.
- Normalizar los datos antes de analizarlos.
- Mantener el motor de análisis independiente de la interfaz y del formato FIT.
- Conservar siempre el archivo y los valores originales.
- Hacer que toda conclusión sea trazable.
- Funcionar localmente y sin conexión a Internet.

## Alcance del MVP

- Importación de archivos FIT de COROS.
- Modelo interno normalizado.
- Resumen general y tabla de largos.
- Detección básica de intervalos y bloques.
- Análisis de ritmo y regularidad.
- Carga de entrenamientos planificados.
- Comparación entre planificación y ejecución.
- Persistencia local e historial.
- Correcciones manuales sin perder el dato original.
- Exportación a JSON y texto.

## Estructura

```text
proyecto-orca/
├── README.md
├── ROADMAP.md
├── CHANGELOG.md
├── pyproject.toml
├── docs/
├── src/orca/
├── tests/
└── samples/
```

## Desarrollo

Requiere Python 3.12 o superior.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[dev]'
pytest
```

## Licencia

Pendiente de definición.
