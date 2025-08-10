# MER

Es una forma de **representar la estructura lógica de una base de datos** usando un diagrama.
## Elementos básicos

- **Entidad**: algo del mundo real que queremos guardar en la base de datos (ej: `Alumno`, `Curso`).
 - Se dibuja como un **rectángulo**
- **Atributo**: Información que describe a la entidad (ej: `nombre`, `codigo`).
 - Se dibuja como un **óvalo**.
- **Clave primaria**: atributo que **identifica de forma única** a cada entidad.
 - Se **subrayan** en el diagrama.
- **Relación**: vínculo entre entidades (ej. `Matricula` entre `Alumno` y `Curso`).
 - Se dibuja como un **rombo**.
- **Cardinalidad**: indica cuántas entidades se pueden asociar entre sí.
 - Ejemplo: Un alumno puede matrícularse en muchos cursos. 1:N (1 a Muchos).