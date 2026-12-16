# Instalación del servidor de base de datos

## Objetivo

Documentar la instalación y configuración de MySQL o MariaDB para dar servicio a la web y al sistema de gestión interna de la PYME.

## Requisitos previos

- Ubuntu Server 22.04 actualizado.
- Acceso administrativo al servidor.
- Definición de las bases de datos y de los usuarios que las utilizarán.

## Instalación

Actualizar la lista de paquetes:

```bash
sudo apt update
```

Instalar el servidor de base de datos elegido:

```bash
sudo apt install mysql-server
```

Comprobar su estado:

```bash
sudo systemctl status mysql
```

## Organización de los datos

Se utilizarán dos bases de datos independientes:

- Una base de datos para la aplicación web.
- Otra base de datos para la gestión interna.

Cada aplicación tendrá un usuario con los permisos mínimos necesarios. No se utilizará la cuenta administrativa para las conexiones habituales de las aplicaciones.

## Seguridad y copias de seguridad

El acceso al servicio de base de datos estará restringido a los equipos que lo necesiten. Se evitará exponer el puerto de MySQL directamente a Internet.

Las copias se documentan en [la política de copias de seguridad](backups.md).

## Comprobaciones

- Verificar que el servicio está activo.
- Comprobar el acceso autorizado a cada base de datos.
- Revisar los registros si se producen errores.
