# Estrategia de Pruebas

# Aplicación Bajo Pruebas 

Nombre Aplicación: Ghost-CLI 

Versión: 1.26.0  

Descripción: Es una plataforma de publicación diseñada para bloggers y escritores que valoran la simplicidad y la velocidad. Se caracteriza por su interfaz minimalista y su enfoque en la creación de contenido sin distracciones 

# Funcionalidades Core: 

ViewSite: Con esta funcionalidad podremos ver una previsualización de cómo va quedando nuestro blog con los posts que vamos montando.  

Explore: En esta función, tendremos la opción de poder explorar en otros blogs.  

Post: Es una de las funcionalidades más importantes ya que con esta podremos agregar, actualizar y/o eliminar los posts de nuestro blog.  

Draft: Con esta podremos hacer borradores, es decir, los posts que aún no queremos que se publiquen y que podemos ir modificando para su posterior publicación.   

Published: En esta sección encontraremos los posts que ya están públicos en nuestra página.  

Page: Funcionalidad con la que podemos agregar páginas, secciones o dividir por módulos nuestro blog.  

Tags: Con esta funcionalidad podremos agregar, eliminar y/o actualizar las etiquetas con las cuales queremos marcar nuestros posts para ser encontrados.  

Members: Funcionalidad con la que podemos agregar miembros para que puedan colaborar con la creación de nuestro blog.  

DashBoard: Por acá podremos ver estadísticas con respecto a nuestro blog.  

Filtros Post: Con estos filtros podremos buscar nuestros posts ya sea filtrando por los tags, o los estados de nuestros posts.  

# 1.5 Diagrama de Arquitectura: 
 
<img width="372" alt="Diagrama de arquitectura" src="https://github.com/LinaAvilaAndes/EstrategiaDePruebas/assets/169946275/f8819ad8-a6d6-4206-b577-f22d3ad383b3">

# 1.6 Diagrama de contexto:
<img width="444" alt="Diagrama de contexto" src="https://github.com/LinaAvilaAndes/EstrategiaDePruebas/assets/169946275/fa4d26f9-d329-4d2a-82cd-4c8d1a407137">

# 1.7 Modelo de datos:
<img width="428" alt="Modelo de datos" src="https://github.com/LinaAvilaAndes/EstrategiaDePruebas/assets/169946275/01f696c3-dbf3-4776-b943-0b63733c1595">

# 1.8 Modelo de GUI
![WhatsApp Image 2024-05-25 at 7 30 29 PM](https://github.com/LinaAvilaAndes/EstrategiaDePruebas/assets/169946275/e507416b-d097-4e42-9a5c-ea7808b4bdd6)

# 2.Contexto de la esttrategia de pruebas
# 2.1 Objetivos:
* El objetivo principal estará en las pruebas funcionales para detectar la mayor cantidad posible de bugs.   

* Se aplicarán pruebas exploratorias, permitiendo que los testers se familiaricen con la aplicación y puedan identificar áreas críticas para la evaluación de su funcionamiento  

* Se buscará alcanzar una cobertura exhaustiva del código, asegurando que todas las funcionalidades sean probadas minuciosamente para detectar posibles defectos  
# 2.2 Duración de la iteración de pruebas
<img width="395" alt="Duración de pruebas" src="https://github.com/LinaAvilaAndes/EstrategiaDePruebas/assets/169946275/b5ef51eb-19d2-4d8d-b58d-a95241bca4ef">

# 2.3 Presupuesto de pruebas:
<img width="233" alt="Planeación" src="https://github.com/LinaAvilaAndes/EstrategiaDePruebas/assets/169946275/55fba46c-ba1b-4b31-8e59-77a94754ca17">

# 2.3.2 Recursos Computacionales 

# Computadores portátiles (proporcionados por la empresa de outsourcing):  

Dos computadores portátiles asignados a cada persona encargada de las pruebas funcionales. Las especificaciones de estos equipos pueden variar, pero se espera que cumplan con los requisitos mínimos para ejecutar las herramientas y aplicaciones necesarias para realizar las pruebas.  

Computador para el automatizador (proporcionado por la empresa de outsourcing): Un computador destinado al ingeniero automatizador de pruebas. Este equipo debe tener capacidad suficiente para ejecutar herramientas de automatización y soportar el desarrollo de scripts y pruebas automatizadas de manera eficiente.  

Amazon AWS: Se dispone de 400 horas de tiempo de máquina en Amazon AWS, lo que permite el despliegue de instancias EC2 para ejecutar pruebas en un entorno virtualizado en la nube.   

Licencia para Jira: Se cuenta con una licencia para el uso de Jira, una herramienta de gestión de proyectos y seguimiento de incidencias. Esto permite registrar y hacer seguimiento de los errores y problemas identificados durante el proceso de pruebas, así como gestionar el progreso del proyecto de manera efectiva.  

Licencias básicas de Office: Se dispone de licencias básicas de Microsoft Office, lo que proporciona acceso a herramientas como Word, Excel y PowerPoint para la documentación de resultados de pruebas, elaboración de informes y comunicación de resultados.  

 
# 2.3.3 Recursos Económicos para la contratación de servicios/personal: 

Se cuenta con un presupuesto de 500 USD exclusivamente destinado para la contratación de empresa outsourcing dedicada a prestar el servicio de consultoría en pruebas funcionales.  

De los cuales implementando la herramienta de pruebas Cypress-Monkeys, tenemos la posiblidad de realizar unas pruebas exploratorias mas robustas haciendo que el segundo recurso pueda ser reemplazado por esta herramienta. Pero a su vez esto implica una capacitacion para el recurso restante, sobre programacion. No debe ser muy exaustiva pero si dedicarle un tiempo para que este pueda complementar la herramienta a la necesidad y/o mantenimiento de la misma.  

Adicional a esto se va a contar con un automatizador de pruebas el cual se tendrá por 30 horas, cuyo precio aún está pendiente de acordar, de igual manera está pendiente de anexar los precios por la licencia 400 horas/máquina en Amazon AWS.  

# 2.5 TNT (Técnicas, Niveles y Tipos) de pruebas: 

Para este caso, se llevarán a cabo pruebas exploratorias con el fin de establecer un contexto y un conocimiento inicial para cada tester. Posteriormente, se realizarán pruebas funcionales manuales con el propósito de detectar la mayor cantidad de errores posibles y prevenir que estos pasen a producción. Una vez establecido un ambiente de pruebas estable, se procederá con pruebas automatizadas, las cuales serán realizadas por una analista junior durante 30 horas.  

La estrategia a emplear será la "pirámide de automatización", que consiste en realizar pruebas automatizadas en niveles inferiores, ya que resultan más rápidas y confiables, mientras que las pruebas manuales se llevarán a cabo de extremo a extremo. 
 
# 2.6 Distribución de Esfuerzo 

Se ha planificado asignar a 1 personas para las pruebas funcionales, cuyo esfuerzo estará dividido en 5 etapas: pruebas exploratorias, ciclo 1, ciclo 2, ciclo 3 y pruebas de aceptación. Se destaca que el ciclo 1 requiere el mayor esfuerzo por ende se ha decidido implementar la herramineta Cypress-Monkeys; con esta herramienta haremos unas pruebas exploratorias con mayor profundidad, ya que es en este ciclo donde se identifican la mayoría de los errores. A medida que se avanza en los ciclos, se logra una aplicación más estable y con menos bugs.  

Es crucial que los testers estén presentes desde el inicio del levantamiento de requerimientos con el fin de detectar posibles errores de documentación. Su participación se extiende hasta la fase de salida a producción, donde realizan un acompañamiento para garantizar la calidad del producto final. 