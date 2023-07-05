Welcome to the Agenda_Proyecto wiki!

# Descripción del proyecto:

El proyecto trata de la creación de un programa que ayude a gestionar una agenda. Dicha agenda constará con primeramente una ventana donde se permita crear una cuenta o donde se permita iniciar sesión con los credenciales ya existentes.

Una vez iniciada la sesión, se entrará a un menú donde se pueda interactuar con las demás funciones. Dentro de este menú, se podrá revisar el calendario del usuario o añadir un nuevo evento. Dentro del calendario, se podrán ver los eventos por día. Dentro de cada evento se puede desplegar un menú para editar o eliminar dicho evento. 

En el menú de crear un nuevo evento, se podrá agendar un evento recurrente (se repite como una rutina) o un evento particular (evento de un día).

La idea de este programa es que pueda desplegar notificaciones también de eventos futuros dependiendo de lo que desee el usuario y la posibilidad de exportar la información del calendario como un archivo.

El proyecto va a constar de 2 partes:
  La parte de la interfaz donde el usuario interactua con el programa.
  La parte donde el programa interactua con una pequeña base de datos, donde almacena y despliega la información requerida por el usuario. Esta se sugirió el uso de un documento de texto plano, para facilitar las pruebas, pero durante la realización del mismo, se estará evaluando la posibilidad del uso de una base de datos pequeña, para que dichos datos se almacenen por cuanto el usuario desee, sin eliminar los datos al cerrar el programa.

Para la parte la interfaz se estarán usando los siguientes Widgets (algunos de estos, o incluso más):

* QCheckBox: se utilizará para ver si el evento es una rutina o un evento particular.
* QDateTimeEdit: para usar durante la creación del evento.
* QMenu: para la creación del menú inicial.
* QMessageBox: este será usado para el despliegue de la información de los eventos.
* QSplashScreen: para la pantalla de carga.
* QMainWindow: en el despliegue de la pantalla principal.
* QVBoxLayout: para poder usar cajas de texto a elegir.

Esta es una idea temprana del proyecto, y la implementación futura irá variando levemente para una mayor conveniencia, tanto del proyecto, como del usuario.

Se estará experimentando con la creación de la aplicación para un mejor funcionamiento, y dependiendo del tiempo que se tome, se buscará crear una base de datos pequeña para un mejor funcionamiento.

# Funcionalidad Inicial

## Login
Menú con 3 botones
![Inicio](https://github.com/SergioTrejos/Agenda_Proyecto/assets/131563663/2da6e6a8-afac-4279-9c5d-07e47b35dd3d)

## Crear usuario
Verifica si existe un usuario con el mismo nombre y verifica que las contraseñas sean válidas
![creacion de usuario](https://github.com/SergioTrejos/Agenda_Proyecto/assets/131563663/24f6a968-86f6-4684-82b5-4452c3cce4ab)

## Restaurar contraseña
Recibe un usuario y modifica la contraseña
![restaurar contraseña](https://github.com/SergioTrejos/Agenda_Proyecto/assets/131563663/d35407b6-b781-48c5-a59a-7dda3db1353a)

## Inicio de Sesión
Recibe un usuario y contraseña y lo verifica
![Inicio de sesion](https://github.com/SergioTrejos/Agenda_Proyecto/assets/131563663/b98d0956-7ce4-42b5-a2e7-be8d48c93216)

# Funcionalidad Una vez dentro del programa
## Menú principal
Calendario actualizado con la fecha actual, el cual puede ser clickeado para guardar una fecha para la creación de eventos.
Hace display de eventos si hay.
![Menu principal](https://github.com/SergioTrejos/Agenda_Proyecto/assets/131563663/52e92d23-1a31-4b65-8f59-567eb705aac0)

## Creación de evento
Recibe un nombre, una fecha y lo guarda.
![creacion de evento](https://github.com/SergioTrejos/Agenda_Proyecto/assets/131563663/67fca52c-51ef-4566-af18-1c9a414789c7)

## Display de eventos guardados
Muestra el evento ya creado y se pueden generar nuevos eventos
![Display de eventos guardados](https://github.com/SergioTrejos/Agenda_Proyecto/assets/131563663/72bc0562-0291-480f-b453-bc9940e34ac2)
