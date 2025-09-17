# tarea2


# ¿Qué ventaja aporta enrutar por host (dominio) vs por puerto?
Rta: Enrutar por host es más limpio, escalable y profesional, evita tener que usar puertos raros o de cierta forma dificil de recordar.

# ¿Qué diferencia hay entre labels en los servicios y usar archivos de configuración?
Rta: 
Labels en servicios: Se definen directamente en el docker-compose.yml o al crear el contenedor.Son más prácticos y portables: los contenedores llevan consigo su propia configuración de enrutamiento.

Archivos de configuración (dinámicos o estáticos): Centralizan reglas y configuraciones en archivos externos (.yml, .toml). Son útiles si se quiere mantener separada la lógica del despliegue de la infraestructura.

# ¿Cómo se entera Traefik de que había servicios nuevos?
Rta: Traefik tiene providers (Docker) y escucha eventos del Docker socket (/var/run/docker.sock).

Cuando un contenedor nuevo se levanta con labels reconocidas, Traefik actualiza automáticamente sus reglas de enrutamiento.

# Paso 1. Verificar requisitos: Ejecutar en la terminal docker --version y docker compose version. 
Pantallazo: salida de la terminal con las versiones de Docker y Docker Compose.

[![1a.png](https://i.postimg.cc/TY7j7jc2/1a.png)](https://postimg.cc/qzKCg3YW)

# Paso 2. Levantar Traefik: Crear la configuración mínima y ejecutar docker compose up -d para iniciar Traefik.
Pantallazo: salida de docker compose ps mostrando que Traefik está corriendo.

[![1b.png](https://i.postimg.cc/D0gVkpwM/1b.png)](https://postimg.cc/N25CR4T6)

# Paso 3. Acceder al dashboard de Traefik: Abrir en el navegador la URL http://localhost:8080/dashboard/.
Pantallazo: captura del dashboard de Traefik abierto en el navegador.

[![1c.png](https://i.postimg.cc/HLHhH4fG/1c.png)](https://postimg.cc/NKJ4kTsb)

# Paso 4. Desplegar la aplicación de ejemplo: Levantar el servicio de prueba (whoami) para que Traefik lo detecte.
Pantallazo: terminal mostrando que el servicio de prueba se levantó correctamente.

[![1f.png](https://i.postimg.cc/zDbSt2fd/1f.png)](https://postimg.cc/DmhXmgLs)

# Paso 5. Probar acceso a la aplicación: Acceder en el navegador a http://whoami.localhost o ejecutar curl http://whoami.localhost.
Pantallazo: evidencia de la respuesta de la aplicación (hostname o IP del contenedor).

[![1d.png](https://i.postimg.cc/05Dx8Z4j/1d.png)](https://postimg.cc/w3qn25gY)

# Paso 6. Revisar routers en el dashboard: Ir al dashboard de Traefik a la sección HTTP Routers y confirmar que aparece whoami.localhost.
Pantallazo: captura del dashboard mostrando el router creado para la aplicación.

[![1e.png](https://i.postimg.cc/c4vjccqZ/1e.png)](https://postimg.cc/RNzXSKVb)

  
