# Equivalencias de protección de datos — México

Mapa comparativo del marco chileno usado por esta skill con la regulación mexicana.
No es una traducción artículo por artículo ni una opinión legal de cumplimiento.

**Fecha de contraste:** 30 de julio de 2026.

## Alcance

La skill principal sigue auditando contra la Ley 19.628 de Chile en el texto
introducido por la Ley 21.719. Este documento sirve para identificar qué norma
mexicana debe revisarse al adaptar el inventario y los hallazgos.

En México hay dos regímenes principales:

- **Particulares:** la **Ley Federal de Protección de Datos Personales en
  Posesión de los Particulares** (LFPDPPP) aplica a personas físicas y morales
  privadas que tratan datos. Es la norma inicial para una app comercial como la
  barbería de `practica/`.
- **Sector público:** la **Ley General de Protección de Datos Personales en
  Posesión de Sujetos Obligados** (LGPDPPSO) aplica a autoridades y entidades
  de los poderes públicos, órganos autónomos, partidos políticos, fideicomisos
  y fondos públicos. Tiene obligaciones propias y no se debe sustituir por la
  LFPDPPP.

La base constitucional es el segundo párrafo del **artículo 16** de la
Constitución: reconoce la protección de datos y los derechos de acceso,
rectificación, cancelación y oposición.

## Equivalencias principales

| Referencia de Chile | Particulares en México | Diferencia o complemento relevante |
|---|---|---|
| Ley 21.719 y Ley 19.628 | LFPDPPP | No existe una única ley equivalente para ambos sectores: para organismos públicos aplica la LGPDPPSO. |
| Art. 2 · definiciones | LFPDPPP, art. 2 | Define dato personal, dato sensible, consentimiento, tratamiento, responsable, encargado, transferencia y derechos ARCO. |
| Art. 3 y 3 c) · principios y proporcionalidad | LFPDPPP, arts. 5, 10, 11 y 12 | Incluye los principios de proporcionalidad, finalidad y calidad; los datos deben ser necesarios, adecuados y relevantes. |
| Art. 5 · acceso | LFPDPPP, arts. 21 y 22 | Es el primero de los derechos **ARCO**. |
| Art. 6 · rectificación | LFPDPPP, arts. 21 y 23 | Permite corregir datos inexactos, incompletos o desactualizados. |
| Art. 7 · supresión | LFPDPPP, art. 24 | El equivalente se denomina **cancelación**: primero genera un periodo de bloqueo y después la supresión; no promete borrado físico inmediato. |
| Art. 8 · oposición | LFPDPPP, art. 26 | Permite oponerse o pedir el cese del tratamiento en los supuestos legales. |
| Art. 8 bis · decisiones automatizadas | LFPDPPP, art. 26, fr. II | Cubre la oposición a tratamientos automatizados que produzcan efectos jurídicos no deseados o afecten significativamente. No contiene el mismo detalle expreso de explicación y revisión humana que la norma chilena. |
| Art. 8 ter · bloqueo temporal | Sin equivalente privado idéntico | La LFPDPPP prevé bloqueo como consecuencia de la cancelación en su art. 24; no reproduce el derecho chileno autónomo de suspensión temporal mientras se resuelve una solicitud. |
| Art. 9 · portabilidad | Sin derecho expreso equivalente en la LFPDPPP | La LGPDPPSO sí reconoce portabilidad para sujetos obligados en su art. 51. Para particulares, entregar un formato interoperable es una buena práctica, no debe presentarse como un derecho legal idéntico sin revisión jurídica adicional. |
| Art. 11 · procedimiento y plazos | LFPDPPP, arts. 27 a 34, especialmente 31 | El responsable responde una solicitud ARCO en hasta **20 días hábiles** y, si procede, la hace efectiva en los **15 días hábiles** siguientes. Cada plazo puede ampliarse una vez por un periodo igual si se justifica. |
| Art. 12 · consentimiento | LFPDPPP, arts. 7 a 9 | El consentimiento puede ser expreso o tácito como regla general; los datos sensibles requieren consentimiento expreso y por escrito, salvo excepciones legales. Deben existir mecanismos para revocarlo. |
| Art. 14 ter · política pública e información | LFPDPPP, arts. 14 a 17 | El instrumento equivalente es el **aviso de privacidad**: informa responsable, datos, finalidades, medios para limitar uso o divulgación, vías ARCO y cambios al aviso. |
| Art. 14 ter k) · retirar consentimiento | LFPDPPP, art. 7 | El aviso debe establecer los mecanismos y procedimientos para revocar el consentimiento. |
| Art. 14 ter l) · información sobre automatización | LFPDPPP, art. 26, fr. II | Hay protección por oposición frente a ciertos tratamientos automatizados; el aviso de privacidad no tiene el listado chileno de explicaciones sobre lógica aplicada. |
| Art. 14 quáter · protección desde el diseño y por defecto | LFPDPPP, arts. 5, 12, 13 y 18 | No usa esa denominación de manera expresa. Las bases más cercanas son proporcionalidad, responsabilidad y medidas de seguridad administrativas, técnicas y físicas. |
| Art. 15 bis · encargado y proveedores | LFPDPPP, arts. 13, 20, 35 y 36 | Exige que el responsable asegure el respeto al aviso de privacidad, confidencialidad y reglas de transferencia. Para sujetos obligados, la LGPDPPSO, arts. 52 a 58, exige contrato o instrumento jurídico, instrucciones, seguridad, confidencialidad, devolución o supresión y límites a subcontratación. |
| Art. 15 ter · evaluación de impacto | Sin obligación general equivalente para particulares | La LGPDPPSO, arts. 68 a 72, exige evaluación de impacto antes de tratamientos públicos intensivos o relevantes. En una empresa privada debe analizarse la normativa sectorial y contractual aplicable; no se debe afirmar que la LFPDPPP impone la misma evaluación general. |
| Art. 16 · datos sensibles | LFPDPPP, arts. 2, fr. VI, 8 y 9 | Salud, información genética, creencias, opiniones políticas y preferencia sexual son ejemplos de datos sensibles; su tratamiento tiene un estándar de consentimiento más alto. |
| Arts. 27 a 29 · transferencia internacional | LFPDPPP, arts. 35 y 36 | Regula juntas las transferencias nacionales e internacionales: normalmente se informa en el aviso y se obtiene consentimiento, con excepciones legales. No replica la lista chilena de países adecuados. Para sector público véanse los arts. 59 a 64 de la LGPDPPSO. |
| Art. 34 bis c) · no responder a tiempo | LFPDPPP, art. 58, frs. I y II | El incumplimiento injustificado de solicitudes ARCO o la negligencia en su trámite son infracciones. |
| Art. 34 quáter k) · omitir evaluación de impacto | Sin clasificación privada idéntica | La LFPDPPP no clasifica las infracciones como leves, graves y gravísimas ni crea esa infracción privada específica. Sus arts. 58 y 59 prevén infracciones y sanciones; en sector público la evaluación se rige por la LGPDPPSO. |

## Autoridades y vías de reclamación

| Ámbito | Autoridad o vía |
|---|---|
| Particulares | La **Secretaría Anticorrupción y Buen Gobierno** es la “Secretaría” competente en la LFPDPPP. Vigila, verifica, resuelve procedimientos de protección de derechos e impone sanciones conforme a sus arts. 38 y 39. |
| Sector público federal | La misma Secretaría tiene atribuciones de garantía, revisión y verificación en la LGPDPPSO, art. 81. |
| Sector público especializado y local | Las **Autoridades garantes** definidas por la LGPDPPSO, art. 3, fr. II, actúan según el poder, órgano o entidad federativa de que se trate; la ley prevé su coordinación y atribuciones en el art. 83. |
| Revisión judicial | Las personas titulares pueden acudir al juicio de amparo ante juzgados y tribunales federales especializados, según el procedimiento aplicable. |

No se debe presentar al **INAI** como autoridad vigente para nuevas actuaciones bajo
este marco: las leyes de 2025 reasignaron las referencias y atribuciones a los
entes que corresponden. Para una entidad federativa debe verificarse además su
legislación armonizada y autoridad competente local.

## Otras normas que pueden sumarse

Estas normas no sustituyen a las dos leyes principales; entran en juego sólo si
el producto realiza la actividad indicada.

| Caso | Norma o autoridad a revisar |
|---|---|
| Base constitucional | Constitución Política de los Estados Unidos Mexicanos, art. 16. |
| Desarrollo operativo para particulares | Reglamento de la LFPDPPP, publicado en 2011. La compilación oficial aún lo lista; como antecede a la ley de 2025, su compatibilidad debe verificarse antes de usarlo como fuente única. |
| Información crediticia | Ley para Regular las Sociedades de Información Crediticia y la Comisión Nacional Bancaria y de Valores. La LFPDPPP excluye expresamente ciertos supuestos de sociedades de información crediticia. |
| Atención médica o expediente clínico | Ley General de Salud y NOM-004-SSA3-2012, del expediente clínico, además de la norma de datos que corresponda al prestador público o privado. |
| Telecomunicaciones | Ley en Materia de Telecomunicaciones y Radiodifusión y disposiciones de la Agencia de Transformación Digital y Telecomunicaciones, si el servicio está dentro de ese sector regulado. |

## Preguntas mínimas al adaptar una app privada

1. ¿Existe un aviso de privacidad integral y está disponible antes o al recabar
   los datos?
2. ¿Hay un canal documentado para derechos ARCO, con responsable asignado y los
   plazos de 20 + 15 días hábiles?
3. ¿La “eliminación” implementa cancelación, bloqueo, supresión y aviso a
   terceros cuando corresponde, en vez de prometer borrado inmediato?
4. ¿Se evitan datos sensibles de salud en texto libre? Si son indispensables,
   ¿se verificó el consentimiento expreso y por escrito, además de las normas
   sectoriales?
5. ¿El aviso informa finalidades y transferencias, y los proveedores reciben
   únicamente los datos necesarios bajo controles de confidencialidad?

## Fuentes oficiales

- [LFPDPPP — Cámara de Diputados, texto vigente](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf)
- [LGPDPPSO — Cámara de Diputados, texto vigente](https://www.diputados.gob.mx/LeyesBiblio/pdf/LGPDPPSO.pdf)
- [Constitución Política de los Estados Unidos Mexicanos](https://www.diputados.gob.mx/LeyesBiblio/pdf/CPEUM.pdf)
- [Reglamentos federales vigentes — Cámara de Diputados](https://www.diputados.gob.mx/LeyesBiblio/regla.htm)
- [Ley para Regular las Sociedades de Información Crediticia](https://www.diputados.gob.mx/LeyesBiblio/pdf/LRSIC.pdf)
- [NOM-004-SSA3-2012, del expediente clínico — DOF](https://dof.gob.mx/normasOficiales.php?codp=4909&view=si)
- [Ley en Materia de Telecomunicaciones y Radiodifusión](https://www.diputados.gob.mx/LeyesBiblio/ref/lmtr.htm)

---

*Documento técnico de orientación. La base de licitud, las excepciones, los
plazos de conservación, las transferencias y la normativa sectorial deben ser
revisados por asesoría jurídica mexicana antes de operar.*
