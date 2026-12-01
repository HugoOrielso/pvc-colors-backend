# Lista de chequeo del examen de calidad

Revisión documental de PVC Colors. **P** significa implementación o evidencia parcial. **N** indica que la revisión local no encontró evidencia suficiente. Estados preliminares. Los reportes, capturas y resultados deben asociarse al commit de cada repositorio que se entregue.

| ID | Estado | Evidencia revisada y trabajo pendiente |
| --- | --- | --- |
| A1 | P | [Plan SQA](calidad.md). El equipo debe ratificar responsables y exportar el plan aprobado como `docs/plan_sqa.pdf`. |
| A2 | P | [Tabla de verificación y validación](calidad.md). Pendientes actas o resultados de ejecución. |
| A3 | P | [Matriz de calidad](calidad.md) con características, métricas y umbrales propuestos. Faltan mediciones. |
| A4 | N | Faltan configuración, criterio de aprobación y reportes SAST inicial y final. |
| A5 | P | [Procedimiento de cálculo](calidad.md). Faltan resultados por módulo y su análisis. |
| A6 | P | [Workflow del backend](../.github/workflows/deploy.yml) y workflow del frontend. Compilan y despliegan imágenes. Faltan pruebas, etapa SAST y reporte de ejecución. |
| A7 | P | [Autodiagnóstico preliminar](calidad.md). Falta validarlo con evidencias del equipo. |
| A8 | P | Existe historial Git. El equipo debe evidenciar su convención de commits, estrategia de ramas y tag o commits de entrega. |
| B1 | P | [Diagrama de datos, STRIDE y CIA](seguridad.md). Reevaluar el riesgo residual tras aplicar y verificar controles. |
| B2 | P | [Mapeo OWASP Top 10:2025](seguridad.md#mapeo-owasp-top-10-b2). Los controles observados y sus brechas requieren validación en el entorno evaluado. |
| B3 | P | [Autenticación y permisos](../README.md#autenticación). Faltan pruebas registradas y resolver discrepancias de autorización. |
| B4 | N | Falta acreditar TLS en el entorno evaluado, implementar cifrado autenticado AES-256 para un campo sensible y documentar la gestión de claves. |
| B5 | P | [Validación de entradas y archivos](seguridad.md). Faltan pruebas negativas y evidencia de todos los controles de subida. |
| B6 | N | Faltan reportes DAST inicial y final, clasificación de hallazgos y verificación de correcciones. |
| B7 | N | Faltan eventos de auditoría, reglas y evidencia de envío a un sistema de monitoreo. |
| B8 | P | El [README](../README.md#ejecución-local) documenta variables y los proyectos tienen lockfiles. Faltan archivos de ejemplo, revisión de secretos en el historial y reporte SCA que respalde el estado. |
| B9 | P | [Inventario y brechas de privacidad](seguridad.md), términos públicos y texto del checkout. Faltan política y aviso aprobados, evidencia de la autorización y tratamiento de solicitudes. |
| C1 | P | [Manifiesto del backend](../package.json) declara ISC. Falta confirmar la decisión de ambos repositorios, añadir el texto de licencia aplicable y revisar licencias de dependencias. |
| C2 | P | Se usó Codex para revisar el código y redactar documentación. El equipo debe confirmar la titularidad, verificar atribuciones y firmar su declaración de ética y uso de IA. |
| C3 | N | Falta el informe de vigilancia de 2 a 3 páginas con al menos tres fuentes, alternativas e implicaciones para el proyecto. |

## Informe técnico final

La portada debe identificar el equipo, integrantes, fecha, repositorios y versiones evaluadas. El resumen debe incluir alcance, conteo C/P/N por bloque y los tres hallazgos principales con sus acciones. Usa los diagramas de ambos README y el inventario de datos para la sección de arquitectura. Por cada ID registra estado, implementación, ruta o commit, resultado observado y acción tomada.

Compara métricas iniciales y finales y documenta riesgo residual, deuda técnica, conclusiones y plan de mejora. Adjunta checklist, reportes, capturas y configuración. El examen solicita referencias APA y el archivo `Informe_Equipo_<n>.pdf`. Registra fecha, herramienta y versión en capturas y usa datos sintéticos.
