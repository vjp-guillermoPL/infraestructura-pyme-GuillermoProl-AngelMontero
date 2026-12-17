# Diseño de la infraestructura

## 1. Objetivo

El objetivo de este documento es definir el diseño lógico de la infraestructura LAMP que utilizará la PYME, identificando sus componentes principales y las relaciones entre ellos.

La infraestructura se diseñará teniendo en cuenta la disponibilidad de los servicios, la seguridad, la monitorización y la protección de los datos.

## 2. Arquitectura propuesta

La solución utilizará un servidor Linux con Apache y PHP para ofrecer la página web. MySQL/MariaDB proporcionará el almacenamiento de datos para la web y el sistema de gestión interna.

La administración remota se realizará mediante SSH y el acceso a los servicios estará controlado mediante UFW.

## 3. Diagrama de red

```mermaid

flowchart TD
    Internet[Internet]
    HAProxy[HAProxy - Balanceador]
    Apache1[Servidor Apache 1]
    Apache2[Servidor Apache 2]
    DB[MySQL/MariaDB]
    Monitor[Netdata]
    Backup[Destino independiente de copias]

    Internet --> HAProxy
    HAProxy --> Apache1
    HAProxy --> Apache2
    Apache1 --> DB
    Apache2 --> DB
    Monitor -. Acceso restringido .-> DB
    DB --> Backup
```

### Acceso a la monitorización y almacenamiento de copias

El acceso a Netdata estará restringido a los administradores autorizados. No se expondrá el panel de monitorización públicamente sin las medidas de control de acceso correspondientes.

Las copias de seguridad se almacenarán, siempre que sea posible, en un destino independiente del servidor principal para reducir el riesgo de perder simultáneamente los datos originales y sus copias.

El diagrama representa los principales componentes de la infraestructura y las conexiones previstas. El acceso de los usuarios se realizará a través del servidor web, mientras que los administradores dispondrán de acceso remoto controlado.

La monitorización permitirá consultar el estado del sistema y las copias de seguridad protegerán los datos y archivos importantes.

## 4. Componentes de la infraestructura

| Componente | Tecnología | Función |
| --- | --- | --- |
| Sistema operativo | Ubuntu Server 22.04 | Servidor base de la infraestructura. |
| HAProxy | Balanceador de carga | Recibe las peticiones web y las distribuye entre los servidores Apache |
| Servidor web | Apache | Recibir y atender las peticiones web. |
| Procesamiento web | PHP | Ejecutar el código de la aplicación. |
| Base de datos | MySQL/MariaDB | Almacenar la información de las aplicaciones. |
| Acceso remoto | SSH | Administrar el servidor de forma remota. |
| Firewall | UFW | Controlar las conexiones de entrada. |
| Monitorización | Netdata | Consultar métricas del servidor. |
| Copias de seguridad | mysqldump y rsync | Proteger bases de datos y archivos. |

## 5. Diseño de las bases de datos

Se utilizarán dos bases de datos independientes para separar la información de la página web y la del sistema de gestión interna.

| Base de datos | Uso |
| --- | --- |
| base_datos_web | Almacenar los datos necesarios para la página web. |
| base_datos_gestion | Almacenar la información del sistema de gestión interna. |

La separación permitirá organizar la información según su finalidad y gestionar los permisos de acceso correspondientes.

## 6. Seguridad de la infraestructura

Se aplicarán las siguientes medidas:

- Utilizar SSH para la administración remota.
- Configurar UFW para controlar el tráfico permitido.
- Permitir únicamente los puertos necesarios para los servicios.
- Restringir las conexiones a las bases de datos.
- Proteger el acceso a la monitorización.
- Mantener copias de seguridad de los datos importantes.

Los servicios que no sean necesarios no deberán quedar expuestos a la red.

## 7. Tabla de versiones de referencia

Las siguientes versiones sirven como referencia inicial para documentar el diseño. Deberán verificarse antes de realizar la implantación real.

| Componente | Versión de referencia | Función |
| --- | --- | --- |
| Ubuntu Server | 22.04 | Sistema operativo del servidor. |
| Apache | 2.4.60 | Servidor web. |
| Certbot | 2.9 | SSL/TLS automático |
| MySQL | 8.0 | Base de datos. |
| PHP | Por determinar | Procesamiento de la aplicación web. |
| Netdata | Por determinar | Monitorización del sistema. |

## 8. Consideraciones de diseño

La infraestructura deberá permitir que los usuarios accedan a la página web sin disponer de acceso directo a la administración del servidor o a las bases de datos.

También se deberá garantizar que las copias de seguridad puedan almacenarse y recuperarse de forma controlada. La monitorización facilitará la detección de problemas relacionados con los recursos y los servicios.

La configuración definitiva de los componentes se detallará en los documentos específicos de instalación y seguridad.

## 9. Conclusión

El diseño propuesto organiza los componentes necesarios para ofrecer los servicios web y de gestión interna de la PYME. La combinación de Linux, Apache, PHP y MySQL/MariaDB proporciona la base de la infraestructura, mientras que SSH, UFW, Netdata y los mecanismos de copia de seguridad contribuyen a su administración, supervisión y protección.
