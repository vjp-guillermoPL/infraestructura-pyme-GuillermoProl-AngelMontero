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

## Mantenimiento de HAProxy

### Comprobaciones periódicas

- Comprobar que el servicio HAProxy está activo.
- Revisar los registros del balanceador.
- Verificar que los servidores Apache configurados están disponibles.
- Comprobar que las peticiones llegan a los servidores web.
- Revisar las alertas de monitorización relacionadas con el servicio.

### Ante una incidencia

1. Comprobar el estado del servicio HAProxy.
2. Revisar sus registros.
3. Verificar la conectividad con los servidores Apache.
4. Identificar si el problema afecta al balanceador o a uno de los servidores web.
5. Documentar la incidencia y la solución aplicada.

Los cambios en la configuración deberán revisarse antes de aplicarse y se comprobará el funcionamiento de los servicios después de cada modificación.