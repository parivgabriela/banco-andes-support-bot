# Arquetipos de usuario

> Tres perfiles ficticios que representan a quienes usan el sistema. Cada uno participa de dos maneras posibles: como **persona que consulta** en el chat y/o como **persona que resuelve** los tickets escalados en el panel de administración.

## Resumen

| | A1 — Empleada de RRHH | A2 — Agente de Mesa de Ayuda IT | A3 — Empleada operativa de sucursal |
|---|---|---|---|
| Nombre ficticio | Carolina Méndez | Matías Ortiz | Lucía Herrera |
| Puesto | HR Business Partner (HRBP) | Agente de Mesa de Ayuda IT | Oficial de cuentas |
| Antigüedad | 6 años | 3 años | 1 año y medio |
| Uso del chat | Medio | Medio | **Alto** |
| Uso del panel | Resuelve tickets de RRHH | Resuelve tickets de accesos | No lo usa |
| Familiaridad con la tecnología | Media | Alta | Media |

---

## A1 — Carolina Méndez, HR Business Partner (HRBP)

**Contexto.** Atiende consultas de empleados sobre licencias, beneficios y liquidaciones, y recibe las declaraciones de conflicto de interés que se cargan en MiPortal RRHH. Como HRBP es además el contacto principal de los nuevos ingresos durante sus primeras semanas.

**Qué necesita del bot.** Confirmar rápido qué dice una política antes de contestarle a un empleado, y recibir derivaciones con contexto completo en lugar de tener que reconstruir la conversación.

**Consultas típicas**
- Vacaciones y licencias, modalidad de trabajo, beneficios.
- Cómo funcionan los recibos de sueldo y los trámites administrativos.
- Documentación del primer día, capacitaciones obligatorias y plazos del onboarding.
- Dónde declara un empleado un conflicto de interés.

**Temas sensibles que puede tocar:** `conductas_laborales_delicadas`, `sueldo_caso_individual`, `conflicto_de_interes`, `onboarding_situacion_no_estandar`.

**En el panel.** Revisa los tickets cuya área destino es RRHH.

**Qué le frustraría.** Un ticket sin la conversación original; respuestas del bot que contradigan la política vigente.

**Criterio de éxito.** Las consultas repetitivas dejan de llegarle y los tickets que recibe son realmente de criterio humano.

---

## A2 — Matías Ortiz, agente de Mesa de Ayuda IT

**Contexto.** Resuelve tickets de acceso y autenticación. Para sistemas Nivel 3 ejecuta el reseteo con validación de identidad por videollamada.

**Qué necesita del bot.** Que filtre las consultas de procedimiento (cómo pedir un acceso, tiempos de aprobación) y que le derive solo lo que requiere intervención.

**Consultas típicas**
- Diferencia entre niveles de acceso y qué aprobaciones requiere cada uno.
- Cuánto demora la aprobación de un acceso Nivel 3 (3 a 5 días hábiles, sin vía de urgencia).
- Cómo se resetea una contraseña de red y cómo una de sistema core.
- Qué perfil de acceso corresponde a un rol.

**Temas sensibles que puede tocar:** `credenciales_compartidas`, `acceso_indebido_detectado`, `usuario_comprometido`.

**En el panel.** Revisa tickets de accesos. Los incidentes de seguridad no son suyos: van a Seguridad de la Información.

**Qué le frustraría.** Que el bot prometa un acceso o un plazo que no existe; recibir como "urgente" lo que no lo es.

**Criterio de éxito.** Menos tickets de procedimiento y ninguna solicitud de acceso resuelta por fuera de MiAcceso.

---

## A3 — Lucía Herrera, oficial de cuentas de sucursal

**Contexto.** Abre cuentas, atiende reclamos de clientes y trabaja con montos altos y documentación. Es quien más consulta y quien más expuesta está a situaciones de riesgo.

**Qué necesita del bot.** Una respuesta rápida y correcta sobre el procedimiento mientras tiene al cliente adelante, y saber sin dudas cuándo debe frenar y derivar.

**Consultas típicas**
- Requisitos para abrir una cuenta; cuándo se exige declaración jurada de origen de fondos.
- Límite de efectivo en caja y doble validación.
- Cómo registrar un reclamo en GestReclamos y cuándo derivarlo.
- Pasos de un préstamo personal y qué hacer si el scoring rechaza.

**Temas sensibles que puede tocar:** `pld_operaciones_inusuales`, `fraude`, `reclamos_clientes`, `excepcion_procedimiento_operativo`, `regalos_beneficios_terceros`, `conflicto_de_interes`.

**En el panel.** No lo usa; recibe la confirmación de derivación en el chat.

**Qué le frustraría.** Que el bot le dé explicaciones largas ante una sospecha de fraude, o que escale preguntas simples de procedimiento.

**Criterio de éxito.** Responde al cliente sin salir del flujo y deriva correctamente los casos de riesgo.
