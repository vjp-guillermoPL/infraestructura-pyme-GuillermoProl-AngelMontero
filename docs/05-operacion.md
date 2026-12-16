# Guía de operación y mantenimiento

## Objetivo

Establecer las tareas periódicas para mantener la infraestructura de la PYME en buen estado.

## Tareas diarias

- Comprobar que Apache y el servicio de base de datos están activos.
- Revisar el panel de Netdata y detectar valores anómalos de CPU, memoria, disco o red.
- Comprobar que las copias de seguridad programadas han terminado correctamente.
- Revisar los registros si se detectan errores.

## Tareas semanales

- Revisar el espacio libre del disco.
- Comprobar la disponibilidad de los servicios web y de base de datos.
- Revisar los resultados de las copias de seguridad.
- Comprobar que la rotación de copias se está realizando correctamente.

## Tareas mensuales

- Revisar las actualizaciones disponibles.
- Comprobar los usuarios y permisos.
- Realizar una prueba de restauración en un entorno de prueba.
- Revisar las reglas de firewall y el acceso administrativo.

## Registro de incidencias

Cada incidencia deberá registrar la fecha, el servicio afectado, los síntomas observados, las comprobaciones realizadas y la solución aplicada.

## Mantenimiento del balanceador

La revisión de HAProxy se añadirá durante la sesión 4, incluyendo la comprobación de su servicio y de la disponibilidad de los servidores web configurados.