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