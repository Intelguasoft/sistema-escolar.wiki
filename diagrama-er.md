# Diagrama Entidad/Relación (ER)
## ¿Qué es un modelo entidad relación?
> Aprende lo básico de los diagramas ER y los modelos ER, además de sus orígenes, usos, ejemplos, componentes, limitaciones y pautas sobre cómo dibujarlos usando MySQL Workbench, ya que el ejercicio sobre el que trabajaremos lo realizaremos con MySQL / MaríaDB.

Un **diagrama entidad-relación**, también conocido como **modelo entidad-relación** o **ERD**, es un tipo de diagrama de flujo que ilustra cómo las "entidades", como personas, objetos o conceptos, se relacionan entre sí dentro de un sistema. Los **diagramas ER** se usan a menudo para diseñar o depurar bases de datos relacionales en los campos de ingeniería de software, sistemas de información empresarial, educación e investigación. También conocidos como los **ERD** o **modelos ER**, emplean un conjunto definido de símbolos, tales como rectángulos, diamantes, óvalos y líneas de conexión para representar la interconexión de entidades, relaciones y sus atributos. Son un reflejo de la estructura gramatical y emplean entidades como sustantivos y relaciones como verbos.

![Modelo Entidad-Relación](https://github.com/Intelguasoft/imagenes-sistema-escolar/blob/master/diagrama-er/1.svg)

Los diagramas de ER se relacionan con los diagramas de estructura de datos (DSD), que se centran en las relaciones de los elementos dentro de las entidades, en lugar de las relaciones entre las entidades mismas. Los diagramas ER a menudo se combinan con los diagramas de flujo de datos (DFD), que trazan el flujo de la información para procesos o sistemas.

![Modelo Entidad-Relación de un colegio](https://github.com/Intelguasoft/imagenes-sistema-escolar/blob/master/diagrama-er/2.svg)

## Historia de los modelos entidad relación
![Peter Pin-Shan Chen](https://github.com/Intelguasoft/imagenes-sistema-escolar/blob/master/diagrama-er/peterchen.jpg) 

Peter Chen (también conocido como Peter Pin-Shan Chen) actualmente se desempeña como miembro de la facultad de la Universidad Carnegie Mellon ubicada en Pittsburgh y se le atribuye el desarrollo del modelo ER para el diseño de bases de datos en los 70. Mientras trabajaba como profesor adjunto en la Escuela de Administración y Dirección de Empresas Sloan del MIT, publicó un documento influyente en 1976 llamado "Modelo entidad-relación: hacia una visión unificada de los datos".

En un sentido más amplio, la representación de la interconexión de las cosas se remonta hasta, al menos, la Antigua Grecia, con los trabajos de Aristóteles, Sócrates y Platón. Se ha visto más recientemente en las obras del siglo XX y XIX de filósofos y lógicos, como Charles Sanders Peirce y Gottlob Frege.

![Charles Bachman](https://github.com/Intelguasoft/imagenes-sistema-escolar/blob/master/diagrama-er/2015_charlie_bachman.jpg)

En la década del 60 y 70, Charles Bachman (arriba) y A.P.G. Brown trabajaron con los primeros antecesores del enfoque de Chen. Bachman desarrolló un tipo de diagrama de estructura de datos que lleva su nombre: "el diagrama de Bachman". Brown publicó escritos sobre el modelado de los sistemas del mundo real. James Martin agregó mejoras al ERD. El trabajo de Chen, Bachman, Brown, Martin y otros también contribuyó al desarrollo del lenguaje unificado de modelado (UML), ampliamente utilizado en el diseño de software.

## Usos de los diagramas entidad-relación
* **Diseño de bases de datos:** los diagramas ER se usan para modelar y diseñar bases de datos relacionales, en términos de reglas de negocio y lógicas (en un modelo de datos lógicos) y en términos de la tecnología específica que se implementará (en un modelo de datos físicos). En ingeniería de software, un diagrama ER a menudo es un primer paso para determinar los requisitos de un proyecto de sistemas de información. También se usa más adelante para modelar una base de datos en particular o varias. Una base de datos relacional tiene una tabla relacional equivalente y puede expresarse así potencialmente, según sea necesario.

* **Solución de problemas de bases de datos:** los diagramas ER se usan para analizar las bases de datos existentes con el fin de hallar y resolver problemas de lógica o implementación. Al dibujar un diagrama se debería descubrir dónde está el problema.

* **Sistemas de información empresarial:** los diagramas se usan para diseñar o analizar las bases de datos relacionales empleadas en procesos de negocio. Cualquier proceso de negocio que utilice datos de campo relacionados con entidades, acciones e interacción puede beneficiarse potencialmente de una base de datos relacional. Puede simplificar procesos, revelar información de forma más sencilla y mejorar los resultados.

* **Reingeniería de procesos de negocio (BPR):** Los diagramas ER ayudan a analizar las bases de datos empleadas en la reingeniería de procesos de negocio y en el modelado de la configuración de una nueva base de datos.

* **Educación:** las bases de datos son el método actual de almacenamiento de información relacional para propósitos educativos y la posterior recuperación. Así, los diagramas ER pueden ser útiles para la planificación de esas estructuras de datos.

* **Investigación:** como hay muchas investigaciones centradas en los datos estructurados, los diagramas ER pueden desempeñar un papel fundamental en la configuración de bases de datos útiles para analizar los datos.

## Los componentes y las características de un diagrama ER
Los diagramas ER se componen de entidades, relaciones y atributos. También representan la cardinalidad, que define las relaciones en términos de números. Puedes ver un glosario a continuación:

### Entidad
Algo que se puede definir, como una persona, objeto, concepto u evento, que puede tener datos almacenados acerca de este. Piensa en las entidades como si fueran sustantivos. Por ejemplo: un cliente, estudiante, auto o producto. Por lo general se muestran como un rectángulo.
![Entity](https://github.com/Intelguasoft/imagenes-sistema-escolar/blob/master/diagrama-er/erd-symbols-01.svg)
