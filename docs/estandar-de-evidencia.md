# Estándar abierto de evidencia AvalIA — v0.1 (propuesta)

Este documento propone un formato común para describir evidencia profesional
extraída del trabajo realizado junto a una inteligencia artificial. Es abierto
para que cualquier plataforma o IA pueda emitirlo y cualquier empleador pueda
auditarlo con la misma regla.

## Principios

1. **Evidencia, no declaraciones.** Toda afirmación sobre una persona debe
   rastrearse hasta un paquete de evidencia.
2. **Procedencia verificable, no medición objetiva.** El estándar certifica de
   dónde salió la evidencia; el juicio sobre la competencia es de quien contrata.
3. **Consentimiento granular.** La persona decide qué paquetes se comparten y
   con quién. El historial crudo nunca se comparte.
4. **Sin etiquetas psicológicas.** Se describe conducta observada, nunca rasgos
   de personalidad ni diagnósticos.

## Paquete de evidencia

Unidad mínima del estándar. Cada paquete describe un trabajo concreto:

| Campo | Descripción |
|---|---|
| `entregable` | Qué se produjo (documento, herramienta, análisis, servicio). |
| `fecha` | Cuándo se realizó. |
| `rol_de_la_persona` | Qué dirigió, decidió o corrigió la persona. |
| `resultado` | Qué pasó con el entregable (se usó, se probó, se corrigió). |
| `fuente` | Plataforma de IA y referencia al historial de origen. |
| `nivel_de_confianza` | 1, 2 o 3, según la escala siguiente. |
| `atestacion` | Confirmación opcional de un cliente, compañero o empleador. |

## Niveles de confianza

- **Nivel 1 — Autodeclarado.** La persona afirma algo sin paquete que lo respalde.
  Se muestra como señal débil, nunca como hecho.
- **Nivel 2 — Extraído por IA.** Paquete generado desde el historial de trabajo
  con permiso de la persona. Muestra conducta y resultados observables.
- **Nivel 3 — Verificado por tercero.** Paquete con atestación de un cliente,
  compañero o empleador que vio el trabajo o su resultado.

## Clasificación en tres capas

Cada paquete alimenta una o más capas del perfil:

- **Habilidades** — lo que la persona sabe hacer.
- **Aptitudes** — cómo trabaja (paciencia, constancia, criterio), inferidas de
  conducta repetida en varios paquetes, nunca de uno solo.
- **Confianza** — antigüedad y consistencia del historial, atestaciones y
  trayectoria verificable.

## Defensas contra evidencia fabricada

- Un historial honesto tiene tropiezos: errores, correcciones y pausas. La
  perfección sostenida es señal de fabricación.
- La antigüedad pesa: evidencia acumulada durante meses vale más que un lote
  creado de golpe.
- Auditoría humana por muestreo para calibrar la extracción automática.

## Estado

Propuesta inicial (v0.1, diciembre de 2026), abierta a comentarios y cambios.
