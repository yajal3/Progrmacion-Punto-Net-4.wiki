                                               **  DataGridView **

El control DataGridView está diseñado para ser una solución completa para mostrar datos tabulares con formularios de Windows
El control DataGridView facilita la definición del aspecto básico de las celdas y el formato de visualización de los valores de las celdas. La celda es la unidad fundamental de interacción para DataGridView. Todas las celdas derivan de la clase base DataGridViewCell. Cada celda dentro del control DataGridView puede tener su propio estilo, como el formato de texto, el color de fondo, el color de primer plano y la fuente. 

La clase DataGridView permite la personalización de celdas, filas, columnas y bordes mediante el uso de propiedades como DefaultCellStyle, ColumnHeadersDefaultCellStyle, CellBorderStyle y GridColor. 

              Procedimiento Enlazar datos al control DataGridView de formularios Windows Forms
El DataGridView control admite el modelo de enlace de datos de Windows Forms estándar, por lo que se puede enlazar a una variedad de orígenes de datos. 
Implementar un método para controlar los detalles de recuperación de los datos. El siguiente ejemplo de código implementa un GetData método que inicializa un SqlDataAdaptery lo usa para rellenar un DataTable. 
Para crear un GridView desde un objeto crearemos dos controles: un origen de datos (ObjectDataSource) y el GridView propiamente dicho.Pero si no tenemos nada en la página lo más fácil es arrastrar un GridView nuevo y él se encargará del ObjectDataSource y de vincularlos. 
                                          
                                                **BASE DE DATOS **
Conceptos generales:
-Es un conjunto de datos relacionados
-Representa algún aspecto del mundo real
-Es construida para un propósito específico

Database Management System (DBMS):
--Es un software especializado en gestión de bases de datos
--Permite a los usuarios crear y mantener una base de datos
Esquema de una BD:
--Describe la estructura de una BD
--Define sus tablas, sus campos en cada tabla y las relaciones entre cada campo y cada tabla
--Es estable
Instancia de una BD:
--Es el conjunto de datos almacenados en la BD en un cierto momento
--Es inestable
-- ACTORES --
--Administradores de la Base de Datos (DBA):
--Diseñadores de la Base de Datos:
--Usuarios finales:
--Analistas de Sistemas:
--Desarrolladores:

Ventajas al usar bases de datos
1- Permite el manejo de grandes volúmenes de datos
2- Permite una mejor organización de la información:
3- Seguridad y Recuperación ante fallas
4- Estandarización de modelos y lenguajes
                                  PROPIEDADES DE DBMS
Control global único de la BD
Separación entre esquema y aplicaciones:
Soporte a diferentes visiones de los datos:
Independencia de datos:
                              ARQUITECTURA EN 3 NIVELES
Nivel Externo
Nivel Lógico
Nivel Físico
                          ¿QUÉ ES UN SISTEMA DE GESTIÓN DE BASES DE DATOS?
Es un conjunto de programas que permite a los usuarios crear y mantener una BD.
Es un sistema de software de propósito general que facilita el proceso de:
					definir, 
					construir  
					manipular 
BD para diversas aplicaciones
----------Para Definir una BD hay que especificar:
Las estructuras.
Los tipos de datos.
Las restricciones de los datos que se almacenarán en ella.
------------Construir una BD
Es el proceso de guardar los datos mismos en algún medio de almacenamiento controlado por el SGBD.
----------En la manipulación de una BD intervienen funciones como:
Consultar la BD para obtener datos específicos. 
Actualizar la BD para reflejar cambios en el minimundo.
Generar informes a partir de los datos. 

                                   QUÉ ES UN SISTEMA DE BASE DE DATOS 
Comprende:
Los datos
el hardware en el que residen el software
                                   CARACTERÍSTICAS DEL ENFOQUE DE BD
Naturaleza autodescriptiva

El sistema no sólo contiene la BD, sino también una definición o descripción completa de la BD. 
Esta definición se almacena en el catálogo del sistema
El catálogo contiene información como:
la estructura de cada tabla,los tipos, el formato de almacenamiento, y las restricciones de los datos.
El catálogo es utilizado:
Por el SGBD por los usuarios de la BD que necesitan información sobre la estructura de la BD.

Abstracción de Datos
Independencia entre los programas y los datos
Independencia entre los programas y las operaciones
                                          MODELO DE DATOS
Es  un tipo de abstracción de los datos con que se obtiene esta representación conceptual.
En ellos intervienen conceptos lógicos como:
Los objetos
Sus propiedades
Sus interrelaciones
                                       CATEGORÍAS DE LOS MODELO DE DATOS 
!Modelos de datos de alto nivel o conceptuales!
Disponen de conceptos muy cercanos al modo como la generalidad de los usuarios percibe los datos.
!Modelos de  datos de representación o de implementación!
Disponen de conceptos que pueden ser entendidos por usuarios finales aunque no están demasiado alejados de la forma en que los datos se organizan dentro del computador.
!Modelos de datos de bajo nivel o físicos!
Proporcionan conceptos de detalles de cómo se almacenan los datos en el computador, al representar información como los formatos y ordenamiento de los registros y los caminos de acceso. 
                                      LENGUAJES DE BASES DE DATOS 
Los usuarios acceden a una base de datos por medio de proposiciones de alguna forma de Lenguaje de base de datos. 
Tales lenguajes reciben el nombre de lenguajes anfitriones.
Cada lenguaje anfitrión suele incluir un sublenguaje de datos (DSL) relacionado con los objetos y operaciones específicas de la BD.
Cada sublenguaje de datos es (en gral) una combinación de dos lenguajes:
Un lenguaje de  definición de datos (DDL),
Un lenguaje de manipulación de datos (DML)
EL DDL
Proporciona las facilidades para definir los objetos de la BD.
El DML
Proporciona las características necesarias para especificar el procedimiento que se va a ejecutar sobre los objetos de la BD.
ROLES DE PERSONAS EN UN SISTEMA DE BD
Administradores de BD (DBA) 
Se encarga de
Autorizar el acceso a la BD de coordinar y vigilar su empleo
Diseñadores de BD
Tienen la responsabilidad de comunicarse con todos los futuros usuarios de la BD, a fin de comprender sus necesidades, y de presentar un diseño que satisfaga esos requerimientos.
Usuarios
Son las personas que necesitan tener acceso a la BD para:
Consultarla, actualizarla y generar informes
Hay varias categorías de usuarios:
Usuarios esporádicos
Usuarios finales simples
Usuarios finales avanzados
Usuarios autónomos

                                  Modelo de datos
Una característica fundamental del enfoque de BD es que proporciona cierto nivel de abstracción de los datos al ocultar detalles de almacenamiento que la mayoría de los usuarios no necesitan conocer.
Un modelo de datos es
un conjunto de conceptos que pueden servir para describir la estructura de una BD (tipos de datos, los vínculos y las restricciones que deben cumplirse para esos datos).	
                               TIPOS DE DBMS
!!!!Según el Modelo de Datos:
Relacional
Orientado a Objetos
Otros

!!!Según el porte:
Desktop/mono-usuario
Servidor/multi-usuario

!!!Según la distribución de la BD:
Centralizado
Distribuido
Clasificación de modelos de datos
Según el nivel de abstracción:
--Conceptuales: 
Representan la realidad independientemente de cualquier implementación de la BD
Usados en la etapa de Análisis
--Lógicos:
Implementados en DBMSs
Usados en las etapas de Diseño e Implementación
--Físicos:
Implementación de las estructuras de datos
Lenguajes en ambientes BD
--Provistos por DBMS:
Definición de Esquema:
VDL (View Definition Language)
SDL (Storage Definition Language)
DDL (Data Definition Language)
Manipulación de la BD:
DML (Data Manipulation Language): Modificaciones en instancias 
QL (Query Language):  Subconjunto del DML, sólo para consultas
                                    INTERFACES EN AMBIENTES BD
Interfaces Gráficas de Consulta:
Se visualizan las estructuras en forma gráfica

Interfaces de Lenguaje Natural:
Se procesan frases y se traducen al QL

Interfaces para Administración:
Ambientes especializados
                          ARQUITECTURA DE UN SGBD
Objetivo:
Separar las aplicaciones del usuario y la base de datos física.













 

























