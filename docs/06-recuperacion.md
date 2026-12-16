# Plan de recuperación ante desastres

## Objetivo

Definir las actuaciones documentadas para recuperar los servicios y los datos después de un fallo.

## Actuación inicial

1. Identificar qué servicio está afectado.
2. Registrar la incidencia y la hora en que se detectó.
3. Comprobar el estado de los servicios y los registros.
4. Determinar si el problema afecta al servidor web, a la base de datos o al almacenamiento.

## Recuperación de la base de datos

1. Identificar la copia de seguridad válida más reciente.
2. Comprobar que el archivo está disponible y no presenta errores.
3. Preparar un entorno de recuperación autorizado.
4. Restaurar la base de datos siguiendo el procedimiento documentado.
5. Verificar que los datos restaurados son accesibles y coherentes.

## Recuperación del servidor web

1. Comprobar el estado de Apache y de los archivos de la aplicación.
2. Identificar los archivos de configuración o datos que sea necesario recuperar.
3. Restaurar los archivos desde una copia válida cuando corresponda.
4. Verificar el funcionamiento de la aplicación y su conexión con la base de datos.

## Verificación posterior

- Confirmar que los servicios afectados vuelven a estar disponibles.
- Comprobar el acceso autorizado a la web y a la base de datos.
- Revisar los registros.
- Documentar la causa, las actuaciones realizadas y el resultado.

## Prevención

Mantener copias de seguridad verificadas, conservar una copia independiente cuando sea posible y realizar pruebas periódicas de restauración.