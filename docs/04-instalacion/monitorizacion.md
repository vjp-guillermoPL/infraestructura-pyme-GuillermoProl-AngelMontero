# Monitorización del sistema

## 1. Objetivo

El objetivo de la monitorización es comprobar el estado del servidor Linux y detectar posibles problemas que puedan afectar al funcionamiento de la infraestructura LAMP de la PYME.

Se propone utilizar **Netdata**, una herramienta de monitorización que permite consultar información sobre el estado y el rendimiento del sistema.

## 2. Elementos que se deben monitorizar

Se comprobarán los siguientes elementos:

| Elemento | Aspectos que se deben comprobar |
| --- | --- |
| CPU | Uso del procesador y posibles sobrecargas. |
| Memoria RAM | Memoria utilizada y memoria disponible. |
| Disco | Espacio ocupado y espacio libre. |
| Servidor web Apache | Disponibilidad y funcionamiento del servicio. |
| Base de datos MySQL/MariaDB | Estado del servicio y disponibilidad de la base de datos. |
| Red | Actividad y posibles problemas de conectividad. |

## 3. Herramienta de monitorización

Se propone utilizar Netdata para consultar las métricas del servidor mediante un panel de monitorización.

La herramienta permitirá observar el consumo de recursos y detectar situaciones que requieran una revisión por parte del administrador.

La monitorización deberá realizarse de forma periódica para conocer el estado de la infraestructura.

## 4. Comprobaciones de los servicios

Además de consultar las métricas, se comprobará que los servicios principales estén funcionando correctamente.

En Ubuntu Server se pueden utilizar los siguientes comandos:

```bash
systemctl status apache2
systemctl status mysql
```

El primer comando permite consultar el estado de Apache y el segundo el de MySQL. Si se utiliza MariaDB, se deberá consultar el servicio correspondiente a esa instalación.

También se comprobará el espacio disponible en disco mediante:

```bash
df -h
```

Este comando muestra el espacio utilizado y disponible en los sistemas de archivos.

## 5. Actuación ante incidencias

Cuando se detecte una anomalía, se seguirán estos pasos:

1. Identificar el recurso o servicio que presenta el problema.
2. Comprobar el estado del servicio afectado.
3. Revisar los recursos disponibles del sistema.
4. Investigar la causa de la incidencia.
5. Aplicar la solución correspondiente y comprobar que el servicio vuelve a funcionar correctamente.

Las incidencias relevantes deberán quedar registradas para facilitar su seguimiento.

## 6. Seguridad

El acceso al panel de monitorización deberá estar restringido a las personas autorizadas.

No se expondrá el servicio de monitorización directamente a Internet sin las medidas de protección correspondientes. Se deberá controlar el acceso remoto y revisar los puertos utilizados por la herramienta.

## 7. Mantenimiento

Se revisará periódicamente el estado general del servidor, el consumo de recursos y la disponibilidad de Apache y MySQL/MariaDB.

La información obtenida servirá para detectar problemas antes de que afecten al servicio y para planificar las tareas de mantenimiento de la infraestructura.
