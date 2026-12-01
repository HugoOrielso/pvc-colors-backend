# Plan de calidad de PVC Colors

Documento de trabajo para A1, A2, A3, A5 y A7. Los responsables se indican por función para que el equipo asigne a sus integrantes. Los umbrales son propuestas para la evaluación.

## Responsabilidades y admisión de cambios

| Función | Responsabilidad |
| --- | --- |
| Desarrollo frontend | Revisar navegación, formularios, integración con la API y experiencia por rol |
| Desarrollo backend | Revisar reglas de acceso, persistencia, validaciones e integración de pagos |
| Revisión de calidad | Revisar cambios, registrar defectos, ejecutar la matriz y custodiar evidencias |
| Responsable de entrega | Confirmar revisiones, versiones evaluadas y concordancia del informe con las evidencias |

Flujo propuesto: definir criterios por historia, implementar en una rama, revisar cambios, ejecutar build y controles aplicables, validar los recorridos de usuario y registrar los resultados. La entrega requiere compilación correcta en ambos repositorios, recorridos críticos aprobados, evidencia de acceso denegado y tratamiento registrado para defectos críticos.

## Verificación y validación

| Tipo | Actividad | Responsable | Evidencia esperada |
| --- | --- | --- | --- |
| Verificación | Revisar reglas de acceso de Express contra la matriz de roles | Backend y calidad | Revisión por ruta y resultados esperados |
| Verificación | Ejecutar build de ambos repositorios y lint del frontend | Desarrollo | Registro con commit y resultado |
| Verificación | Revisar que las migraciones se apliquen en una base desechable | Backend | Estado de migraciones |
| Validación | Recorrer catálogo, carrito y checkout con datos sintéticos y pago de prueba | Frontend y calidad | Resultado de cada paso del recorrido |
| Validación | Revisar con usuarios de prueba que cada rol vea funciones acordes con sus tareas | Calidad | Acta y registro de discrepancias |

## Matriz ISO/IEC 25010

| Característica | Subcaracterística | Métrica | Umbral propuesto | Resultado |
| --- | --- | --- | --- | --- |
| Adecuación funcional | Corrección funcional | Casos críticos aprobados / casos críticos ejecutados | 100 % | Pendiente |
| Seguridad | Confidencialidad | Casos de acceso indebido rechazados / casos de rechazo ejecutados | 100 % | Pendiente |
| Fiabilidad | Tolerancia a fallos | Casos de reintento de pago sin doble factura ni doble descuento / casos ejecutados | 100 % | Pendiente |
| Mantenibilidad | Capacidad de prueba | Cobertura de líneas en módulos críticos, excluyendo código generado | ≥ 80 % | Pendiente |

## Cálculo y comparación de métricas

Usa los mismos filtros, alcance y configuración en la medición inicial y final. Guarda los reportes por commit.

| Métrica | Procedimiento |
| --- | --- |
| Complejidad ciclomática | Extraer por función del analizador, agrupar por módulo y reportar máximo y promedio |
| Cobertura | Dividir las líneas ejecutadas por las líneas instrumentadas y multiplicar por 100. Desglosar por módulo |
| Defectos por KLOC | Dividir los defectos confirmados por las miles de líneas de código fuente analizadas. Registrar qué se cuenta como defecto |
| Deuda técnica | Registrar el esfuerzo de remediación estimado por el analizador, con versión, reglas y alcance comparables |

## Autodiagnóstico CMMI preliminar

Se observan repositorios Git y automatización de compilación y despliegue. La revisión local carece de registros de seguimiento de requisitos, aceptación, mediciones y gestión repetible de defectos para sustentar un nivel superior. **Nivel inicial como hipótesis**, sujeto a entrevistas y registros del equipo. Plan de mejora: vincular requisitos con cambios y pruebas, asignar responsables de revisión y registrar métricas y acciones en cada entrega.
