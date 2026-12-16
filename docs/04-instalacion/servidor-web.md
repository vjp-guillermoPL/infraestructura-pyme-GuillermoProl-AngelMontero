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
