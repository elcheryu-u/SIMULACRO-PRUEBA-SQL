# Simulacro 2 - Clínica Salud Integral S.R.L.

## Caso de uso

**Empresa:** *Clínica Salud Integral S.R.L.*  
**Actividad:** Prestación de servicios médicos y citas a pacientes en múltiples ciudades de Perú.

**Descripción del caso:**
El archivo agrupa registros de citas, pero está todo revuelto en una sola hoja. Se duplican datos de pacientes, médicos y tratamientos. Hay varios procedimientos por cita en celdas combinadas. Sin claves primarias ni diseño relacional. Fue armado por una secretaria con experiencia básica en hojas de cálculo.

Para acceder al sistema, se deberá crear una entidad "users" donde se almacenarán las credenciales del usuario: correo electrónico, nombres, apellidos y contraseña.

---

## Contenido de la hoja Citas

| Paciente         | Centro Médico         | Teléfono      | Tratamiento(s)                                       | Duración (min) | Médico         | Fecha Cita   | Costo   |
|------------------|-----------------------|---------------|------------------------------------------------------|----------------|----------------|--------------|---------|
| José Ramirez     | Clínica Central       | 5112345678    | Consulta General, Examen Sangre                      | 30, 45        | Dr. Elena Torres | 2025-05-05   | 12000   |
| Sofia Mendoza    | Hospital del Norte    | 5123456789    | Vacunación, Radiografía, Consulta General           | 15, 20, 30    | Dr. Marco Ruiz | 2025-05-07   | 18500   |

---

_**La tabla es una vista previa, el archivo completo esta en: [citas_desorganizadas.xlsx](./citas_desorganizadas.xlsx)**_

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

## Notas
Simulación educativa. Asegura cumplimiento de normativas de datos sensibles en usos reales.