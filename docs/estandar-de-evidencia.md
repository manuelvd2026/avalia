# Estándar abierto de evidencia AvalIA — v0.2 (propuesta)

*23 de diciembre de 2026*

Este documento propone un formato común para describir evidencia profesional
basada en entregables confirmados por el cliente. Es abierto para que
cualquier plataforma o IA pueda emitirlo y cualquier empleador pueda
auditarlo con la misma regla.

## Nota de cambios respecto a v0.1

La v0.1 extraía la evidencia del historial de trabajo con la IA. La v0.2,
tras crítica externa (Perplexity y Claude de Anthropic, diciembre de 2026),
cambia la fuente de la verdad:

1. La unidad de evidencia es un **entregable terminado confirmado por el
   cliente**, no el historial con la IA.
2. La IA puede ayudar a **redactar** el paquete (escribano, no testigo); su
   participación es importante pero **no indispensable**. Lo indispensable es
   la confirmación del cliente.
3. **No se pide el historial completo**: solo el proyecto que la persona
   aprueba mostrar.
4. Se eliminan las **aptitudes inferidas** del historial. La forma de
   trabajar se expresa solo como hechos observables.
5. La capa de Confianza deja de ser un sello: son **hechos comprobados**.

## Principios

1. **Evidencia, no declaraciones.** Toda afirmación sobre una persona debe
   rastrearse hasta un paquete de evidencia.
2. **Procedencia verificable, no medición objetiva.** El estándar certifica de
   dónde salió la evidencia y quién la confirmó; el juicio sobre la
   competencia es de quien contrata.
3. **Confirmación del cliente como ancla.** Un paquete sin confirmación de
   quien recibió el trabajo es una señal, no un hecho, y se etiqueta así.
4. **Consentimiento granular.** La persona decide qué proyecto muestra y con
   quién se comparte cada paquete. El historial completo nunca se pide ni se
   comparte.
5. **Sin etiquetas psicológicas.** Se describen hechos observables, nunca
   rasgos de personalidad ni aptitudes inferidas de conversaciones.

## Paquete de evidencia

Unidad mínima del estándar. Cada paquete describe un entregable concreto:

| Campo | Descripción |
|---|---|
| `entregable` | Qué se produjo y se entregó (herramienta, campaña, documento, servicio). |
| `fecha_entrega` | Cuándo se entregó, y si fue en la fecha acordada. |
| `rol_de_la_persona` | Qué dirigió, decidió o corrigió la persona. |
| `resultado` | Qué pasó con el entregable (se usó, se probó, se corrigió, se abandonó). |
| `cliente` | Quién recibió el trabajo (identidad verificable, mostrada según consentimiento). |
| `confirmacion_cliente` | Qué hechos confirmó el cliente y cuándo. Vacío = no verificado. |
| `redaccion` | Cómo se armó el paquete: a mano o con ayuda de IA desde el proyecto aprobado. |
| `nivel_de_confianza` | 1, 2 o 3, según la escala siguiente. |

## Niveles de confianza

- **Nivel 1 — Autodeclarado.** La persona afirma algo sin paquete que lo
  respalde, o con paquete sin confirmación. Se muestra como señal débil,
  nunca como hecho.
- **Nivel 2 — Redactado con ayuda de IA.** Paquete armado con asistencia de
  IA desde el proyecto que la persona aprobó mostrar (o armado a mano con el
  mismo formato). La IA ordena y redacta; no atestigua. Sigue sin ser hecho
  hasta que el cliente confirma.
- **Nivel 3 — Verificado por tercero.** Paquete cuyos hechos confirmó el
  cliente que recibió el entregable. Este es el nivel que sostiene el perfil.

## Clasificación en tres capas

Cada paquete alimenta una o más capas del perfil, siempre con hechos:

- **Habilidades** — lo que la persona sabe hacer, comprobado con entregables
  confirmados.
- **Trayectoria** — cómo trabaja, solo en hechos observables: entregó en la
  fecha acordada, el cliente volvió a contratar, corrigió y reentregó,
  sostuvo entregas durante meses. Prohibido inferir paciencia, constancia o
  criterio desde conversaciones.
- **Confianza** — hechos comprobados: confirmaciones de clientes,
  antigüedad y consistencia de la evidencia. No es una insignia ni una
  puntuación de "persona confiable".

## Defensas contra evidencia fabricada

- **Confirmación del cliente:** fabricar un chat es fácil; fabricar un
  cliente identificable que confirme hechos concretos es fraude verificable.
- **Etiquetado honesto:** lo no confirmado se muestra como nivel 1 o 2, sin
  disfraz de verificación.
- **Consistencia en el tiempo:** evidencia acumulada durante meses, con
  clientes distintos, vale más que un lote creado de golpe.
- **Auditoría humana por muestreo:** revisión de paquetes nivel 3 para
  detectar confirmaciones de cortesía o colusión.

## Privacidad

- No se solicita el historial completo con ninguna plataforma de IA.
- Solo se procesa el proyecto que la persona aprueba mostrar, y puede
  retirar un paquete en cualquier momento.
- Los datos de terceros que aparezcan en un proyecto se redactan antes de
  compartir el paquete.

## Estado

Propuesta v0.2 (23 de diciembre de 2026), abierta a comentarios y cambios.
Sustituye a la v0.1 de diciembre de 2026.
