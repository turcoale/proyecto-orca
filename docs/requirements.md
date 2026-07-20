# Requisitos iniciales

## Objetivo general

Proyecto Orca será una aplicación de escritorio en Python para analizar entrenamientos deportivos. La primera versión estará enfocada en natación en pileta y utilizará archivos FIT de COROS como fuente principal.

## Requisitos funcionales principales

1. Importar y validar uno o varios archivos FIT.
2. Extraer sesiones, vueltas, largos, eventos y métricas disponibles.
3. Convertir los datos a un modelo interno independiente del fabricante.
4. Detectar largos, pausas, intervalos y bloques.
5. Mostrar resúmenes generales y análisis por bloque.
6. Analizar ritmo, regularidad, eficiencia y señales deportivas de fatiga.
7. Guardar un historial local y evitar duplicados.
8. Permitir correcciones sin reemplazar el dato original.
9. Registrar contexto subjetivo y material utilizado.
10. Comparar entrenamientos entre sí.
11. Exportar datos y análisis a JSON, CSV y texto.
12. Cargar entrenamientos planificados mediante un editor por bloques.
13. Interpretar rutinas escritas en lenguaje natural.
14. Comparar planificación y ejecución.

## Requisitos no funcionales

- Funcionamiento local y sin conexión.
- Compatibilidad inicial con Linux y Windows.
- Arquitectura modular y extensible.
- Type hints y pruebas automatizadas.
- Errores controlados y registro de logs.
- Trazabilidad de datos, cálculos, correcciones e inferencias.
- Privacidad: no enviar información a servicios externos sin autorización.

## Reglas de negocio

- El archivo original nunca se modifica.
- La ausencia de datos no equivale a cero.
- Las unidades internas serán metros y segundos.
- Toda corrección conserva el valor original.
- Las inferencias deben indicar su origen o nivel de confianza.
- Los indicadores de fatiga no constituyen diagnósticos médicos.
- Una interpretación de IA requiere revisión antes de guardarse.

## Criterio central

El sistema distinguirá claramente:

1. Datos registrados por el dispositivo.
2. Métricas calculadas.
3. Correcciones realizadas por el usuario.
4. Inferencias automáticas.
5. Interpretaciones generadas por IA.
