# Copias de seguridad

## 1. Objetivo

El objetivo de las copias de seguridad es proteger los datos de la PYME y permitir su recuperación en caso de pérdida de información, errores o incidencias en el servidor.

Se establecerá una estrategia de copias de seguridad automáticas para las bases de datos MySQL/MariaDB y para los archivos que deban conservarse.

## 2. Datos que se deben proteger

Se incluirán los siguientes elementos:

- La base de datos utilizada por la página web.
- La base de datos utilizada por el sistema de gestión interna.
- Los archivos importantes de la aplicación y su configuración.

Las copias deberán almacenarse de forma organizada para facilitar su identificación y recuperación.

## 3. Herramientas utilizadas

Se utilizarán las siguientes herramientas:

| Herramienta | Función |
| --- | --- |
| `mysqldump` | Generar copias lógicas de las bases de datos MySQL/MariaDB. |
| `rsync` | Copiar y sincronizar archivos con el destino de las copias de seguridad. |
| `cron` | Programar la ejecución automática de las tareas de copia. |

## 4. Copias de seguridad de las bases de datos

Se generará una copia independiente de cada base de datos. Para ello, se utilizará `mysqldump`.

Ejemplo para la base de datos de la web:

```bash
mysqldump -u usuario -p base_datos_web > copia_web.sql
```

Ejemplo para la base de datos de gestión interna:

```bash
mysqldump -u usuario -p base_datos_gestion > copia_gestion.sql
```

En ambos casos, se deberá sustituir el nombre de usuario y el nombre de la base de datos por los valores reales de la instalación.

La opción `-p` permite introducir la contraseña de forma interactiva. Para la ejecución automática se configurará un método de autenticación seguro, evitando guardar contraseñas directamente en los scripts.

Los archivos generados deberán guardarse en un directorio destinado a las copias de seguridad.

## 5. Copia de archivos con rsync

Se utilizará `rsync` para copiar los archivos importantes al destino de las copias de seguridad.

Ejemplo de uso:

```bash
rsync -av /var/www/html/ /ruta/backups/archivos-web/
```

En este ejemplo se copian los archivos de la aplicación web al directorio de destino. La ruta de destino deberá adaptarse a la ubicación elegida para almacenar las copias.

Se comprobará que los archivos se hayan copiado correctamente.

## 6. Automatización de las copias

Las copias se programarán mediante `cron` para evitar depender de la ejecución manual.

Se propone realizar copias diarias de las bases de datos y de los archivos importantes, ajustando la frecuencia a las necesidades de la empresa.

La programación deberá contemplar:

- La generación de las copias de las dos bases de datos.
- La copia de los archivos necesarios.
- La organización de los archivos por fecha.
- La comprobación de posibles errores durante la ejecución.

La tarea automática se configurará después de verificar manualmente que los procedimientos de copia funcionan correctamente.

## 7. Rotación de las copias

Para evitar que las copias de seguridad ocupen todo el espacio disponible, se establecerá una política de rotación.

Se propone conservar las copias diarias de los últimos siete días. Las copias que superen el periodo establecido se eliminarán de forma controlada, siempre que se compruebe que existen otras copias válidas y que se mantiene la política de conservación acordada.

La rotación deberá ejecutarse de forma automática y no deberá eliminar las copias que todavía sean necesarias.

### Comprobación de las copias de seguridad

Antes de considerar válida una copia de seguridad, se comprobará que el archivo se ha generado correctamente, que no está vacío y que tiene permisos adecuados. También se revisarán los registros de ejecución para detectar errores.

De forma periódica, se realizará una prueba de restauración en un entorno de prueba para comprobar que la copia permite recuperar los datos.

### Almacenamiento y rotación

Las copias de seguridad se conservarán durante los últimos siete días. Antes de eliminar las copias más antiguas, se comprobará que las copias recientes se han generado correctamente.

Siempre que sea posible, se mantendrá una copia adicional en un dispositivo o servidor independiente del servidor principal. Así, un fallo del servidor principal no afectará simultáneamente a los datos originales y a todas sus copias.

## 8. Almacenamiento y seguridad

Las copias se almacenarán en una ubicación diferenciada de los datos originales. Siempre que sea posible, se utilizará un destino independiente del servidor principal para reducir el riesgo de perder simultáneamente los datos originales y sus copias.

El acceso a los archivos estará restringido a los usuarios autorizados.

También se deberá comprobar que las copias no estén dañadas y que los datos almacenados puedan recuperarse.

## 9. Verificación de las copias

Una copia de seguridad no se considerará válida únicamente por haberse generado el archivo.

Se realizarán comprobaciones periódicas para verificar que:

1. Los archivos de copia existen.
2. Su tamaño es coherente con los datos que se han copiado.
3. Las tareas automáticas se ejecutan sin errores.
4. Las bases de datos pueden restaurarse a partir de sus copias.
5. Los archivos importantes pueden recuperarse.

Se documentarán los resultados de estas comprobaciones.

## 10. Recuperación de los datos

En caso de pérdida de información, se seleccionará una copia válida y adecuada a la fecha de recuperación necesaria.

La restauración se realizará siguiendo el procedimiento documentado en el plan de recuperación del proyecto.

Después de recuperar los datos, se comprobará que las bases de datos y los archivos estén disponibles y que los servicios afectados funcionen correctamente.

## 11. Mantenimiento de la política de copias

La política de copias de seguridad se revisará periódicamente para comprobar que sigue siendo adecuada a las necesidades de la PYME.

Cualquier modificación de la frecuencia, el periodo de conservación o la ubicación de las copias deberá quedar documentada.
