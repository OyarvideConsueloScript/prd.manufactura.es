# PRD liviano para manufactura (plantilla)

Pensado para iniciativas de producto o mejora en una planta, taller o proceso productivo. Entra en 3-4 páginas. Borrá las guías en cursiva al completar.
Ver un ejemplo completo en [`ejemplo-prd-manufactura.md`](ejemplo-prd-manufactura.md) y el checklist en [checklist de PRD](https://github.com/OyarvideConsueloScript/checklists-producto-es/blob/main/prd.md).

---

## 0. Ficha

| Campo | Valor |
|---|---|
| Iniciativa | |
| Dueño/a (PM) | |
| Equipo | |
| Versión / fecha | |
| Estado | borrador / en revisión / aprobado |
| Revisan | |
| Aprueba | |

## 1. Problema
*2-4 líneas. Qué pasa, a quién, dónde y con qué evidencia. Sin mencionar la solución.*

**Costo de no resolverlo:** *dinero, tiempo, scrap, reclamos, riesgo de seguridad.*

**Evidencia:** *datos de producción, entrevistas (cantidad y roles), observaciones en planta.*

## 2. Planta y proceso afectado

| Dimensión | Detalle |
|---|---|
| Planta / sector / línea | |
| Proceso (inicio → fin) | |
| Máquinas o equipos | |
| Turnos y volumen | |
| Sistemas actuales | |
| Restricciones del entorno | *ruido, guantes, polvo, conectividad, dispositivos permitidos, idioma* |

## 3. Usuarios y partes interesadas

| Rol | Qué hace hoy | Qué necesita | Cómo se ve afectado |
|---|---|---|---|
| Operario/a | | | |
| Supervisión | | | |
| Calidad | | | |
| Mantenimiento | | | |
| Planificación / Producción | | | |
| Dirección / Finanzas | | | |

## 4. Objetivo y métricas

**Objetivo (una frase):**

| Métrica | Definición / fórmula | Línea de base | Meta | Fecha | Fuente y frecuencia |
|---|---|---|---|---|---|
| Scrap (%) | unidades descartadas ÷ unidades procesadas × 100 | | | | |
| OEE (%) | Disponibilidad × Rendimiento × Calidad | | | | |
| Tiempo de preparación / cambio | minutos desde la última pieza buena de la orden anterior hasta la primera pieza buena de la nueva | | | | |
| Otra (FPY, paradas, reclamos, retrabajo) | | | | | |

**Métricas de control** *(no deben empeorar)*: *producción por hora, seguridad, calidad final, satisfacción del personal.*

> **Glosario rápido**
> - **Scrap:** material o piezas descartadas que no llegan a producto bueno.
> - **OEE (Efectividad Global del Equipo):** Disponibilidad (tiempo operando ÷ tiempo planificado) × Rendimiento (velocidad real ÷ velocidad ideal) × Calidad (piezas buenas ÷ piezas totales).
> - **FPY (First Pass Yield):** porcentaje de piezas buenas a la primera, sin retrabajo.
> - **Tiempo de ciclo:** tiempo para producir una unidad. **Takt time:** ritmo al que se necesita producir para satisfacer la demanda.

## 5. Alcance

| Entra (versión 1 / piloto) | No entra (por ahora) | Por qué |
|---|---|---|
| | | |

## 6. Solución propuesta
*Qué hace, desde la perspectiva de quien la usa. Flujo principal, pantallas o bocetos, reglas de negocio.*

### Historias de usuario priorizadas

| Prioridad | Historia | Criterios de aceptación (resumen) |
|---|---|---|
| Must | Como [rol], quiero [acción], para [resultado] | |
| Should | | |
| Could | | |

## 7. Riesgos, supuestos y dependencias

| Tipo | Descripción | Prob. (A/M/B) | Impacto (A/M/B) | Mitigación / plan B | Responsable |
|---|---|---|---|---|---|
| Riesgo | *Baja adopción por el personal de turno noche* | | | | |
| Riesgo | *Datos incompletos en la línea de base* | | | | |
| Supuesto | *Hay conectividad en el sector* | | | | |
| Dependencia | *TI habilita las tablets en la red* | | | | |

**Seguridad, calidad y normativa:** *procedimientos de seguridad industrial, normas de calidad (por ejemplo ISO 9001 si aplica), trazabilidad y datos personales de operarios.*

## 8. Plan y lanzamiento

| Hito | Fecha | Responsable | Criterio para pasar al siguiente |
|---|---|---|---|
| Descubrimiento en planta | | | |
| Prototipo validado con operarios | | | |
| Piloto (1 línea, 1 turno) | | | |
| Evaluación del piloto | | | |
| Despliegue gradual | | | |

**Capacitación y comunicación:** *quién, cuándo, en qué formato (en el puesto, turnos incluidos).*
**Plan de vuelta atrás:** *cómo volvemos al método anterior si falla.*

## 9. Cómo vamos a medir y decidir
- Revisión de métricas cada: ___
- Criterio de éxito del piloto: ___
- Qué decisión se toma al final (escalar, ajustar o frenar): ___

## 10. Preguntas abiertas

| Pregunta | Responsable | Fecha límite |
|---|---|---|
| | | |
