# Cómo se presenta cada problema

Parte de la skill `review-pr`. Léela en el paso 5 del flujo, al enseñar el primer problema. El resumen (la tabla) está en `SKILL.md`.

Cada problema, con estos apartados y en este orden:

```markdown
## Problema N de TOTAL: el fallo en pocas palabras

**El problema**
Qué falla, en una o dos frases.

**Un ejemplo**
1. Los pasos concretos con los que ocurre.

| Qué hace hoy | Qué debería hacer |
| --- | --- |
| El resultado actual | El resultado esperado |

**Por qué ocurre**
La causa. Ficheros afectados y `fichero:línea` del commit revisado.

**Cómo se arregla**
La explicación y, si ayuda, un ejemplo corto de código: hoy y propuesta.

**Qué falta comprobar**
Solo si algo del problema es una suposición o no se ha reproducido.

**¿Qué hacemos?** Cambiarlo, dejarlo o explicarlo de otra manera. Di cuál recomiendas.
```

- **Lenguaje:** Sin jerga. Si un término técnico hace falta, explícalo la primera vez.
- **Concreto:** El resumen y el título dicen lo que le pasa a quien usa el código, no el nombre de una función.
- **Corto:** Una idea por frase y solo el código necesario para entender el arreglo.
- **Solo lo que falla:** No listes lo que está bien ni comentes estilo que no afecta a la claridad.
