***-¿Que es la GUI?***
 > Es un programa informático que actúa de interfaz de usuario, utilizando un conjunto de imágenes y objetos gráficos para representar la información y acciones disponibles en la interfaz. Su principal uso, consiste en proporcionar un entorno visual sencillo para permitir la comunicación con el sistema operativo de una máquina o computador.


> Llamamos Interfaz Gráfica GUI (Graphical User Interface) al conjunto de componentes gráficos que posibilitan la interacción entre el usuario y la aplicación. Es decir ventanas, botones, combos, listas, cajas de diálogo, campos de texto, etc.

***-¿Como trabajar con GUI en Java?***

>  Primero tenemos que diseñar la aplicación,programarla y por último los eventos que se generan a medida que el usuario interactua con la Interfaz.
 
> Los componentes son objetos de las clases que heredan de la clase base componente como Button, List, TextField, TextArea, Label, etc.
 
> En una GUI los componentes son contenidos en Contenedores o containers. Un Containes es un objeto cuya clase hereda de Container(clase que a su vez es subclase de Component) y tiene la responsabilidad de contener Componentes.
 
>  Generalmente una GUI se monta sobre un Frame. Esté sera el Container principal que contendrá a los componentes de la Interfaz Gráfica, un Container podría contener a otros containers.

***-¿Cuales son los elementos basicos para trabajar con GUI en Java?***


> ***Las JFC *** (Java Foundation Classes) son parte de la API de Java compuesto por clases que sirven para crear interfaces gráficas visuales para las aplicaciones y applets de Java.

 

> ***Las JFC contienen dos paquetes gráficos:*** AWT y Swing.


> ***AWT *** presenta componentes pesados, que en cada plataforma sólo pueden tener una representación determinada. Está disponible desde la versión 1.1 del JDK como java.awt.


> ***Swing*** presenta componentes ligeros, que pueden tomar diferente aspecto y comportamiento pues lo toman de una biblioteca de clases.

 

> ***AWT*** es un conjunto de herramientas GUI (Interfaz Gráfica con el Usuario) diseñadas para trabajar con múltiples plataformas.

> ***Component.***

> Esta clase representa a cualquier objeto que puede ser parte de una interfaz gráfica de usuario. Es la clase padre de muchas de las clases del AWT.


> Su propósito principal es representar algo que tiene una posición y un tamaño, que puede ser dibujado en la pantalla y que pueda recibir eventos de entrada (que responda a las interacciones con el usuario).

 

> ***Tamaño y posición del componente***

> Dimension getSize(); Devuelve la anchura y altura del componente como un objeto de la clase Dimension, que tiene como campos: width (anchura) y heigth (altura).


> void setSize(int ancho, int largo); Establece la anchura y altura del componente.


> Dimension getPreferredSize(); Devuelve el tamaño que este componente debería tener.


> ***Componentes.***

 

> Los componentes son los elementos básicos de la programación con Swing. Todo lo que se ve en un GUI de Java es un componente. Los componentes se colocan en otros elementos llamados contenedores que sirven para agrupar componentes. Un administrador de diseño se encarga de disponer la  presentación de los componentes en un dispositivo de presentación concreto.


> La clase javax.swing.JComponent es la clase padre de todos los componentes. A su vez, JComponent desciende de java.awt.container y ésta de java.awt.component. De esto se deduce que Swing es una extensión de AWT, de hecho su estructura es análoga.

 

> ***Contenedores.***

 

> Son un tipo de componentes pensados para almacenar y manejar otros componentes.

> Los objetos JComponent pueden ser contenedores al ser una clase que desciende de
Container que es la clase de los objetos contenedores de AWT. Swing posee algunos contenedores especiales. Algunos son:


>  JWindow. Representa un panel de ventana sin bordes ni elementos visibles.


 > JFrame. Objeto que representa una ventana típica con bordes, botones de cerrar, etc.


 > JPanel. Es la clase utilizada como contenedor genérico para agrupar componentes.


>  JDialog. Clase que genera un cuadro de diálogo.


 > JApplet. Contenedor que agrupa componentes que serán mostrados en un navegador.



