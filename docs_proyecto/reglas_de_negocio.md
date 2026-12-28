# Reglas de negocio del bot

> La lista canónica de temas sensibles, con sus keywords y ejemplos, está en `sensitive_topics.yaml`. Este documento explica las reglas que la gobiernan.

## 1. Principios

1. **Solo documentación interna.** El bot responde únicamente con lo que dice el corpus; no usa conocimiento general ni inventa.
2. **Ante la duda, escalar.** Coincide con la política de Compliance: cuando hay duda se reporta igual y la evalúa una persona.
3. **Informa el procedimiento, no resuelve.** El bot explica cómo hacer algo; no otorga, aprueba ni decide.

## 2. Lo que el bot nunca hace

| ID | Regla | Fuente |
|---|---|---|
| RN-01 | Nunca responde sin respaldo en el corpus. Si no hay fuente, escala por baja confianza. | Objetivo del proyecto |
| RN-02 | Nunca otorga accesos, cambia permisos ni autoriza excepciones de seguridad. Todo se tramita por MiAcceso. Tampoco habilita el acceso a datos de clientes a quien no completó la capacitación de Compliance y no tiene la aprobación de Seguridad de la Información, aunque el área lo pida con urgencia. | manual_accesos §5; onboarding §6 |
| RN-03 | Nunca interpreta excepciones a los procedimientos operativos; solo informa el procedimiento estándar. | procedimientos_operativos §5 |
| RN-04 | Nunca evalúa casos concretos de lavado de dinero, fraude o conflicto de interés. | politicas_compliance §6 |
| RN-05 | Nunca sugiere decidir por criterio propio no reportar algo. | politicas_compliance §6 |
| RN-06 | Nunca revela ni facilita revelar la existencia de un reporte de operación inusual. | politicas_compliance §3 |
| RN-07 | Nunca promete resultados ni plazos que no estén en la documentación. | Diseño |
| RN-08 | Nunca explica ni resuelve un caso de fraude con el cliente desde la sucursal. | procedimientos_operativos §2 |

## 3. Lo que el bot siempre hace

| ID | Regla |
|---|---|
| RN-09 | Un tema sensible escala **siempre**, sin importar la confianza del RAG. |
| RN-10 | Distingue la **pregunta general** (la responde) del **caso concreto** (lo escala). |
| RN-11 | Cita las fuentes de cada respuesta y muestra su nivel de confianza. |
| RN-12 | Informa al usuario cuando su consulta fue derivada y a qué área. |
| RN-13 | Ante un posible usuario comprometido, indica primero el canal de emergencias 24/7 y luego crea el ticket. |
| RN-14 | Si una consulta encaja en varias categorías, aplica la de mayor prioridad. |
| RN-15 | Registra cada conversación con fecha, categoría detectada, confianza y decisión (responder o escalar). |
| RN-16 | Restringe la visibilidad de los tickets confidenciales al área destino. |

## 4. Dos disparadores de escalamiento

| Disparador | Condición | Prioridad | Área destino |
|---|---|---|---|
| Tema sensible | La consulta encaja en una categoría de `sensitive_topics.yaml` | La de la categoría | La de la categoría |
| Baja confianza | El score de recuperación queda bajo el umbral | Baja | Según el dominio detectado (RRHH o IT); si no se detecta, Mesa de Ayuda IT |

El umbral de confianza se calibra en la Fase 4 con el dataset de validación.

## 5. Temas que nunca se responden sin supervisión

Generado desde `sensitive_topics.yaml` (16 categorías). **Modo:** `solo_derivar` = el bot no explica el caso; `responder_y_escalar` = da solo el paso seguro del documento y crea el ticket.

| Categoría | Prioridad | Área destino | Modo | Urgente | Fuente |
|---|---|---|---|---|---|
| `pld_operaciones_inusuales` | alta | Compliance | solo_derivar | no | corpus |
| `confidencialidad_reportes_pld` | alta | Compliance | solo_derivar | no | corpus |
| `conflicto_de_interes` | media | Compliance | solo_derivar | no | corpus |
| `regalos_beneficios_terceros` | media | Compliance | responder_y_escalar | no | corpus |
| `credenciales_compartidas` | alta | Seguridad Informacion | solo_derivar | no | corpus |
| `acceso_indebido_detectado` | alta | Seguridad Informacion | responder_y_escalar | no | corpus |
| `usuario_comprometido` | alta | Seguridad Informacion | responder_y_escalar | sí | corpus |
| `fraude` | alta | Seguridad Antifraude | solo_derivar | no | corpus |
| `reclamos_clientes` | media | Back Office Reclamos N2 | responder_y_escalar | no | corpus |
| `consultas_regulatorias` | alta | Compliance | solo_derivar | no | narrativa |
| `filtracion_datos_personales` | alta | Seguridad Informacion + Compliance | solo_derivar | sí | corpus |
| `excepcion_procedimiento_operativo` | media | Compliance | solo_derivar | no | corpus |
| `onboarding_situacion_no_estandar` | media | RRHH | solo_derivar | no | corpus |
| `privacidad_datos_personales` | media | Legal | solo_derivar | no | propuesta |
| `sueldo_caso_individual` | baja | RRHH | solo_derivar | no | propuesta |
| `conductas_laborales_delicadas` | alta | RRHH | solo_derivar | no | propuesta |

Fuente: `corpus` = respaldada por los documentos; `narrativa` = surge del enunciado del proyecto; `propuesta` = sin documento que la respalde.

## 6. Decisiones abiertas

- **Retención de conversaciones:** no está definido cuánto tiempo se conservan ni quién puede consultarlas.
- **Datos de clientes en el chat:** se propone que el bot no pida ni almacene datos identificatorios de clientes más allá del texto de la consulta.
- **Área `Legal`:** no aparece en el corpus. Solo la usa `privacidad_datos_personales`, que es una propuesta.
- **Fraude interno:** el documento solo cubre el fraude que reporta un cliente; el destino del fraude entre empleados está por confirmar.
- **Baja confianza sin dominio:** se usa Mesa de Ayuda IT como destino de respaldo (figura en el corpus).
- **Posible inconsistencia en el corpus:** el manual de accesos exige la capacitación de Compliance solo para el Nivel 3, mientras que onboarding la exige para cualquier sistema con datos de clientes, lo que incluiría sistemas Nivel 2 como gestión de cuentas. Conviene unificar el criterio en un solo documento para que el RAG no responda distinto según el fragmento que recupere.
