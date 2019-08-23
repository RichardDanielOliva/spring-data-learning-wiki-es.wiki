## Object-Relational mapping (ORM)
#### El problema: Modelo fisico vs modelo logico.
La información de una aplicacion suele estar contenida en una base de datos (BD) cuyo esquema, por ejemplo, en BD relacionales la información se organiza en tablas, difiere del formato utilizado dentro del lenguaje de programación, En java, clases POJO. Para solucionar este problema surgen los ORM. 
En un modelo de BD relacional, un ORM mapea la información contenida en una tabla a una clase Java. Cada columna representara un atributo dentro de la clase y cada fila una instancia de la clase.

#### ORM con el estándar de Java
Los pasos a seguir, de acuerdo al Standard de Java son los siguientes

	1. Establecer la conexión, transacción.
	2. Realizar la sentencia SQL.
	3. Iterar sobre cada instancia.
	4. Extraer los campos necesarios de acuerdo a su tipo
	5. Mapear los atributos del objeto Java.
	6. Cerrar la conexión.
		6.a Para sentencias insert/update se debe commit o rollback la transacción.

Esta secuencia de pasos es repetitiva, por lo cual, surgen herramientas que permiten simplificar este proceso.

## Java Persistence API (JPA)

Ante el surgimiento de diversas soluciones como Hibernate, TopLink o IBASTIS, se hace necesario el establecimiento de un standard que sirva como punto de referencia y reúna las aquellas característica sobresaliente de cada modelo.

Java Persistence API representa el estándar oficial del patrón de mapeo objeto-relacional para Java SE y Java EE.

Para mayor información se puede visitar la visitar la [documentación oficial](https://www.oracle.com/technetwork/java/javaee/documentation/index.html) o [Wikipedia](https://es.wikipedia.org/wiki/Java_Persistence_API)

#### Implementaciones
* [Hibernate](https://es.wikipedia.org/wiki/Hibernate)
* [ObjectDB](https://es.wikipedia.org/wiki/ObjectDB)
* [TopLink](https://web.archive.org/web/20050910162737/http://www.oracle.com/technology/products/ias/toplink/index.html)
* [CocoBase](http://www.thoughtinc.com/)
* [EclipseLink](https://www.eclipse.org/eclipselink/)
* [OpenJPA](http://openjpa.apache.org/)
* Kodo
* [DataNucleus](http://www.datanucleus.org/), antes conocido como JPOX
* [Amber](http://www.caucho.com/resin-3.1/doc/amber.xtp)

## Plain Old Java Object (POJO) vs JavaBeam
https://es.wikipedia.org/wiki/Plain_Old_Java_Object
https://es.stackoverflow.com/questions/11418/cu%C3%A1l-es-la-diferencia-entre-un-pojo-y-un-bean-en-java