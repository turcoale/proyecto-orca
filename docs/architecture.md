# Arquitectura inicial

## Principio principal

El parser FIT no alimentará directamente la interfaz ni el motor de análisis. Primero convertirá los registros del fabricante a un modelo de dominio normalizado.

## Capas propuestas

- `parsers`: lectura de FIT, CSV, GPX u otros formatos.
- `models`: entidades y tipos del dominio deportivo.
- `analysis`: cálculos, detección de bloques y reglas.
- `storage`: persistencia local y repositorios.
- `ui`: interfaz de escritorio.
- `ai`: interpretación de texto y explicación de resultados.

## Flujo de datos

```text
Archivo FIT
    ↓
Parser específico
    ↓
Modelo normalizado
    ↓
Validación y correcciones
    ↓
Motor de análisis
    ↓
Persistencia / interfaz / exportación
```

## Decisiones pendientes

- Biblioteca FIT.
- Framework de interfaz gráfica.
- Motor de persistencia.
- Representación exacta de sesiones, bloques, intervalos y largos.
- Estrategia de identificación de archivos duplicados.
