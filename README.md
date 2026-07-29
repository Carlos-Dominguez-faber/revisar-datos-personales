# revisar-datos-personales

Skill de Claude Code que audita un proyecto frente a la **Ley 21.719** de
protección de datos personales de Chile, vigente desde el **1 de diciembre de
2026**.

No te dice "sí cumples". Te entrega un inventario de los datos personales que
trata tu sistema, diez puntos revisados con evidencia de archivo y línea, y —lo
más importante— la lista honesta de lo que **no se pudo verificar** leyendo el
código.

---

## Por qué existe

Si le preguntas a un agente *"¿mi app cumple con la ley de protección de datos?"*,
te va a decir que sí. Es una pregunta de sí o no, y los modelos son
complacientes.

Esta skill cambia la pregunta. En vez de pedir un veredicto, pide un inventario
con evidencia:

- Toda afirmación va con `archivo:línea`. Sin eso, no entra al reporte.
- Lo que no se puede comprobar leyendo el repo se marca `NO VERIFICABLE`, no se
  asume bien.
- El borrado se verifica **contra datos reales**, no contra el código que dice
  que borra.

---

## Instalación

```bash
git clone <url-del-repo> ~/.claude/skills/revisar-datos-personales
```

O copia la carpeta a `~/.claude/skills/` si la descargaste. Reinicia Claude Code
y la skill queda disponible.

## Uso

Dentro del proyecto que quieres auditar:

```
Revisa este proyecto con la skill de datos personales
```

También responde a: *auditar privacidad*, *revisar cumplimiento*, *21.719*,
*minimización de datos*, *derecho de supresión*.

---

## Qué revisa

| # | Punto | Artículo |
|---|---|---|
| 1 | Inventario de datos personales | 2 y 3 |
| 2 | Minimización y proporcionalidad | 3 c) y 14 quáter |
| 3 | Consentimiento con evidencia | 12 y 14 ter k) |
| 4 | Los seis derechos, como endpoints | 5 a 9 |
| 5 | Borrado que borra de verdad | 8 |
| 6 | Plazos de las solicitudes | 11 |
| 7 | Política pública de tratamiento | 14 ter |
| 8 | Inventario de terceros | 15 bis |
| 9 | Transferencia internacional | 27 a 29 |
| 10 | Decisiones automatizadas trazables | 8 bis y 15 ter |

Incluye tres plantillas para llenar: registro de tratamiento, runbook de brecha
de seguridad y evaluación de proveedores.

---

## Pruébala primero contra un caso conocido

Hay un proyecto de práctica con **nueve errores sembrados a propósito** y
documentados. Córrela ahí antes que en tu proyecto real: vas a ver de inmediato
qué tan buena es, porque sabes de antemano cuál es la respuesta correcta.

¿Encontró los nueve? ¿Inventó alguno que no existe?

---

## ¿Y si no tengo usuarios en Chile?

La ley te alcanza si ofreces bienes o servicios a personas que están en Chile
—aunque sean gratis— o si monitoreas su comportamiento. Un SaaS gratuito con
usuarios chilenos entra.

Y si de verdad no te aplica todavía: casi todo esto es común al RGPD europeo, y
es hacia donde va el resto de América Latina. El trabajo no se pierde.

---

## Esto no es asesoría legal

Esta skill produce un inventario técnico y una lista de preguntas. La redacción
de tu política de privacidad, tus contratos con proveedores y la decisión sobre
qué base de licitud aplica a cada tratamiento son trabajo de un abogado.

Úsala para saber **qué preguntar**, no para concluir que ya estás cubierto.

---

Hecha para la comunidad de [Imperio Agéntico](https://www.skool.com/).
