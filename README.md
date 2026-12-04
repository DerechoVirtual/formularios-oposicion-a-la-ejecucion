# Oposición a la ejecución, tercerías y recursos en la ejecución — Demandas y solicitudes

> Plugin `formularios-oposicion-a-la-ejecucion` · **7 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para defenderse en la ejecución o discutir sus incidentes: oposición del ejecutado por motivos de fondo y procesales y su impugnación, tercerías de dominio y de mejor derecho, suspensión de la ejecución, nulidad de actuaciones y recursos contra las resoluciones de la ejecución.

Esta parte reúne: **Demandas y solicitudes**.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-oposicion-a-la-ejecucion:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-oposicion-a-la-ejecucion
/plugin install formularios-oposicion-a-la-ejecucion@formularios-oposicion-a-la-ejecucion
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-oposicion-a-la-ejecucion`.

## Otras partes de esta colección

Los formularios de «Oposición a la ejecución, tercerías y recursos en la ejecución» están repartidos en varios plugins. Instala los que necesites:

- [formularios-oposicion-a-la-ejecucion-contestaciones](https://github.com/DerechoVirtual/formularios-oposicion-a-la-ejecucion-contestaciones): Contestaciones y oposiciones
- [formularios-oposicion-a-la-ejecucion-escritos-y-documentos](https://github.com/DerechoVirtual/formularios-oposicion-a-la-ejecucion-escritos-y-documentos): Recursos, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras

## Formularios

Este plugin trae 7 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-oposicion-a-la-ejecucion:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
