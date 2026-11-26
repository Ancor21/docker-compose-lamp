# Práctica: Docker Compose LAMP
**Autor/a:** ANP

| Elemento / Archivo | Descripción de su función en el proyecto |
| :--- | :--- |
| **docker-compose.yml** | Archivo principal de configuración que define los servicios (Apache/PHP, MySQL, phpMyAdmin), redes y volúmenes necesarios para levantar el entorno LAMP con Docker. |
| **sample.env** | Archivo de plantilla que contiene las variables de entorno predeterminadas (como contraseñas y nombres de bases de datos) que se pueden copiar y renombrar a `.env` para configurar la aplicación. |
| **www/** | Directorio raíz donde se almacenan los archivos de código fuente de la aplicación web (por ejemplo, scripts de PHP o archivos HTML) que serán interpretados por el servidor web. |
| **bin/** | Carpeta destinada a almacenar scripts de utilidad o comandos auxiliares para automatizar tareas del contenedor o del sistema. |
| **config/** | Directorio que contiene los archivos de configuración personalizados para los servicios, tales como la configuración de PHP, Apache o MySQL. |
| **data/** | Carpeta utilizada para el almacenamiento persistente de los datos de la base de datos MySQL, asegurando que no se pierdan al apagar los contenedores. |
| **logs/** | Directorio donde se guardan los archivos de registro (logs) generados por los diferentes servicios (errores de Apache, accesos, MySQL), útil para depuración. |
| **.gitignore** | Archivo de configuración que especifica a Git qué archivos y carpetas del proyecto local deben ignorarse y no subirse al repositorio remoto (por ejemplo, credenciales reales o datos temporales). |