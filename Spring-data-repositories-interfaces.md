Mediante las interfaces que nos proporiciona Spring Data Repository se reduce significativamente la cantidad de codigo repetitivo que requiere la capa de persistencia de una aplicacion.

La interfaz central en Spring Data repository es Repository. Esta interfaz actua como  Ella recibe como parametros la entidad que va servir para mapear la base de datos y el wrapper que define el tipo de la clava primaria, id. Su func

Spring Data starts with a repository interface with two bounded type parameters. The first parameter is the entity type and ID is the type of the unique id of the entity. The repository interface is just a marker without any methods. CrudRepository extends from Repositoryand declares methods to create, update, read, and delete entities, and inherit the bounded type parameters. Both Repository and CrudRepository are packaged in com.springframework.data.repository. To declare a repository for your entity, declare a Java interface that extends from CrudRepository and provide the appropriate bounded type parameters.

