# Docker-Cloudflare-DDNS

Cloudflare DDNS autoalojado: actualiza registros DNS en Cloudflare cuando cambia tu IP pública usando Docker Compose.

## ¿Qué es Cloudflare DDNS?

Cloudflare DDNS (Dynamic DNS) es un contenedor lightweight que mantiene actualizados los registros DNS de tu dominio en Cloudflare con tu dirección IP pública actual. Es ideal para accesos remotos a servicios caseros (NAS, Plex, cámaras, servidores de juegos, etc.) cuando tu ISP asigna una IP dinámica.

Utiliza la imagen oficial `favonia/cloudflare-ddns` y se ejecuta como un servicio independiente que verifica periódicamente tu IP pública y actualiza los registros A y/o AAAA especificados en Cloudflare mediante su API.

Ventaja principal: Automatiza la asociación de un dominio estable (ej: `mihogar.com`) con tu IP cambiante, sin necesidad de intervenir manualmente.

## Características principales

### Actualización Automática de DNS
Detecta cambios en tu IP pública (IPv4 e IPv6) y actualiza los registros DNS correspondientes en Cloudflare.

### Soporte Dual Stack
Gestiona tanto registros A (IPv4) como AAAA (IPv6) simultáneamente.

### Proveedores de IP Personalizables
Configura cómo se detecta tu IP pública (por defecto usa servicios como `ipify`, pero puedes usar métodos personalizados o la interfaz de red del host).

### Modo Proxy (Nube Naranja)
Opcionalmente puede marcar los registros como "proxied" (pasando por el WAF y CDN de Cloudflare) o solo DNS.

### Configuración Flexible vía Variables de Entorno
Todos los parámetros (token, dominios, intervalos, proxies, etc.) se ajustan mediante variables de entorno, facilitando su uso en Docker Compose o orquestadores.

### Bajo Consumo de Recursos
Imagen extremadamente ligera: típicamente 3-5 MB de RAM y ~10 MB de disco.

### Seguridad
Utiliza tokens API de Cloudflare con alcance limitado (solo `DNS:Edit`) en lugar de la clave global, siguiendo el principio de mínimo privilegio.

## Requisitos del sistema

- Docker instalado (Docker Engine 20.10+ recomendado)
- Aproximadamente 64 MB de RAM disponibles (el contenedor suele usar 3-5 MB en ejecución)
- ~10 MB de espacio en disco
- Una cuenta en Cloudflare con al menos un dominio activo
- Un Token API de Cloudflare con permiso **DNS:Edit** (para la zona específica)
- Conexión a Internet (para detectar la IP pública y comunicarse con la API de Cloudflare)

> **Importante**: Debes usar un **Token API** de Cloudflare, no la clave API global. Los tokens permiten restringir permisos a acciones específicas y zonas determinadas, lo cual es mucho más seguro.

## Instalación y configuración

### Paso 1: Crear API Token en Cloudflare

1. Visita https://dash.cloudflare.com/profile/api-tokens
2. Haz clic en **"Create Token"**
3. Busca la plantilla **"Edit zone DNS"** (o crea uno personalizado)
4. Selecciona la zona específica (tu dominio) a la que aplicará el token
5. Asegúrate de que el permiso incluya **DNS:Edit**
6. (Opcional) Limita el recurso a esa zona específica para mayor seguridad
7. Haz clic en **"Continue to summary"**, luego **"Create Token"**
8. **Copia el token inmediatamente** (solo se muestra una vez) y guárdalo de forma segura

### Opción 1: Docker Run (rápido, para pruebas)

```bash
docker run -d \
  --name cloudflare-ddns \
  --restart unless-stopped \
  -e CLOUDFLARE_API_TOKEN=tu-api-token-aqui \
  -e DOMAINS=example.com,www.example.com \
  -e IP4_PROVIDER=ifconfig-ipv4 \
  -e IP6_PROVIDER=ifconfig-ipv6 \
  -e PROXIED=true \
  -e UPDATE_CRON="@every 5m" \
  -e TZ=Europe/Madrid \
  favonia/cloudflare-ddns:latest
```

### Opción 2: Docker Compose (recomendado para producción)

Crea un archivo `docker-compose.yml` con el siguiente contenido:

```yaml
version: "3.8"

services:
  cloudflare-ddns:
    image: favonia/cloudflare-ddns:latest
    container_name: cloudflare-ddns
    restart: unless-stopped
    # Opcional: mejorar seguridad en contenedores Linux
    security_opt:
      - no-new-privileges:true
    environment:
      - CLOUDFLARE_API_TOKEN=tu-api-token-aqui  # ¡REQUIERDE CAMBIAR!
      - DOMAINS=example.com,www.example.com,home.example.com
      - IP4_PROVIDER=ifconfig-ipv4
      - IP6_PROVIDER=ifconfig-ipv6
      - PROXIED=true                    # true = pasa por el proxy de Cloudflare (naranja)
      - UPDATE_CRON=@every 5m           # frecuencia de actualización (usando sintaxis de cron)
      - TZ=Europe/Madrid                # zona horaria para los logs
      # Opciones avanzadas (descomentar según necesites):
      # - INTERFACE=eth0                # para usar una interfaz específica (modo host)
      # - FORCE_IPV4=1                  # forzar solo IPv4
      # - FORCE_IPV6=1                  # forzar solo IPv6
      # - LOG_STEPS=true                # logging detallado
    # Volúmenes opcionales para persistir estado (útil en algunos casos)
    # volumes:
    #   - ./data:/cfddns

# Si necesitas acceder a la interfaz de red del host para detección de IP:
# network_mode: host   # (descomenta y ajusta según tu entorno)
```

#### Notas importantes sobre el `docker-compose.yml`:

- **Zona horaria (`TZ`)**: Ajusta a tu ubicación para que los reflejen correctamente en los logs.
- **`PROXIED=true`**: Hace que el registro pase por el proxy de Cloudflare (beneficios de WAF, CDN, ocultación de IP). Ponlo a `false` si solo quieres gestión DNS (por ejemplo, para accesos directos como SSH o juegos que no funcionan bien detrás de un proxy).
- **`UPDATE_CRON`**: Usa sintaxis de cron estándar. Ejemplos:
  - `@every 5m` → cada 5 minutos (recomendado)
  - `0 */2 * * *` → cada 2 horas
  - `*/10 * * * *` → cada 10 minutos
- **Proveedores de IP**: Por defecto usa servicios externos (`ifconfig-ipv4`, `ifconfig-ipv6`). Puedes cambiar a:
  - `openrds` (servicio alternativo)
  - `aws` (para metadatos de EC2)
  - `hetzner` (para servidores Hetzner)
  - `routeros` (para MikroTik)
  - `aws`, `docker`, `interface` (para usar una IP local específica)
  - `none` (desactivar esa familia de IP)

### Iniciar el servicio

Con Docker Compose (recomendado):

```bash
docker compose up -d
```

Esto descargará la imagen (si no está presente) y lanzará el contenedor en segundo plano.

### Verificar que funciona

```bash
docker compose logs -f cloudflare-ddns
```

Deberías ver salidas similares a:

```
[INF] Updated example.com to 203.0.113.45
[INF] No changes needed for www.example.com
[INF] Updated example.com to 2001:db8::1
[INF] Next update in 4m58s
```

Si ves errores relacionados con autenticación o permisos, verifica:
- Que el token sea correcto y tenga permiso `DNS:Edit` para la zona especificada.
- Que los nombres de dominio en `DOMAINS` existan exactamente en tu zona de Cloudflare.
- Que tu máquina tenga salida a Internet para alcanzar `https://api.cloudflare.com`.

## Primeros pasos

### 1. Verificar actualización de DNS

Después de iniciar el contenedor, espera el primer ciclo (según `UPDATE_CRON`) o fuerza una actualización reiniciando el servicio:

```bash
docker compose restart cloudflare-ddns
```

Luego, en el panel de Cloudflare → DNS, verifica que los registros A y/o AAAA para los dominios listados en `DOMAINS` muestren tu IP pública actual.

Puedes comprobarlo también desde tu terminal:

```bash
dig +short example.com
dig +short AAAA example.com
```

### 2. Probar acceso remoto

Desde una red externa (por ejemplo, datos móviles de tu teléfono o una red de amigo):

- Abre `http://example.com` (o el subdominio que hayas configurado)
- Si tienes un servicio web en el puerto 80 de tu servidor casero, debería cargar.
- Para otros servicios (ej: Plex en 32400, SSH en 22), usa `example.com:32400` o `ssh user@example.com -p 22`

Si no funciona, revisa:
- Que tengas los *port forwards* necesarios en tu router.
- Que el firewall del servidor permita el tráfico entrante.
- Que el registro en Cloudflare no esté en modo "Solo DNS" (nube gris) si necesitas pasar por el proxy (a menos que quieras conexión directa).

### 3. Monitoreo continuo

El contenedor seguirá ejecutándose y actualizando tus registros según el intervalo definido en `UPDATE_CRON`. Puedes verificar su actividad en cualquier momento con:

```bash
docker compose logs -f cloudflare-ddns
```

Busca líneas como `Updated ...` o `No changes needed`.

### 4. Configurar acceso remoto para aplicaciones comunes

- **Plex/Jellyfin**: Acceso remoto vía `https://tudominio.com:32400/web`
- **SSH**: `ssh usuario@tudominio.com -p 2222` (si redirigiste el puerto 2222→22)
- **OpenVPN/WireGuard**: Cliente apunta a `tudominio.com:1194` o `tudominio.com:51820`
- **Cámaras IP / NVRs**: Configura la URL o IP del dispositivo para usar tu dominio
- **Servicios de juegos (Minecraft, etc.)**: Los jugadores se conectan a `tudominio.com:25565`

## Configuración avanzada

### Solo IPv4 (desactivar IPv6)

```yaml
environment:
  - IP6_PROVIDER=none
```

### Solo IPv6 (desactivar IPv4)

```yaml
environment:
  - IP4_PROVIDER=none
```

### Notificaciones mediante Shoutrrr (Discord, Telegram, etc.)

El contenedor soporta notificaciones a través de [Shoutrrr](https://containrrr.dev/shoutrrr/) para alertas cuando se actualiza una IP o falla la actualización.

Ejemplo para Discord:

```yaml
environment:
  - NOTIFIER=shoutrrr
  - SHOUTRRR_URLS=discord://bot_token:@channel_id/  # formato: esquema://usuario:contraseña@host:puerto/params
```

Consulta la documentación de la imagen para más esquemas (telegram, slack, pushover, etc.).

### Healthchecks.io (monitoreo de salud)

Puedes hacer que el contenedor haga un "ping" a un servicio como Healthchecks.io o cronitor.io cada vez que se actualice correctamente:

```yaml
environment:
  - HEALTHCHECKS=https://hc-ping.com/tu-uuid-aqui
```

### Dry-run (probar sin cambiar nada)

Ideal para pruebas iniciales:

```bash
docker compose run --rm cloudflare-ddns \
  --api-token tu-token-aqui \
  --domains example.com \
  --dry-run
```

Esto mostrará qué cambios haría sin aplicarlos realmente.

### Detección de IP personalizada (ej: IP local o detrás de NAT)

Si tu servidor está detrás de un NAT y deseas usar una IP obtenida de otra manera (por ejemplo, de tu router o una IP fija interna), puedes:

1. Usar el modo `host` de red y un proveedor local:

```yaml
network_mode: host
environment:
  - IP4_PROVIDER=interface
  - INTERFACE=eth0   # o el nombre de tu interfaz de red
```

2. O definir un script personalizado que devuelva la IP y usar `script` como proveedor (consultar documentación de la imagen).

### Forzar actualización inmediata

```bash
docker compose restart cloudflare-ddns
```

O, si prefieres no reiniciar:

```bash
docker compose exec cloudflare-ddns pkill -SIGUSR1 1
# Envía señal USR1 al proceso principal para forzar una actualización inmediata
```

### Actualizar a la última versión

```bash
docker compose pull
docker compose up -d
```

### Detener y eliminar

```bash
docker compose down
# Para también eliminar volúmenes (si los usaste):
# docker compose down -v
```

## Casos de uso

- **Acceso remoto a NAS/Servidor**: Accede a tus archivos, transmisión multimedia o herramientas de administración desde cualquier lugar usando un dominio estable.
- **Plex/Jellyfin remoto**: Habilita el acceso externo a tu biblioteca multimedia sin lidiar con IPs cambiantes.
- **Servidor de juegos privado**: Mantén un dominio fijo para tu servidor de Minecraft, Valheim, Factorio, etc.
- **VPN casera (WireGuard/OpenVPN)**: Clientes siempre se conectan al mismo dominio, incluso si tu IP pública cambia.
- **Home Assistant / Node-RED**: Accede a tu panel de domótica desde fuera de tu red local.
- **Cámaras de seguridad y NVRs**: Visualiza transmisiones en vivo desde tu smartphone cuando estás fuera de casa.
- **Desarrollo y pruebas web**: Exposición temporal de entornos locales para pruebas o demostraciones (usando túneles o directamente).
- **Servicios de IoT**: Mantén accesibles dispositivos como impresoras 3D, cortadoras láser o sistemas de riego automatizado.

## Recomendaciones de seguridad

### Token API con privilegios mínimos

- Crea el token exclusivamente con el permiso **DNS:Edit** para la zona específica necesaria.
- **Nunca uses la clave API global** a menos que sea absolutamente necesario (y incluso entonces, revócala lo antes posible).
- Si gestionas múltiples dominios con distintos niveles de acceso, considera usar múltiples contenedores, cada uno con su propio token restringido.

### Principio de menor privilegio

- El contenedor solo necesita salida a Internet (para consultar IP pública y API de Cloudflare) y no requiere entradas excepto las que tú expongas (ninguna por defecto).
- Ejecutar como usuario no root (la imagen ya lo hace por defecto).
- Considerar usar `read-only` en el sistema de archivos del contenedor si no necesitas escribir nada (añadir `read_only: true` y `tmpfs: /tmp` si se requiere espacio temporal).

### Firewall y exposición de puertos

- Este contenedor **no expone ningún puerto** por defecto (modo de ejecución totalmente saliente).
- Si usas `network_mode: host`, revisa qué servicios quedan expuestos y ajusta tu firewall accordingly.
- En general, no necesitas hacer ningún `port mapping` ni abrir puertos entrantes para que este servicio funcione.

### Monitoreo y auditoría

- Habilita logging detallado con `LOG_STEPS=true` si necesitas depurar.
- Revisa periódicamente los logs para detectar fallos de autenticación o cambios inesperados.
- Considera integrar con un sistema de log centralizado (Loki, Elasticsearch, etc.) si lo usas en entorno profesional.

### Rotación de tokens

- Aunque los tokens de Cloudflare no expiran por defecto a menos que lo configures así, es buena práctica rotarlos periódicamente (cada 3-6 meses).
- Al rotar, simplemente actualiza el valor de `CLOUDFLARE_API_TOKEN` en tu `docker-compose.yml` y ejecuta `docker compose up -d`.

## Licencia

Este README y los archivos de configuración asociados se proporcionan con fines informativos y de ayuda para el despliegue privado de `cloudflare-ddns`. No están afiliados ni respaldados oficialmente por Cloudflare ni por el autor de la imagen `favonia/cloudflare-ddns`.

> **Nota de responsabilidad**: Es responsabilidad del usuario asegurar que su despliegue cumple con las políticas de Cloudflare, mantener seguro su token API, y aplicar las mejores prácticas de seguridad correspondientes a su entorno específico (hogar, oficina, nube, etc.). Siempre pruebe los cambios en un entorno de seguridad antes de aplicarlos a producción.

---  
*Hecho con ❤️ por Tux, tu asistente técnico de confianza.*  
*Actualizado: $(date -u +"%Y-%m-%d %H:%M:%S UTC")*