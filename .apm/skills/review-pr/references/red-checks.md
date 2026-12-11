# Checks en rojo

Parte de la skill `review-pr`. Léela solo cuando `status` dice `Checks: rojo` (paso 2 del flujo).

#### Checks en rojo

1. Lanza `log N ID` por cada check en rojo que tenga `id`. Si el log no se puede leer, usa su dirección.
2. Escribe la explicación en un fichero temporal, fuera del repositorio. Por cada check: qué falló, en qué fichero y línea si el log lo dice, y cómo repararlo, en lenguaje llano. Lo que sea una suposición, dilo. Copia del log solo las líneas necesarias.
3. Da la explicación en el chat y pregunta si la persona quiere rechazar la pull request. No publiques nada sin ese sí: lanzar la revisión no lo autoriza.
4. Con el sí, lanza `reject N --sha COMMIT FICHERO` con el commit de `status`. El script vuelve a leer los checks antes de publicar y añade el encabezado, el commit y la lista de checks. En la pull request de otra persona pide cambios; en la propia deja el comentario y la pasa a draft. Un commit ya rechazado no se rechaza otra vez.
5. Di qué se publicó y para. Sin el sí, para sin publicar. Si la pull request es propia y se rechazó, di que la saque de draft cuando lo arregle.
