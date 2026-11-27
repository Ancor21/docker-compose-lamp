## Despliegue y Servicios Activos

### Tabla de Servicios
| Servicio | Función | Puerto interno | Puerto externo |
| :--- | :--- | :--- | :--- |
| **Apache/PHP** | Servidor web y procesador de scripts PHP para atender las peticiones de la aplicación. | 80 | 8081 |
| **MySQL** | Sistema de gestión de bases de datos relacionales para almacenar los datos del sistema. | 3306 | 3306 |
| **phpMyAdmin** | Interfaz web de administración gráfica para gestionar las bases de datos MySQL de forma sencilla. | 80 | 8082 |
| **Redis** | Sistema de almacenamiento en memoria de tipo clave-valor para caché y optimización. | 6379 | 6379 |

### Preguntas del apartado

* **¿Qué diferencia hay entre imagen y contenedor?**
  Una imagen es una plantilla estática de solo lectura que incluye el código, las librerías y dependencias necesarias. Un contenedor es una instancia en ejecución de esa imagen; es decir, un entorno aislado y activo con sus propios procesos.

* **¿Qué diferencia hay entre puerto interno y externo?**
  El puerto interno es el número de puerto en el que escucha el servicio dentro de la red del contenedor (por ejemplo, el puerto 80 del servidor web). El puerto externo es el puerto expuesto en la máquina anfitriona (tu Windows) que redirige el tráfico hacia el contenedor (por ejemplo, el 8081).

* **¿Por qué Apache funciona sin instalarlo directamente en Windows?**
  Porque Apache se ejecuta dentro de un contenedor de Docker que contiene su propio entorno aislado (generalmente basado en Linux), gestionado por el motor de Docker Desktop, evitando la necesidad de instalar servicios web nativos directamente en el sistema operativo Windows.

![Contenedores activos](capturas/docker.png)
### Paso 3: Responder las preguntas

* **¿Por qué `database` y no `localhost`?**
  Porque en la red interna de Docker, cada contenedor tiene asignado un nombre de host basado en el nombre de su servicio en el archivo `docker-compose.yml`. Al usar `database`, PHP busca el contenedor de MySQL dentro de esa red privada en lugar de buscar en el propio equipo local (`localhost`).

* **¿Qué contenedores se comunican?**
  El contenedor web (`webserver` / Apache+PHP) y el contenedor de base de datos (`database` / MySQL).

* **¿Por qué usar variables de entorno para las credenciales?**
  Para evitar escribir contraseñas y nombres de usuario directamente en el código fuente, mejorando la seguridad y permitiendo modificar las credenciales fácilmente sin alterar el código de la aplicación.

* **¿Qué ocurre si MySQL deja de funcionar?**
  Que las páginas PHP que intenten realizar consultas a la base de datos mostrarán un error de conexión, ya que el servicio de datos no estará disponible para responder a las peticiones del servidor web.