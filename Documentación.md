# Requerimientos:
* Tener un IDE.
* Tener acceso al repositorio.
* Tener una base de datos corriendo.

No se requieren paquetes adicionales.

Versión de Java recomendada: 1.8

# Instalación:
## ¿Cómo instalar el ambiente de desarrollo?
### Abres el proyecto en tu IDE, y procedes a generar un .jar
(ya se tiene generado, se encuentra en la carpeta /dist)
### ¿Cómo ejecutar pruebas manualmente?
Abres el .jar y este ejecuta el programa
## ¿Cómo implementar la solución en producción en un ambiente local o en la nube como Heroku?
Se puede subir en el servidor local de la empresa, y de ahí lo pueden bajar, o se puede agregar en una nube y compartir el link de descarga.
# Configuración:
Dentro del programa se requiere mínimo de la configuración de la base de datos.
El programa ya cuenta con un SuperAdmin default integrado.
# Uso:
## Usuario Admin:
* Ingresas con las licencias creadas por el SuperAdmin.
* Dentro del programa podrás usar, crear, modificar y eliminar querys.
* Así como también puede cambiar la configuración de la base de datos.
## Usuario SuperAdmin:
* Única cuenta SuperAdmin creada por default y única.
* Esta se crea en todas las aplicaciones.
* Se logea con las credenciales del SuperAdmin.
* Este puede usar, crear, modificar y eliminar querys.
* También puede crear, modificar y eliminar admins de esa computadora.
* Por último este puede cambiar la configuración de la base de datos.
# Contribución:
Si desea contribuir a este repositorio, deberá realizar lo siguiente:
* Clonar el repositorio (git clone https://github.com/AlbertoEu/QueryManager.git)
* Realizar cambios
* Luego realizar un pull-request
# Roadmap:
* Verificación de que los querys ingresados no modifiquen a la base de datos
* Evitar duplicación de datos a la hora de generar cuentas y querys