# Análisis de requisitos

## 1. Introducción

El objetivo de este documento es identificar las necesidades de la PYME y establecer los requisitos de la infraestructura tecnológica que se va a diseñar.

El proyecto consiste en planificar y documentar una infraestructura LAMP que permita ofrecer una página web y disponer de un sistema de gestión interna. No se realizará la instalación real, sino que se documentará el proceso para facilitar su futura implantación.

## 2. Necesidades del cliente

La empresa necesita una infraestructura que permita:

- Disponer de un servidor web para alojar su página web.
- Utilizar una base de datos para almacenar la información de la web.
- Disponer de otra base de datos para el sistema de gestión interna.
- Administrar el servidor de forma remota y segura.
- Controlar el acceso a los servicios mediante un firewall.
- Supervisar el estado y el rendimiento del servidor.
- Realizar copias de seguridad automáticas.
- Recuperar los datos en caso de pérdida de información o incidencia.

## 3. Requisitos funcionales

| Identificador | Requisito | Descripción |
|---|---|---|
| RF01 | Servidor web | Alojar la página web mediante Apache y PHP. |
| RF02 | Base de datos web | Almacenar los datos necesarios para el funcionamiento de la página web. |
| RF03 | Base de datos interna | Almacenar la información del sistema de gestión de la empresa. |
| RF04 | Administración remota | Permitir la administración del servidor mediante SSH. |
| RF05 | Firewall | Controlar las conexiones permitidas al servidor mediante UFW. |
| RF06 | Monitorización | Comprobar el estado y el rendimiento del sistema. |
| RF07 | Copias de seguridad | Generar copias de seguridad automáticas de los datos importantes. |
| RF08 | Recuperación | Disponer de procedimientos documentados para recuperar la información. |

## 4. Requisitos técnicos

La infraestructura deberá utilizar los siguientes componentes:

| Componente | Tecnología propuesta | Función |
|---|---|---|
| Sistema operativo | Ubuntu Server 22.04 | Proporcionar el entorno del servidor. |
| Servidor web | Apache | Atender las peticiones HTTP y HTTPS. |
| Lenguaje del servidor | PHP | Procesar la lógica de la aplicación web. |
| Base de datos | MySQL/MariaDB | Almacenar los datos de las aplicaciones. |
| Acceso remoto | SSH | Administrar el servidor de forma remota. |
| Firewall | UFW | Controlar el tráfico de red. |
| Monitorización | Netdata | Consultar el estado y el rendimiento del sistema. |
| Copias de seguridad | mysqldump y rsync | Copiar bases de datos y archivos importantes. |

## 5. Requisitos de seguridad

La infraestructura deberá cumplir las siguientes condiciones:

- Restringir el acceso administrativo al servidor.
- Utilizar SSH para la administración remota segura.
- Configurar UFW para permitir únicamente el tráfico necesario.
- Restringir el acceso a las bases de datos a los usuarios y servicios autorizados.
- Proteger las copias de seguridad frente a accesos no autorizados.
- Controlar el acceso a las herramientas de monitorización.

## 6. Requisitos de mantenimiento

La solución deberá permitir realizar las siguientes tareas:

- Comprobar el estado de los servicios principales.
- Revisar el espacio disponible y el consumo de recursos.
- Detectar posibles incidencias.
- Verificar la correcta realización de las copias de seguridad.
- Comprobar periódicamente que los datos pueden recuperarse.
- Documentar las tareas de mantenimiento y recuperación.

## 7. Alcance del proyecto

El alcance incluye el análisis de requisitos, el diseño de la infraestructura, la planificación de las tareas y la documentación de la instalación, seguridad, monitorización, copias de seguridad y recuperación.

La instalación real de los servicios no forma parte del trabajo. El resultado será un conjunto de documentos Markdown que describan cómo desplegar y mantener la infraestructura propuesta.

## 8. Conclusión

La infraestructura propuesta deberá proporcionar a la PYME un entorno adecuado para alojar su página web y su sistema de gestión interna, con acceso remoto seguro, supervisión del sistema y procedimientos de copia de seguridad y recuperación documentados.