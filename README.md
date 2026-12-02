# TaskFlow Web - Despliegue en Servidor Nginx

Aplicación web ligera de gestión de tareas preparada para despliegue en entorno Linux.

## Proceso realizado
1. **Organización y Optimización:** Archivos estructurados en `/css`, `/js` e `/img`. Hojas de estilo y scripts minificados (`.min.css`, `.min.js`) e imagen convertida a formato `WebP`.
2. **Empaquetado:** Generación de paquete distribuible `miapp-v1.0.tar.gz`.
3. **Despliegue:** Configuración de Server Block en Nginx apuntando a `/var/www/miapp` en el puerto 80 bajo la ruta `/miapp`.
