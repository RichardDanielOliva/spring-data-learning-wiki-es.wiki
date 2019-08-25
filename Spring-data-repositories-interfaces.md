Mediante las interfaces que nos proporiciona Spring Data Repository se reduce significativamente la cantidad de codigo repetitivo que requiere la capa de persistencia de una aplicacion.

La interfaz central en Spring Data repository es Repository. Esta interfaz actua como  Ella recibe como parametros la entidad que va servir para mapear la base de datos y el wrapper que define el tipo de la clava primaria, id. Su func

The central interface in Spring Data repository abstraction is Repository (probably not that much of a surprise). It takes the the domain class to manage as well as the id type of the domain class as type arguments. This interface acts primarily as a marker interface to capture the types to work with and to help you to discover interfaces that extend this one. 