# Perfil de empresa — BancoAndes

> Empresa **ficticia** creada para este proyecto. Las cifras de dotación son una distribución aproximada inventada, coherente con los documentos del corpus. Ningún dato es real.

## 1. Resumen

BancoAndes es un banco digital de tamaño mediano con **800 empleados**. Opera principalmente por homebanking y app, y mantiene una red reducida de sucursales para apertura de cuentas, caja, préstamos y atención presencial. Es una entidad regulada: tiene un Programa de Prevención de Lavado de Dinero y Financiamiento del Terrorismo (PLD/FT) a cargo de un Oficial de Cumplimiento, y sus procesos de reclamos están sujetos a auditoría interna y externa.

## 2. Estructura organizacional (dotación ficticia aproximada)

| Área | Dotación | Función | Relación con el bot |
|---|---:|---|---|
| Sucursales y Banca Minorista | 280 | Atención presencial, caja, apertura de cuentas, préstamos | Principal usuario del chat |
| Operaciones y Back Office | 150 | Procesamiento operativo, Back Office Reclamos Nivel 2 | Usuario y receptor de tickets de reclamos |
| Tecnología e IT (incluye Mesa de Ayuda) | 120 | Plataformas, soporte, reseteo de sistemas core | Usuario y receptor de tickets de accesos |
| Riesgos (incluye Riesgo Crediticio y scoring) | 50 | Evaluación crediticia, excepciones formales | Usuario |
| Comercial, Producto y Marketing | 50 | Productos, campañas, canales digitales | Usuario |
| Finanzas, Legal y Administración | 45 | Contabilidad, asuntos legales, administración | Usuario |
| Seguridad de la Información y Antifraude | 35 | Seguridad, auditoría de accesos, Seguridad Antifraude | Receptor de tickets de seguridad y fraude |
| Compliance y PLD/FT | 25 | Oficial de Cumplimiento, monitoreo, conflictos de interés | Receptor de tickets de compliance |
| RRHH | 25 | Selección, liquidación, beneficios, onboarding | Usuario y receptor de tickets de personal |
| Atención al Cliente digital | 20 | Contact center y canales digitales | Usuario |
| **Total** | **800** | | |

Cada sucursal y área cuenta con un **Oficial de Cumplimiento** de referencia para dudas regulatorias.

## 3. Sistemas y canales internos

Los sistemas se clasifican en tres niveles según la sensibilidad de la información (manual de accesos):

| Nivel | Sistemas | Cómo se obtiene el acceso |
|---|---|---|
| 1 — Básico | Correo corporativo, intranet, MiPortal RRHH | Automático desde el primer día |
| 2 — Operativo | Gestión de cuentas, GestReclamos, scoring de préstamos | Aprobación del líder directo |
| 3 — Core / Sensible | Núcleo (sistema central de cuentas), sistema antifraude, base completa de clientes, sistema de Compliance/PLD | Líder directo + Seguridad de la Información + capacitación de Compliance vigente |

Canales: **MiAcceso** (solicitud de accesos y recuperación de contraseña de red), **Mesa de Ayuda IT** (tickets), **canal de emergencias de Seguridad de la Información** (24/7) y la **intranet** (perfiles por rol, organigrama, productos y procedimientos).

## 4. Contexto regulatorio y de riesgo

- Programa PLD/FT con obligación de reporte para todo empleado.
- Reportes de operaciones inusuales estrictamente confidenciales.
- Política de conflicto de interés con declaración formal obligatoria.
- Política de regalos y beneficios de terceros.
- Principio de mínimo privilegio en accesos, con auditoría trimestral de accesos Nivel 3.
- Requisitos de auditoría interna y externa sobre el cierre de reclamos.

Esto justifica el diseño del bot: hay temas que **no pueden resolverse automáticamente** (fraude, lavado, conflictos de interés, reclamos de monto alto, incidentes de seguridad) y deben derivarse a una persona.

## 5. Problema de la Mesa de Ayuda interna

La Mesa de Ayuda recibe consultas repetitivas sobre políticas de compliance, procedimientos operativos y accesos a sistemas core. Gran parte se responde con documentación que ya existe, lo que consume tiempo del equipo y retrasa los casos que sí requieren criterio humano.

## 6. Alcance del proyecto

**Incluido (MVP):** consultas de empleados sobre RRHH, IT básico, accesos, procedimientos operativos y compliance; escalamiento a humanos; panel de tickets; métricas.

**Fuera de alcance por ahora:** versión para clientes finales, integración con sistemas reales, autenticación corporativa real, canales como WhatsApp o Teams.

## 7. Corpus documental

| Archivo | Contenido |
|---|---|
| `faq_general_bancoandes.md` | Vacaciones y licencias, modalidad de trabajo, beneficios, IT básico, recibos de sueldo y aspectos administrativos, otros (organigrama) |
| `manual_accesos_bancoandes.md` | Niveles de acceso, cómo solicitarlos, contraseñas y doble factor, revocación y auditoría, situaciones especiales |
| `politicas_compliance_bancoandes.md` | PLD/FT, señales de alerta, confidencialidad de reportes, conflictos de interés, regalos |
| `procedimientos_operativos_bancoandes.md` | Apertura de cuentas, reclamos, operaciones de caja, préstamos personales |
| `onboarding_bancoandes.md` | Proceso de incorporación de empleados nuevos |

> Estos documentos son el **único** conocimiento del bot. Los documentos del propio proyecto (este perfil, arquetipos, casos de uso, reglas de negocio y `sensitive_topics.yaml`) **no deben indexarse** en el vector store.
