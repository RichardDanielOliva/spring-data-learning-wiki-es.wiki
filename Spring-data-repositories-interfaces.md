Mediante las interfaces que nos proporiciona Spring Data Repository se reduce significativamente la cantidad de codigo repetitivo que requiere la capa de persistencia de una aplicacion.

La interfaz central en Spring Data repository es Repository. Esta interfaz no contienen ningun metodo asociado y sirve simplemente para
definir los tipos asociados al repositorio. Para ello recibe como parametros la clase que sirve como entidad para el ORM y el wrapper que define el tipo de la clava primaria, id. Apartir de esta clase tenemos CrudRepository donde se declaron las operaciones CRUD. Tanto Repository como CrubRepository se encuentran en el paquete com.springframework.data.repository.

Como ejemplo, para declarar un repositorio para la entidad Book tendriamos:

```Java
public interface BookRepository extends CrudRepository<Noticia, Integer> {
// Spring Data implementa los métodos:
Noticia save(Noticia entity);
Optional<Noticia> findById(Integer id);
boolean existsById(Integer id);
Iterable<Noticia> findAll();
long count();
void deleteById(Integer id);
void deleteAll();
// Otros métodos ...
}

```

To declare a repository for your entity, declare a Java interface that extends from CrudRepository and provide the appropriate bounded type parameters.

