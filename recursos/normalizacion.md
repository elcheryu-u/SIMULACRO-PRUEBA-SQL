# Normalización 1FN -> 3FN

La **normalización** es el proceso de organizar los datos en una base de datos para:
- Reducir **redundancia** (datos repetidos innecesariamente).
- Mejorar la **integridad** y **consistencia**.
- Facilitar el **mantenimiento** y la **consulta**.

## 1ra Forma Normal (1FN)

**Regla principal:**
- Cada celda debe contener un solo valor (no listas ni grupos repetidos).
- Todas las filas deben ser únicas.
- Cada columna debe tener un tipo de dato único y atómico.

**Ejemplo NO normalizado**
| ID_Cliente | Nombre | Teléfono       | Productos                 |
| ---------- | ------ | -------------- | ------------------------- |
| 1          | Juan   | 320111, 310222 | Lápiz, Borrador           |
| 2          | Ana    | 300333         | Cuadernom Lápiz, Marcador |

Aquí, "Teléfonos" y "Productos" tienen **valores múltiples** en una celda.

**Ya normalizado en 1FN**

| ID_Cliente | Nombre | Teléfono | Producto |
| ---------- | ------ | -------- | -------- | 
| 1          | Juan   | 320111   | Lápiz    |
| 1          | Juan   | 310222   | Borrador |
| 2          | Ana    | 300333   | Cuaderno |
| 2          | Ana    | 300333   | Lápiz    |
| 2          | Ana    | 300333   | Marcador |