JPA

@Entity: on a class

@Table(name = "tableName"): on a class

@Id: on a property (most of the time `Long id;`)

@GenerateValue(strategy = GenerationType.IDENTITY)
  where GenerationType = {AUTO, SEQUENCE, TABLE, IDENTITY}

Relationships between properties:
@OneToOne
@OneToMany
@ManyToOne
@ManyToMany