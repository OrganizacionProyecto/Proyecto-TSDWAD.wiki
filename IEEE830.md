### Docs del Documento IEEE830: https://docs.google.com/document/d/1kHQ_PBrRYaS_LdkpNYdFEaq9isC0PP3w7N-Yqvatr5c/edit?usp=sharing
## Documento de Especificación de Requisitos de Software
##  Proyecto "Aymara" Versión 1.0.0
Fecha: 16/04/2024

### **Equipo de Desarrollo**

* JoaquinCamino12 - Camino Alonso Joaquin Nicolas - [joaquincamino09@gmail.com](mailto:joaquincamino09@gmail.com) [Backend] [Scrum Master]

* IamPurpleBoy - Martin Nicolás Emanuel - [nicolas.emanuel.martin@gmail.com](mailto:nicolas.emanuel.martin@gmail.com) [Backend]

* Nico2384 - Figueroa Damián Nicolás - [damiannicolasfigueroa2024@gmail.com](mailto:damiannicolasfigueroa2024@gmail.com) [Backend]

* 19021976maria - Coronel Maria - [coronelsuarezmaria@gmail.com](mailto:coronelsuarezmaria@gmail.com) [Backend]

* waltercamino - Camino Walter Daniel - [waltercamino@hotmail.com](mailto:waltercamino@hotmail.com) [Frontend]

* CeCogot - Cogot Cecilia Edith - [ceciliacogot@gmail.com](mailto:ceciliacogot@gmail.com) [Frontend]

* xNachooox2442 - Bonzon Gabriel Ignacio - [nachobonzon1@gmail.com](mailto:nachobonzon1@gmail.com) [Frontend]

* AntonellaAc - Acosta Gómez Antonella - [antonellacosta_93@hotmail.com](mailto:antonellacosta_93@hotmail.com) [Frontend]

* sinistri - Balestri Sebastian - [balestri@gmail.com](mailto:balestri@gmail.com) [Frontend]

**ÍNDICE**
***


**1. Introducción:**

1.1 Propósito 

1.2 Ámbito del Sistema

1.3 Definiciones, Acrónimos y Abreviaturas

1.4 Referencias 1.5 Visión General

**2. Descripción General**

2.1 Perspectiva del Producto

2.2 Funciones del Producto

2.3 Características de los Usuarios 

2.4 Restricciones 

2.5 Suposiciones y Dependencias 

2.6 Requisitos Futuros

**3. Requisitos Específicos** 

3.1 Interfaces Externas
 
3.2 Funcionales

3.2.1 Registro de Usuarios

3.2.2 Búsqueda y Visualización de Productos

3.2.3 Agregar Productos al Carrito

3.2.4 Proceso de Compra

3.3 Requisitos de Rendimiento del Sitio  

3.4 Restricciones de Diseño

3.5 Atributos del Sistema 

3.6 Otros Requisitos

***

**1. Introducción**

 Este documento describe los requisitos iniciales para el desarrollo de la página web "Aymara", una tienda en línea que se especializa en la venta de productos naturales destinados al consumo. El objetivo de este primer sprint es establecer las funcionalidades básicas necesarias para el funcionamiento del sitio.

**1.1 Propósito**


El propósito fundamental de este documento es proporcionar una descripción exhaustiva y técnica del proyecto, dirigida a la evaluación por parte de profesores del ISPC, con el fin de demostrar la viabilidad y el alcance del mismo. El proyecto se centra en el desarrollo de una plataforma de comercio electrónico especializada en la venta de productos naturales, cuyo diseño se basa en un modelo de clases que facilita la interacción entre el administrador y el usuario con la base de datos, garantizando así una gestión eficiente y segura de la información.

La principal finalidad del proyecto es ofrecer a los clientes una experiencia de compra óptima a través de una interfaz web intuitiva y segura. La plataforma permitirá a los usuarios acceder a una amplia variedad de productos naturales, tales como alimentos orgánicos, suplementos dietéticos, productos de cuidado personal y más, mediante un proceso de navegación fluido y transparente.

Además, se enfatiza en la importancia de la seguridad de los datos, tanto para los usuarios como para el administrador. Se implementarán medidas de protección avanzadas para garantizar la confidencialidad y la integridad de la información recopilada durante las transacciones y la gestión de cuentas de usuario.

En resumen, el proyecto tiene como objetivo principal proporcionar una solución integral y segura para la venta de productos naturales en línea, priorizando la experiencia del usuario y la protección de la información.

**1.2 Ámbito del Sistema**.
El proyecto "Aymara" constituye el desarrollo integral de una plataforma de comercio electrónico, abarcando desde su concepción y diseño hasta su implementación y puesta en funcionamiento. Utilizando tecnologías avanzadas como Angular para el frontend y Python con Django para el backend, se pretende crear una experiencia de usuario fluida y robusta.

La plataforma permitirá a los usuarios registrarse y acceder a una amplia variedad de productos a través de una interfaz intuitiva y dinámica, desarrollada con Angular. Los usuarios podrán explorar el catálogo de productos, realizar compras añadiendo artículos al carrito y guardar productos como favoritos para futuras compras.

Por otro lado, el sistema proporcionará a los administradores herramientas poderosas para gestionar el catálogo de productos y supervisar los pedidos de los clientes. La implementación de Django como framework de backend permitirá una gestión eficiente de la lógica de negocio y la interacción con la base de datos.

Es importante destacar que el enfoque del proyecto no se limita a ser una simple plataforma de comercio electrónico, sino que busca proporcionar una solución completa y sofisticada para las necesidades tanto de los usuarios como de los administradores. La página web estará diseñada para maximizar la experiencia del usuario, ofreciendo beneficios como la comodidad y seguridad de las compras en línea.

En resumen, el proyecto "Aymara" tiene como objetivo principal crear una plataforma de comercio electrónico de alta calidad, utilizando tecnologías como Angular, Python y Django, para ofrecer una experiencia de usuario excepcional y proporcionar herramientas efectivas de gestión para los administradores.

**1.3 Definiciones, Acrónimos y Abreviaturas**

API: Interfaz de Programación de Aplicaciones.

Backend: Parte de la aplicación que se encarga del procesamiento de datos y la lógica del negocio, no visible para el usuario final.

Base de Datos: Conjunto organizado de datos almacenados electrónicamente.

Django: Framework de desarrollo web en Python que facilita la creación rápida y segura de aplicaciones web.

Frontend: Parte de la aplicación visible y accesible para el usuario final.

HTML: Lenguaje de marcado utilizado para la creación y estructuración de páginas web.

JavaScript: Lenguaje de programación utilizado para agregar interactividad y dinamismo a las páginas web.

Python: Lenguaje de programación de alto nivel ampliamente utilizado en el desarrollo de aplicaciones web y otras aplicaciones.

Sprint: Período de tiempo fijo en el desarrollo ágil de software durante el cual se lleva a cabo una cantidad definida de trabajo.

SQL: Lenguaje de consulta estructurado utilizado para interactuar con bases de datos relacionales.

UX/UI: Experiencia de Usuario (UX) y Diseño de Interfaz de Usuario (UI), respectivamente. Se refieren a la forma en que los usuarios interactúan con la interfaz de la aplicación.

Angular: Framework de desarrollo de aplicaciones web desarrollado y mantenido por Google, utilizado para construir aplicaciones del lado del cliente.

Estas definiciones, acrónimos y abreviaturas se utilizarán a lo largo del documento para garantizar una comprensión clara y consistente de los términos técnicos y herramientas utilizadas en el proyecto "Aymara".

**1.4 Referencias**
IEEE Computer Society. (1998). IEEE Recommended Practice for Software Requirements Specifications. IEEE Std 830-1998.

W3C. (2024). Angular. Recuperado de https://angular.io/

Django Software Foundation. (2024). Django. Recuperado de https://www.djangoproject.com/

Mozilla Developer Network. (2024). JavaScript. Recuperado de https://developer.mozilla.org/es/docs/Web/JavaScript

Python Software Foundation. (2024). Python. Recuperado de https://www.python.org/

W3C. (2024). HTML. Recuperado de https://www.w3.org/html/

**1.5 Visión General**

El proyecto "Aymara" busca desarrollar una plataforma de comercio electrónico intuitiva y segura para la venta de productos naturales. Utilizando tecnologías modernas como Angular y Django, se proporcionará una experiencia de usuario óptima tanto para clientes como para administradores. La plataforma permitirá a los usuarios realizar compras, mientras que los administradores podrán gestionar el catálogo de productos y supervisar pedidos. Se priorizará la seguridad y se seguirá una metodología ágil para adaptarse a los cambios del proyecto.

**2. Descripción General**

2.1 Perspectiva del Producto

La página web "Aymara" se erigirá como un sitio de comercio electrónico autónomo, brindando a los usuarios la posibilidad de explorar y adquirir una amplia gama de productos naturales, que incluyen alimentos orgánicos, suplementos dietéticos y artículos de cuidado personal. El sistema se estructura mediante una serie de clases interconectadas que colaboran para ofrecer estas funcionalidades de manera cohesiva. Una vez que se haya completado la integración exitosa del backend con el frontend, "Aymara" operará de forma independiente, sin depender de ningún otro proyecto.

2.2 Funciones del Producto
Las funciones clave del producto para este primer sprint incluirán un bosquejo de como los usuarios y administradores interactuarían con en el entorno para adquirir sus productos. A continuación, se presenta una descripción de las clases que forman parte del sistema:

Clases del Sistema

Clase Main: Esta clase sirve como punto de entrada del programa y controla el flujo principal de la aplicación. Permite el ingreso con usuario y contraseña.
Clase Producto: Representa los productos que se venden en la tienda, con atributos como nombre, descripción, precio, imágenes, stock y categoría.
Clase Categoría: Define las categorías a las que pertenecen los productos, lo que ayuda en la organización y búsqueda de productos. Contiene atributos como id y nombre.
Clase Usuario: ()
Clase Administrador: ()
Clase Cliente: Gestiona la información de los clientes registrados en el sitio, incluyendo datos como nombre, apellido, dirección de correo electrónico, DNI, domicilio y contraseña.
Clase Pedido: Administra los pedidos realizados por los clientes considerando su id, id_usuario y estado, incluyendo información de envío y detalles de los productos pedidos.
Clase Conexión: Esta clase se encarga de la comunicación con la base de datos, permitiendo el almacenamiento y recuperación de datos. Para este primer sprint se enlazaría con datos del host, usuario y contraseña, dejando abierta la inclusión a futuro de productos, clientes y pedidos.
Estas clases forman parte de la estructura central del sistema y son esenciales para el funcionamiento de la página web "Aymara".

2.3 Características de los Usuarios
Para la utilidad del proyecto solo puede ser accedido ser personas capaces, mayores de edad, que posean domicilio y seleccionen un medio de pago, en el caso de ser usuario. Así, los usuarios de "Aymara" se dividen en dos categorías:

Clientes: Los clientes son usuarios registrados que pueden comprar productos. Deben poseer un mínimo de conocimiento de entorno web.
Administradores: Los administradores pueden gestionar el catálogo de productos y los pedidos. Deben poseer conocimiento, control y manejo de herramientas informáticas.

2.4 Restricciones
El sitio web "Aymara" deberá cumplir con las regulaciones locales de comercio electrónico y garantizar la seguridad de los datos de los usuarios. Políticas de la empresa. Aymará_inc hace reserva de los derechos de propiedad intelectual. Limitaciones del hardware. Ninguno. Interfaces con otras aplicaciones. Requiere la instalación previa de un explorador de internet: edge; chrome; firefox; brave; etc. Lenguaje(s) de programación. Python; HTML; CSS. Protocolos de comunicación. ___ Requisitos de habilidad. ___ Dificultad de la aplicación. Mínima. Consideraciones acerca de la seguridad. ___

2.5 Suposiciones y Dependencias
El producto final solo guarda relación de dependencia, para su acceso, con un programa de acceso a internet. No depende de ningún otro software ni con ningún sistema operativo ya que es un aplicativo que tendrá su alojamiento en un servidor, por lo que la modificación, instalación o eliminación de cualquier programa no tendrá efectos sobre el proyecto. Se salva el detalle que el único requisito será poseer una dispositivo con un explorador con acceso a internet.

2.6 Requisitos Futuros
No se prevé el compromiso de requisitos futuros.

**3. Requisitos Específicos**

3.1 Interfaces Externas
1 . Dispositivo electrónico (PC, notebook, smartphone) 2 . Conexión a internet

3.2 Funcionales
3.2.1 Registro de Usuarios
RF1: Los usuarios pueden registrarse proporcionando un nombre de usuario, dirección de correo electrónico y contraseña.
RF2: El sistema debe verificar la unicidad de las direcciones de correo electrónico.
3.2.2 Búsqueda y Visualización de Productos
RF3: Los usuarios pueden buscar productos por categoría.
RF4: Los usuarios pueden ver detalles de los productos, incluyendo imágenes y descripciones.
3.2.3 Agregar Productos al Carrito
RF5: Los usuarios pueden agregar productos al carrito de compras.
RF6: Los usuarios pueden editar la cantidad de productos en el carrito.
3.2.4 Proceso de Compra
RF7: Los usuarios pueden realizar pedidos y proporcionar información de envío.
RF8: Los usuarios pueden seleccionar un método de pago.
RF9: Los usuarios reciben una confirmación de pedido por correo electrónico.
RNF10: El sitio web debe guardar el registro de compra.
3.3 Rendimiento del Sitio
RNF1: El sitio web debe cargar páginas principales en menos de 3 segundos.
RNF2: El sitio web debe ser escalable para manejar al menos 1000 usuarios simultáneos.
RNF3: El sitio web debe soportar un número de 10 transacciones por segundo.
RNF4: Los datos de los usuarios deben almacenarse de forma segura utilizando cifrado.
RNF5: Se debe implementar una política de seguridad para proteger la información del cliente.
3.4 Restricciones de Diseño
algunas posibles restricciones de diseño que podrían surgir en el futuro para el proyecto "Aymara":

Compatibilidad con dispositivos: A medida que evolucionan las tecnologías y los dispositivos, podría ser necesario garantizar la compatibilidad de la página web "Aymara" con una amplia variedad de dispositivos y navegadores, como teléfonos móviles, tabletas y diferentes versiones de navegadores web.
Accesibilidad: Se podría requerir cumplir con estándares de accesibilidad web para garantizar que la página web sea fácilmente utilizada por personas con discapacidades, como personas con problemas de visión que utilicen lectores de pantalla.
Seguridad de datos: A medida que aumenta la sensibilidad de los datos personales y financieros de los usuarios, podría ser necesario implementar medidas adicionales de seguridad para proteger la información confidencial contra posibles ataques cibernéticos y violaciones de seguridad.
Escalabilidad: Si el tráfico y la demanda de la página web "Aymara" aumentan significativamente en el futuro, podría ser necesario diseñar el sistema de manera que pueda escalar fácilmente para manejar una mayor carga de usuarios y transacciones sin comprometer el rendimiento.
Internacionalización y localización: Si se prevé expandir el alcance del negocio a nivel internacional, se podría requerir diseñar la página web "Aymara" de manera que sea fácilmente adaptable a diferentes idiomas, monedas y preferencias culturales de los usuarios en diferentes regiones del mundo.

3.5 Atributos del Sistema
Están habilitado al ingreso y navegación en la pagina web a cualquier usuario aun sin estar registrado. Se prevé un mecanismo identificatorio basado en el cotejo de datos como usuario, correo electrónico y contraseña, creando un "login". Están habilitados a realizar compras aquellos usuarios registrados en la base de datos con correo electrónico y contraseña que tengan habilitado un medio de pago. Están habilitados para la modificación y gestión de productos, tanto para agregar, eliminar o modificar, los administradores. Están habilitados al ingreso como administrador el usuario que posea nombre identificador "admin" y contraseña "123456".

3.6 Otros Requisitos
N/A

![image](https://github.com/OrganizacionProyecto/Proyecto-TSDWAD/assets/128099152/027bf27f-a12f-4f60-abe6-6cc2cc206f76)

***
