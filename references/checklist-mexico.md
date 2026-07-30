# Los diez puntos — México

Elige el régimen antes de usar esta lista:

- **Particulares:** la Ley Federal de Protección de Datos Personales en Posesión
  de los Particulares (**LFPDPPP**) aplica a empresas y demás responsables
  privados.
- **Sector público:** la Ley General de Protección de Datos Personales en
  Posesión de Sujetos Obligados (**LGPDPPSO**) aplica a autoridades y entidades
  públicas. Sus requisitos no se trasladan automáticamente a particulares.

No es asesoría legal. Reporta siempre `ENCONTRADO`, `CORRECTO` o `NO
VERIFICABLE` con evidencia de archivo y línea. Los puntos destacan la ruta de
particulares e identifican las diferencias relevantes para el sector público.

---

## 1 · Inventario y proporcionalidad

**Qué buscar:** todo campo que identifique o haga identificable a una persona
física, en esquemas, formularios, tipos, logs y payloads enviados a terceros.

**Delata el problema:**

- Campos que se solicitan pero no se leen ni se necesitan para la finalidad.
- Texto libre (`notas`, `observaciones`, `comentarios`) que puede contener salud
  u otra información sensible.
- Objetos JSON completos en auditoría, analítica o trazas de error.
- Datos conservados sin una finalidad o plazo identificable.

**El arreglo:** por cada campo sin finalidad demostrable, eliminarlo o documentar
la finalidad y el límite de conservación. Contrasta las finalidades con el aviso
de privacidad; si éste está fuera del repositorio, es `NO VERIFICABLE`.

> LFPDPPP, arts. 2, 5, 10 y 12. Para sujetos obligados, LGPDPPSO, arts. 3, 10 y
> 19.

---

## 2 · Consentimiento y datos sensibles

**Qué buscar:** cómo se solicita, registra y revoca el consentimiento; y qué
camino especial existe para datos sensibles.

**Delata el problema:**

- Un único checkbox para finalidades distintas o casillas preseleccionadas.
- No conservar la versión del aviso, fecha, canal o finalidad consentida.
- Tratar datos de salud, genéticos, creencias, opiniones políticas o preferencia
  sexual como si fueran datos comunes.
- No existir procedimiento para revocar el consentimiento.

**El arreglo:** registrar evidencia de consentimiento por finalidad cuando sea la
base aplicable; limitar datos sensibles y verificar el consentimiento expreso y
por escrito, salvo que aplique una excepción legal. La base de licitud y sus
excepciones requieren revisión jurídica; no se infieren del repositorio.

> LFPDPPP, arts. 7 a 9.

---

## 3 · Aviso de privacidad antes del tratamiento

**Qué buscar:** aviso integral o aviso simplificado/enlace al integral disponible
antes o al momento de recabar datos, y la relación entre el texto publicado y el
sistema real.

**Debe informar, entre otros:** identidad y domicilio del responsable, datos
tratados, finalidades, opciones para limitar uso o divulgación, medios para los
derechos ARCO, transferencias y cómo se comunicarán los cambios.

**Delata el problema:** no hay aviso, es una plantilla genérica, omite
finalidades reales o no hay vínculo entre la versión que aceptó la persona y el
tratamiento que ejecuta la app.

**El arreglo:** generar el inventario primero y contrastarlo contra el aviso;
guardar su versión cuando resulte necesario. Un documento en un CMS o sitio
externo es `NO VERIFICABLE` si no está en el repositorio.

> LFPDPPP, arts. 14 a 17 y 35. Para sujetos obligados, LGPDPPSO, arts. 20 y 21.

---

## 4 · Derechos ARCO como caminos reales

**Qué buscar:** mecanismos verificables para acceso, rectificación, cancelación
y oposición, con identidad del solicitante, estado y evidencia de respuesta.

| Derecho | Qué debe existir |
|---|---|
| Acceso | Entrega de los datos personales tratados y la información aplicable. |
| Rectificación | Corrección de datos inexactos, incompletos o desactualizados. |
| Cancelación | Flujo que lleve a bloqueo y luego supresión, cuando proceda. |
| Oposición | Canal para oponerse o solicitar el cese en los supuestos legales. |

**Delata el problema:** el único camino es un correo sin registro, el endpoint de
"eliminación" sólo desactiva la cuenta o se publicita portabilidad como un derecho
general de particulares.

**Nota de alcance:** la LFPDPPP no contiene un derecho general de portabilidad
equivalente al chileno. La LGPDPPSO sí reconoce portabilidad para sujetos
obligados. No mezclar los dos regímenes.

> LFPDPPP, arts. 21 a 26. LGPDPPSO, art. 51 (portabilidad).

---

## 5 · Cancelación, bloqueo y supresión verificables

**Qué buscar:** todos los lugares en que se replica un dato cuando se concede la
cancelación: tabla primaria, historial, logs, colas, caché, respaldos, exports y
proveedores.

**Delata el problema:** un `deleted_at`, una cuenta desactivada o un mensaje que
promete borrado inmediato sin que exista un mapa de destinos del dato.

**El arreglo:** implementar y probar el flujo que corresponda: cancelación,
periodo de bloqueo y posterior supresión; informar a terceros cuando sea
procedente. Si una obligación exige conservación, limitarla, documentarla y no
presentarla como eliminación total.

> LFPDPPP, arts. 10 y 24.

---

## 6 · Plazos y trazabilidad de solicitudes ARCO

**Qué buscar:** una bitácora de solicitudes con fecha de recepción, verificación
de identidad, estado, decisión, fecha de notificación y prueba de ejecución.

**Plazos para particulares:** el responsable debe comunicar la determinación en
hasta **20 días hábiles**; si procede, hacerla efectiva dentro de los **15 días
hábiles** siguientes. Cada plazo puede ampliarse una vez por un periodo igual, si
se justifican las circunstancias.

**Delata el problema:** no hay reloj ni estado; una bandeja de correo es la única
trazabilidad; el sistema anuncia plazos de Chile, de RGPD o de otro régimen.

> LFPDPPP, arts. 27 a 34, especialmente art. 31. Para sujetos obligados,
> LGPDPPSO, art. 45; verifica las diferencias procedimentales aplicables.

---

## 7 · Seguridad, confidencialidad y brechas

**Qué buscar:** controles administrativos, técnicos y físicos acordes al riesgo;
accesos mínimos, secreto de datos, registro de incidentes y procedimiento de
notificación a personas titulares cuando una vulneración las afecte de forma
significativa.

**Delata el problema:** secretos expuestos en el repo, datos personales en logs,
roles sin restricción, respaldos accesibles públicamente o ningún runbook de
incidentes.

**El arreglo:** separar accesos, cifrar y registrar según el riesgo, minimizar
logs y preparar un runbook que preserve evidencia. No aplicar por defecto un
plazo de 72 horas: la LFPDPPP exige notificación inmediata cuando la
vulneración afecte significativamente los derechos patrimoniales o morales.

> LFPDPPP, arts. 18 a 20.

---

## 8 · Encargados, proveedores y confidencialidad

**Qué buscar:** cada proveedor que reciba datos: hosting, correo, CRM, analítica,
IA, soporte, mensajería y monitoreo de errores.

**Por cada uno:** qué datos recibe, finalidad, ubicación, controles de seguridad,
confidencialidad, instrucciones documentadas, subcontratación y qué ocurre al
terminar el servicio.

**Delata el problema:** se envía el objeto completo de usuario a trazas, modelos
de IA o analítica sin una finalidad documentada; proveedor sin restricciones de
confidencialidad; ausencia de evidencia contractual fuera del repo.

**El arreglo:** enviar sólo los datos necesarios y someter al encargado a las
instrucciones del responsable y la confidencialidad. Los contratos y paneles de
proveedores normalmente se reportan como `NO VERIFICABLE`.

> LFPDPPP, arts. 13, 18 y 20. Para sujetos obligados, LGPDPPSO, arts. 52 a 58.

---

## 9 · Transferencias nacionales e internacionales

**Qué buscar:** destinos fuera del responsable —incluidos servicios en la nube—,
qué datos reciben, finalidad, si son transferencia o encargo, y lo que declara el
aviso de privacidad.

**Delata el problema:** se publicita que los datos "no salen del país" pero hay
proveedores externos, o se transfieren datos a terceros sin informar ni evaluar
el consentimiento o la excepción aplicable.

**El arreglo:** inventariar todos los flujos y contrastarlos con el aviso, el
consentimiento y las excepciones legales. No importar la lista chilena de países
adecuados: la LFPDPPP regula transferencias nacionales e internacionales con su
propio esquema.

> LFPDPPP, arts. 35 y 36. Para sujetos obligados, LGPDPPSO, arts. 59 a 64.

---

## 10 · Decisiones automatizadas y evaluación de impacto

**Qué buscar:** scoring, aprobaciones, rechazos, priorización, moderación,
detección de fraude o cualquier tratamiento automatizado que produzca efectos
jurídicos no deseados o afecte significativamente a una persona.

**Delata el problema:** resultado sin registro de factores o versión del modelo,
sin canal de oposición; o afirmación de que una empresa privada tiene la misma
obligación general de evaluación de impacto que un sujeto obligado.

**El arreglo:** conservar trazabilidad suficiente y un camino de oposición en los
supuestos legales. Para particulares, no prometer un derecho idéntico a la
explicación y revisión humana de Chile: la LFPDPPP reconoce oposición frente a
ciertos tratamientos automatizados, pero su texto no replica ese detalle.

**Diferencia decisiva:** no hay en la LFPDPPP una evaluación de impacto general
equivalente a la chilena. La LGPDPPSO sí exige evaluación previa para ciertos
tratamientos intensivos o relevantes del sector público.

> LFPDPPP, art. 26, fr. II. LGPDPPSO, arts. 68 a 72.

---

## Lo que esta auditoría no cubre

Fuera de alcance y para asesoría jurídica mexicana:

- La base de licitud, excepciones de consentimiento y procedencia concreta de
  cada derecho ARCO.
- La redacción y publicación definitiva del aviso de privacidad.
- Contratos con encargados, transferencias y subcontrataciones.
- Plazos de conservación, obligaciones fiscales y normativa estatal o sectorial.
- La autoridad competente y los requisitos específicos de un sujeto obligado.
- Salud, crédito, telecomunicaciones u otra regulación especial aplicable.
