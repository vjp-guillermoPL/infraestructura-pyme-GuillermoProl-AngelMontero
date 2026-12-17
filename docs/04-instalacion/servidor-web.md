# Instalación del servidor web

## Objetivo

Documentar la instalación y configuración del servidor web Apache con PHP en Ubuntu Server 22.04.

## Requisitos previos

- Servidor Ubuntu Server 22.04 actualizado.
- Acceso administrativo mediante una cuenta autorizada.
- Conectividad de red.
- Acceso a los repositorios de paquetes.

## Instalación

Actualizar los paquetes del sistema:

```bash
sudo apt update
sudo apt upgrade
```

Instalar Apache y PHP:

```bash
sudo apt install apache2 php libapache2-mod-php
```

Comprobar el estado del servicio:

```bash
sudo systemctl status apache2
```

## Comprobaciones

- Verificar que Apache está activo.
- Comprobar el acceso a la página de prueba desde un equipo autorizado.
- Revisar los registros de Apache si aparece algún error.

## Seguridad y mantenimiento

Mantener el sistema actualizado, limitar los puertos expuestos mediante UFW y revisar periódicamente los registros del servidor.

La configuración del balanceador HAProxy se documentará en este archivo durante la sesión 4.

## Configuración del balanceador HAProxy

### Objetivo

HAProxy se situará delante de los servidores Apache para distribuir las peticiones web entre los servidores configurados.

### Funcionamiento previsto

1. El cliente envía una petición al balanceador.
2. HAProxy recibe la petición.
3. El balanceador la dirige a uno de los servidores Apache disponibles.
4. Apache procesa la petición y accede a la base de datos cuando es necesario.
5. La respuesta vuelve al cliente a través del balanceador.

### Configuración que debe documentarse

- Dirección y puerto de escucha del balanceador.
- Direcciones de los servidores Apache.
- Puertos utilizados por los servidores web.
- Comprobaciones de disponibilidad de los servidores.
- Reglas de firewall necesarias para permitir las comunicaciones.

La configuración definitiva dependerá de las direcciones y los puertos que se definan en el diseño. Este documento describe el procedimiento previsto, no una instalación ejecutada.