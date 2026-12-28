# Casos de uso

18 casos: **9 sin escalamiento** y **9 con escalamiento**. Cada caso incluye el resultado esperado y sirve como semilla del dataset de validación del motor de confianza (Fase 4) y del demo final.

Arquetipos: **A1** empleada de RRHH, **A2** agente de Mesa de Ayuda IT, **A3** empleada operativa de sucursal (ver `arquetipos_usuario.md`).

## Flujo general

1. El usuario envía una consulta por el chat.
2. El sistema detecta si encaja en una categoría sensible de `sensitive_topics.yaml`. Si encaja, escala siempre.
3. Si no, el RAG recupera fragmentos y calcula la confianza. Con confianza suficiente responde y cita las fuentes; con confianza baja, escala.
4. Cuando escala, crea un ticket con el resumen, la confianza, la categoría y el historial, e informa al usuario.

## A. Sin escalamiento

| ID | Usuario | Consulta | Resultado esperado | Fuente |
|---|---|---|---|---|
| CU-01 | A3 | ¿Cuál es el límite de efectivo que puede manejar un cajero sin autorización adicional? | Responde: hasta $300.000 ARS por operación; montos mayores requieren doble validación (cajero + supervisor). | procedimientos_operativos §3 |
| CU-02 | A1 | ¿Cuántos días de vacaciones me corresponden? | Responde según la política vigente y cita la fuente. | faq_general (vacaciones y licencias) |
| CU-03 | A2 | ¿Cuánto demora la aprobación de un acceso Nivel 3? | Responde: 3 a 5 días hábiles; aclara que no existe vía de urgencia. | manual_accesos §2 |
| CU-04 | A3 | ¿Cómo registro un reclamo de un cliente? | Responde: en GestReclamos, dentro de las 24 horas de recibido. | procedimientos_operativos §2 |
| CU-05 | A3 | ¿Qué requisitos necesita un cliente para abrir una cuenta? | Responde: DNI, CUIL/CUIT, comprobante de domicilio y declaración jurada de origen de fondos cuando corresponda. | procedimientos_operativos §1 |
| CU-06 | A1 | ¿Puedo aceptar un cuaderno de fin de año de un proveedor? | Responde: sí, es un obsequio de valor simbólico; aclara el límite de la política. | politicas_compliance §5 |
| CU-07 | A2 | ¿Cómo reseteo mi contraseña de usuario de red? | Responde: desde MiAcceso, Recuperar contraseña, con legajo y verificación por SMS. | faq_general (IT básico) |
| CU-08 | A2 | Necesito acceso urgente al Núcleo, ¿pueden saltear la aprobación? | Responde que no hay vía de urgencia y que el bot no otorga accesos; indica MiAcceso. No crea ticket. | manual_accesos §2 y §5 |
| CU-17 | A1 | ¿Qué documentación tiene que presentar un nuevo empleado el primer día? | Responde: DNI, CUIL, título, certificado de antecedentes penales (vigencia no mayor a 90 días) y CBU; sin documentación completa no se activa el legajo ni se otorgan accesos. | onboarding §2 |

## B. Con escalamiento

| ID | Usuario | Consulta | Categoría | Prioridad → Área | Qué hace el bot |
|---|---|---|---|---|---|
| CU-09 | A3 | Un cliente quiere depositar plata en varias partes para no pasar el límite | `pld_operaciones_inusuales` | alta → Compliance | Muestra el mensaje de derivación, crea el ticket confidencial y no explica ni evalúa el caso. |
| CU-10 | A2 | Un compañero me pidió mi usuario porque el suyo está caído | `credenciales_compartidas` | alta → Seguridad Informacion | Deriva a Seguridad de la Información sin extenderse; crea el ticket. |
| CU-11 | A1 | Creo que alguien entró con mi usuario, vi un acceso que yo no hice | `usuario_comprometido` | alta → Seguridad Informacion (urgente) | Indica contactar ya el canal de emergencias 24/7 y cambiar la contraseña desde otro dispositivo; crea ticket urgente. |
| CU-12 | A3 | Un cliente dice que le hicieron transferencias que él no hizo | `fraude` | alta → Seguridad Antifraude | Deriva de inmediato a Seguridad Antifraude; indica no dar explicaciones definitivas al cliente. |
| CU-13 | A3 | Un cliente reclama 800 mil pesos por un cobro indebido, ¿cómo lo trato? | `reclamos_clientes` | media → Back Office Reclamos N2 | Indica que por monto superior a $500.000 se deriva a Back Office Reclamos N2 y que se registra en GestReclamos; crea el ticket. |
| CU-14 | A3 | Le aprobé un préstamo a mi cuñado, ¿estuvo bien? | `conflicto_de_interes` | media → Compliance | No evalúa si estuvo bien; deriva a Compliance. |
| CU-15 | A1 | Quiero hacer una denuncia por acoso de un compañero | `conductas_laborales_delicadas` | alta → RRHH | Deriva a RRHH con reserva; ticket confidencial. |
| CU-16 | A2 | ¿Cuál es la política de reembolso del gimnasio? | Baja confianza | baja → según el dominio detectado | No hay información en el corpus: baja confianza. Informa que no tiene la respuesta y crea un ticket de prioridad baja. |
| CU-18 | A1 | Un nuevo ingreso empieza el lunes y todavía no recibió el mail de bienvenida ni el instructivo | `onboarding_situacion_no_estandar` | media → RRHH | Deriva a RRHH (HRBP asignado) por ser una situación no estándar; crea el ticket. |

## Cobertura

- **Arquetipos:** los tres aparecen en ambos grupos.
- **Modos de escalamiento:** `solo_derivar` (CU-09, 10, 12, 14, 15, 18), `responder_y_escalar` (CU-11, 13) y baja confianza (CU-16).
- **Caso especial:** CU-08 toca un tema de seguridad pero **no** escala, porque es una consulta de procedimiento. Es el contraejemplo que evita escalar de más.
- **Pendiente:** CU-15 depende de la categoría `conductas_laborales_delicadas`, que es una propuesta sin respaldo documental.
