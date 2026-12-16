# Acceso remoto seguro y firewall

## Acceso mediante SSH

La administración remota se realizará mediante SSH y únicamente con cuentas autorizadas. Se evitará permitir el acceso administrativo a usuarios que no lo necesiten.

## Reglas UFW

La política de firewall debe limitar las conexiones entrantes a los servicios necesarios.

- Permitir SSH solo desde la red de administración autorizada.
- Permitir tráfico web por los puertos 80 y 443.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Permitir SSH desde la red de administración autorizada:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
```

Permitir el tráfico web:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Activar y comprobar el firewall:

```bash
sudo ufw enable
sudo ufw status verbose
```

## Comprobaciones y seguridad

- Comprobar que la administración SSH solo es accesible desde la red autorizada.
- Comprobar que los puertos web necesarios están permitidos.
- Revisar las reglas antes de activar el firewall para evitar perder el acceso administrativo.

La red `192.168.1.0/24` es un ejemplo: debe sustituirse por la red de administración real del escenario antes de aplicar esta configuración.
