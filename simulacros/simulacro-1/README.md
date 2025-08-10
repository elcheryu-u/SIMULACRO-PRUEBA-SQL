# Simulacro 1 - Librería del Saber Ltda.

## Caso de uso

**Empresa:** *Librería del Saber Ltda.*  
**Actividad:** Venta de libros educativos y material de lectura a bibliotecas y estudiantes en varias regiones de México.

**Descripción del caso:**
El archivo contiene datos de pedidos, pero todo está desorganizado en una única hoja. Hay repeticiones en información de proveedores, clientes y libros. Algunos pedidos incluyen múltiples items en la misma celda. No existe estructura relacional ni claves únicas. Fue elaborado por un asistente administrativo con habilidades limitadas en Excel.

Para acceder al sistema, se deberá crear una entidad "users" donde se almacenarán las credenciales del usuario: correo electrónico, nombres, apellidos y contraseña.

---

## Contenido de la hoja Pedidos

| Cliente          | Institución            | Contacto      | Libro(s)                                             | Cantidad      | Proveedor      | Fecha Pedido | Monto   |
|------------------|------------------------|---------------|------------------------------------------------------|---------------|----------------|--------------|---------|
| María González   | Biblioteca Nacional    | 5551234567    | Matemáticas Básicas, Historia Mundial                | 3, 2          | Editorial Alfa | 2025-04-10   | 18500   |
| Carlos Rivera    | Universidad del Este   | 5567890123    | Física Avanzada, Química Orgánica, Biología          | 1, 1, 2       | Libros Beta    | 2025-04-12   | 22000   |

---

_**La tabla es una vista previa, el archivo completo esta en: [pedidos_desorganizados.xlsx](./pedidos_desorganizados.xlsx)**_

## Pasos para la solución

Pasos para normalizar y construir la solución completa

1. **Crear el modelo entidad-relación (MER).**
2. **Separar la información del Excel en múltiples archivos CSV normalizados.**
3. **Crear el script SQL para generar la base de datos relacional.**
4. **Insertar los datos desde los archivos CSV a la base de datos.**
5. **Desarrollar el frontend para visualizar la información.**
6. **Desarrollar el backend con API REST (Solo Lectura para cada entidad).**
7. **Conectar el frontend con el backend usando las APIs.**
8. **Realizar pruebas de flujo completo (listar).**
9. **Documentar el proyecto (estructura, uso, dependencias).**

## Estructura del proyecto

1. `Frontend/`
    - HTML puro para las vistas.
    - CSS para estilos (puede usarse Bootstrap o Tailwind si se desea).
    - JavaScript para manipulación del DOM y consumo de la API.
2. `Backend/`
    - Node.js
    - Express
    - Librerías como dotenv, cors, pg o mysql2, body-parser
3. `Data/` o `sql/`
    - DDL (Archivo SQL con la definición de las tablas del modelo entidad-relación. Aquí un ejemplo básico)

## Archivo Excel Simulado
El contenido anterior representa la hoja principal del archivo Excel desorganizado. Puedes copiar la tabla a un archivo Excel nombrado "pedidos_desorganizados.xlsx" para simularlo.

## Notas
Proyecto para fines educativos. No usar en producción sin seguridad adicional.