---
name: indice
description: "Índice de los 7 formularios de Oposición a la ejecución, tercerías y recursos en la ejecución — Demandas y solicitudes. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Oposición a la ejecución, tercerías y recursos en la ejecución — Demandas y solicitudes: índice de formularios

> Plugin `formularios-oposicion-a-la-ejecucion` · 7 formularios · normativa revisada el 25-11-2026.

## Qué es

Para defenderse en la ejecución o discutir sus incidentes: oposición del ejecutado por motivos de fondo y procesales y su impugnación, tercerías de dominio y de mejor derecho, suspensión de la ejecución, nulidad de actuaciones y recursos contra las resoluciones de la ejecución.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-oposicion-a-la-ejecucion:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-oposicion-a-la-ejecucion-contestaciones`: Contestaciones y oposiciones
- `formularios-oposicion-a-la-ejecucion-escritos-y-documentos`: Recursos, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras

### Demandas, peticiones y solicitudes iniciales (7)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1446 | Demanda de tercería de dominio del cónyuge del deudor por bien privativo embargado | `demanda-terceria-dominio-conyuge-deudor-bien-privativo-civ-1446` |
| CIV-1447 | Demanda de tercería de dominio sobre un bien confesado como privativo | `demanda-terceria-dominio-sobre-bien-confesado-como-civ-1447` |
| CIV-1534 | Demanda de tercería de dominio frente al ejecutante | `demanda-terceria-dominio-frente-ejecutante-civ-1534` |
| CIV-1623 | Demanda de tercería de mejor derecho de acreedores laborales frente a la Seguridad Social en apremio | `demanda-terceria-mejor-derecho-acreedores-laborales-civ-1623` |
| CIV-1642 | Demanda de tercería de mejor derecho en el orden civil | `demanda-terceria-mejor-derecho-orden-civil-civ-1642` |
| CIV-1691 | Demanda de tercería de dominio sobre inmueble aportado a una sociedad sin inscribir en el Registro | `demanda-terceria-dominio-sobre-inmueble-aportado-civ-1691` |
| CIV-1695 | Demanda de tercería de dominio contra embargo preventivo de finca recibida en dación sin escritura | `demanda-terceria-dominio-contra-embargo-preventivo-civ-1695` |
