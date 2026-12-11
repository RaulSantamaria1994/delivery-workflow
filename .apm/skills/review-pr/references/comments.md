# Dónde va cada comentario

Parte de la skill `review-pr`. Léela antes de publicar una advertencia o los puntos (pasos 6 y 7 del flujo).

#### Dónde va cada comentario

- **Ligado a una línea**: un punto o una advertencia que habla de un fragmento concreto va como comentario en esa línea del commit revisado, con `review`. Usa el `fichero:línea` del punto: la línea del fichero nuevo, y que esté dentro del diff.
- **General**: lo que no depende de una línea (el resumen, un problema de diseño, un fichero que falta) va en el campo `body` de `review` o, sin comentarios en líneas, con `comment`.
- **Un solo envío**: reúne todos los comentarios en un fichero temporal, fuera del repositorio: `{"body": "resumen opcional", "comments": [{"path": "src/a.js", "line": 12, "body": "qué falla y cómo se arregla"}]}`. El script añade el encabezado a cada texto.
- **Pedir cambios**: los agentes nunca piden cambios por su cuenta. Solo si la persona lo pide, añade `--request-changes` a `review` con los puntos, en la pull request de otra persona. En GitLab cada comentario de línea es un hilo sin resolver, que ya cuenta como cambio pedido.
