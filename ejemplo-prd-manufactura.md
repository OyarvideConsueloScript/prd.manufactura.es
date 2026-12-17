# Ejemplo completo: registro digital de descartes en el arranque de máquina

> ⚠️ **Caso ficticio con fines didácticos.** La empresa, las personas y todos los números son inventados para mostrar cómo completar la plantilla [`prd-liviano-manufactura.md`](prd-liviano-manufactura.md). No representan a ninguna organización real.

## 0. Ficha

| Campo | Valor |
|---|---|
| Iniciativa | Registro digital de descartes en el arranque (RDA) |
| Dueño/a (PM) | Lucía Ferrer (ficticia) |
| Equipo | Producto, 1 desarrollador, jefe de planta, referente de calidad, 2 operarios referentes |
| Versión / fecha | v0.3 · 17/12/2026 |
| Estado | En revisión |
| Revisan | Jefe de planta, Calidad, TI |
| Aprueba | Gerente de operaciones |

## 1. Problema

En la planta de Gráfica Ejemplo S.A., las dos máquinas offset descartan en promedio **8,5 % de los pliegos** de cada orden, y la mayor parte se pierde en el arranque, mientras se ajusta color y registro. Hoy los descartes se anotan a mano en una planilla de papel al final del turno, por lo que supervisión y calidad se enteran de los problemas al día siguiente y no se sabe qué motivos pesan más.

**Costo de no resolverlo:** unos 36.000 pliegos por mes por encima de la meta propuesta (≈ USD 1.440 mensuales a USD 0,04 el pliego, además del tiempo de máquina) y reclamos por entregas demoradas cuando hay que reimprimir.

**Evidencia:**
- Planillas de papel de los últimos 3 meses (cargadas a mano para el análisis): 8,5 % de scrap promedio; 31 % de las planillas sin motivo de descarte.
- 7 entrevistas (3 operarios, 2 supervisores, 1 calidad, 1 planificación) y 4 horas de observación en turno mañana y noche.
- Patrón repetido en 6 de 7 entrevistas: "no sabemos si el problema es el papel, la tinta o la regulación hasta que termina la orden".

## 2. Planta y proceso afectado

| Dimensión | Detalle |
|---|---|
| Planta / sector / línea | Impresión offset, máquinas M1 y M2 |
| Proceso | Desde la liberación de la orden de producción hasta el cierre del lote impreso |
| Equipos | 2 máquinas offset de 4 colores |
| Turnos y volumen | 3 turnos; ≈ 1.200.000 pliegos impresos por mes entre ambas |
| Sistemas actuales | Orden en papel, planilla de descartes en papel, Excel de calidad cargado a mano |
| Restricciones del entorno | Ruido alto, manos con tinta y guantes, una tablet compartida por máquina, wifi irregular en el sector, 2 turnos con personal que usa poco el celular en el trabajo |

## 3. Usuarios y partes interesadas

| Rol | Qué hace hoy | Qué necesita | Cómo se ve afectado |
|---|---|---|---|
| Operario/a de máquina | Anota descartes en papel al final | Cargar rápido, sin escribir mucho | Cambia el momento y el medio del registro |
| Supervisión de turno | Revisa planillas al día siguiente | Ver el scrap durante el turno | Pasa a tomar decisiones en el momento |
| Calidad | Carga datos en Excel | Datos confiables y con motivo | Deja de transcribir |
| Mantenimiento | Se entera de fallas por aviso verbal | Alertas de motivos repetidos | Recibe información para prevenir |
| Planificación | Recibe cierres tarde | Saber el real por orden | Mejora la replanificación |
| Gerencia de operaciones | Ve reportes mensuales | Indicadores semanales | Obtiene visibilidad |

## 4. Objetivo y métricas

**Objetivo:** reducir el scrap de arranque de las máquinas M1 y M2 de 8,5 % a 5,5 % en 90 días desde el inicio del piloto, haciendo visibles los descartes y sus motivos durante el turno.

| Métrica | Definición | Línea de base | Meta | Fecha | Fuente y frecuencia |
|---|---|---|---|---|---|
| Scrap (%) | pliegos descartados ÷ pliegos procesados × 100 | 8,5 % | 5,5 % | 90 días del inicio del piloto | Registro digital; semanal |
| OEE (%) | Disponibilidad × Rendimiento × Calidad | 60,7 % (78 % × 85 % × 91,5 %) | 62,7 % (si Disponibilidad y Rendimiento no cambian y Calidad sube a 94,5 %) | 90 días | Calidad; mensual |
| Tiempo de preparación (min) | Última pieza buena de la orden anterior → primera pieza buena de la nueva | 45 min | ≤ 45 min (no empeorar); objetivo secundario 35 min | 90 días | Registro digital; semanal |
| Descartes con motivo cargado | Registros con motivo ÷ total de registros | 69 % | ≥ 95 % | 30 días | Registro digital; semanal |

**Métricas de control:** producción por hora (no debe bajar), incidentes de seguridad (0), tiempo de carga por registro (≤ 60 s) y satisfacción de operarios (encuesta de 3 preguntas al cierre del piloto).

## 5. Alcance

| Entra (piloto, M1, turnos mañana y tarde) | No entra (por ahora) | Por qué |
|---|---|---|
| Registro de descartes en tablet con motivo obligatorio | Lectura automática desde la máquina (sensores) | Requiere integración que hoy no está disponible |
| Total acumulado por orden visible en pantalla | Integración con el ERP | Se evalúa tras el piloto |
| Resumen del turno para supervisión | Cálculo automático de OEE completo | Primero se valida la calidad del dato |
| Funcionamiento sin conexión con sincronización | Turno noche y M2 | Se suman después de evaluar el piloto |

## 6. Solución propuesta

Una pantalla simple en la tablet de cada máquina: el operario elige la orden activa, toca el motivo de descarte desde una lista de íconos grandes, ingresa la cantidad con botones numéricos y confirma. La supervisión ve en su tablet un resumen por orden y por motivo, actualizado durante el turno.

### Historias de usuario priorizadas

| Prioridad | Historia | Criterios de aceptación (resumen) |
|---|---|---|
| Must | Como operario, quiero registrar un descarte en menos de 1 minuto, para no frenar la máquina. | Máx. 4 toques; motivo obligatorio; funciona sin conexión; un operario sin práctica lo completa en < 60 s con una sola demostración. |
| Must | Como supervisor, quiero ver el scrap acumulado por orden durante el turno, para decidir si freno y ajusto. | Se actualiza en ≤ 5 s tras cada registro; muestra % y cantidad; diferencia 0 con la suma de registros. |
| Should | Como calidad, quiero ver los motivos de descarte más frecuentes de la semana, para priorizar acciones. | Ranking por motivo; filtro por máquina y turno; exportable a CSV. |
| Could | Como mantenimiento, quiero recibir un aviso cuando un mismo motivo se repita 3 veces en un turno, para revisar la máquina. | Aviso en pantalla de supervisión; umbral configurable. |

**Ejemplo de criterios (historia 1, formato Dado/Cuando/Entonces):**
- **Dado** que el operario seleccionó la orden activa de M1, **cuando** registra 120 pliegos con motivo "Registro de color", **entonces** el total de la orden aumenta en 120 y la pantalla muestra el nuevo valor en menos de 2 segundos.
- **Dado** que no hay conexión, **cuando** el operario confirma un registro, **entonces** queda guardado en la tablet con la marca "pendiente" y se sincroniza al reconectar sin duplicarse.

## 7. Riesgos, supuestos y dependencias

| Tipo | Descripción | Prob. | Impacto | Mitigación / plan B | Responsable |
|---|---|---|---|---|---|
| Riesgo | Baja adopción: los operarios sienten que "los controlan" | M | A | Co-diseñar con 2 operarios referentes; aclarar que el dato es del proceso, no de la persona; no mostrar scrap por persona | PM + jefe de planta |
| Riesgo | Los motivos no reflejan las causas reales | M | M | Lista de motivos validada con calidad y operarios; revisión quincenal; opción "otro" con texto | Calidad |
| Riesgo | Wifi irregular provoca pérdidas de datos | A | M | Modo sin conexión con cola local y sincronización | Desarrollo |
| Supuesto | La tablet actual soporta la aplicación y tiene batería para un turno | M | M | Prueba previa; plan B con tablet nueva | TI |
| Dependencia | TI habilita las tablets en la red y el acceso | — | A | Pedido formal con 3 semanas de anticipación | PM |
| Dependencia | Calidad define el catálogo de motivos | — | M | Taller de 1 hora en semana 1 | Calidad |

**Seguridad, calidad y normativa:** las tablets se usan solo cuando la máquina está en condición segura y según los procedimientos de la planta. Los registros no incluyen datos personales sensibles; se registra el turno y la máquina, no el nombre del operario, salvo decisión explícita de la planta.

## 8. Plan y lanzamiento

| Hito | Fecha | Responsable | Criterio para pasar al siguiente |
|---|---|---|---|
| Descubrimiento (entrevistas y observación) | Completado | PM | Línea de base y problemas validados |
| Catálogo de motivos y prototipo en papel/Figma | Semana 1-2 | PM + Calidad | 2 operarios completan la tarea sin ayuda |
| Versión piloto en M1 (mañana y tarde) | Semana 3-4 | Desarrollo | Criterios de aceptación de historias Must cumplidos |
| Piloto | Semana 5-12 | PM + Jefe de planta | Registros con motivo ≥ 95 %; sin caídas de producción |
| Evaluación | Semana 13 | PM | Scrap ≤ 5,5 % o tendencia clara; decisión de escalar |
| Despliegue a M2 y turno noche | Después de la evaluación | PM | Aprobación de gerencia |

**Capacitación y comunicación:** 15 minutos en el puesto, dentro del turno, con un operario referente como guía; afiche de una página en cada máquina; pizarra semanal con el scrap de la línea.
**Plan de vuelta atrás:** si hay caída de producción o rechazo marcado, se vuelve a la planilla en papel y se revisan los hallazgos antes de reintentar.

## 9. Cómo vamos a medir y decidir
- Revisión de métricas **semanal** con jefe de planta y calidad.
- **Éxito del piloto:** scrap ≤ 5,5 % (o baja sostenida de al menos 2 puntos), motivos cargados ≥ 95 %, tiempo de carga ≤ 60 s y sin impacto negativo en producción por hora.
- **Decisión final:** escalar a M2 y turno noche, ajustar y repetir el piloto, o frenar.

## 10. Preguntas abiertas

| Pregunta | Responsable | Fecha límite |
|---|---|---|
| ¿Quién mantiene el catálogo de motivos después del piloto? | Calidad | Semana 2 |
| ¿Se necesita acuerdo con representantes del personal antes del piloto? | Recursos Humanos | Semana 1 |
| ¿La tablet actual aguanta un turno completo? | TI | Semana 2 |
