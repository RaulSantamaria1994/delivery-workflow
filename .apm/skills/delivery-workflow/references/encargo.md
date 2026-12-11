# Patrón del encargo

Lee esta referencia solo si necesitas parsear el bloque fijo del encargo o correlacionarlo con los comentarios de la issue. El bloque y sus claves están en «Formato del encargo» de `SKILL.md`.

Patrón de parseo (una línea por clave, anclas de inicio de línea):

```text
^Issue:\s+([1-9][0-9]*)\s*$
^Huella:\s+([0-9a-f]+)\s*$
^Ronda:\s+(0|[1-9]|cierre)\s*$
^Task:\s+((?:TASK-[0-9]{2}(?:\s+TASK-[0-9]{2})*)|-)\s*$
```

Correlación con los comentarios de la issue: `Ronda: N` (1–9) casa con `<!-- Ronda N -->`; `Ronda: cierre` casa con `<!-- Cierre -->`. Los reportes de los agentes (`<!-- Reporte <agente> -->`) no cuentan como comentarios de ronda. La telemetría lo parsea en `scripts/telemetry/assignment.mjs` (`setup-langfuse`).
