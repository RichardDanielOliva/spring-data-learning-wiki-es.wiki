En JPA, las clases Entities nos permite manipular la base de datos a través de objetos. Estas clases tienen como objetivo almacenar la informacion que va ser mapeada desde una tabla de la base de datos. Para ello, los entities se representan como clases POJO’s (Plain Old Java Objects).

En general, el mapeo ORM se apoya en la Programacion Orientada Aspecto atraves de anotaciones en las clases Entities. Dichas anotaciones brindan los metadatos necesarios para poder por relacionar las clases con el esquema de una base de datos. Por ejemplo, en una BD relacional, se relacionan las tablas y las propiedades contra las columnas. 

Para describir adecuadamente el funcionamiento de las anotaciones en las clases Entities, vamos a tomar  las siguientes dos clases como ejemplos:

```java
@Entity
@Table(name="books")
public class Book {
	@Id
        @Column(name="book_id")
	@GeneratedValue(strategy=GenerationType.SEQUENCE)
	private int id;
	private String title;
        @Column(name="publication_date", length=250, nullable=false)
	private Date publicationDate;
        @Column(name="isbn_13",length=250,nullable=false)
	private long isbn;

	@ManyToOne (cascade = CascadeType.PERSIST)
	@JoinColumn(name="idpublisher")
	private Publisher publisher;
	
	@ManyToMany(cascade = {
	        CascadeType.MERGE 
	    }, fetch = FetchType.EAGER)
	@JoinTable(
			name = "writebook", 
			joinColumns = @JoinColumn(name = "idbook"), 
			inverseJoinColumns = @JoinColumn(name = "idauthor")
			)
	private Set<Author> authors;

      // setter and getter
   }
```
```java
@Entity
@Table(name="authors")
public class Author {
	
	@Id
        @Column(name="author_id")
	@GeneratedValue(strategy = GenerationType.SEQUENCE)
	private int id;
	private String shortBiography;
        @Embedded
        private Person attendee;
	@Transient
	private String fullNameAuthor;
	@ManyToMany(mappedBy = "authors", fetch = FetchType.EAGER)
	private Set<Book> books;

  // setter and getter
}
```

Cada clase debe ser anotada con @Entity. @Table especifica el nombre de la tabla que sera mapeada. Cada clase debera tener un unico identificador cuyo atributo tendra @Id. La anotacion @Generatedvalue le indica a JPA como debera ser obtenido el id al persistir.

La anotacion @Column permite relacionar cada atributo con el nombre de la columa de una tabla. Se puede omitir esta anotacion si el atributo mapea con un campo de una tabla y tienen el mismo nombre.

Para manipular las relaciones entre tabla primero debemos pensar en el tipo de relacion que tendremos. El aspecto @join permite declarar una relacion logica entre las clases Autor y Libro. @ManyToMany representa la cardinalidad, donde cada autor tendra un libro. Mediante el parametro de fetch indicamos cuando sera cagada la informacion en cada instancia de la clase y mediante cascade como manejar los cambios realizados.




