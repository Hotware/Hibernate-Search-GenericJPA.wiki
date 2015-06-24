This is a short introduction about how to use this project (as of 06/12/2015).

# Dependencies

To get everything to work, you will need these dependencies in your pom.xml in addition to your persistence dependencies.

	<dependency>
		<groupId>org.hibernate</groupId>
		<artifactId>hibernate-search-jpa</artifactId>
	</dependency>

	<!-- This is only needed in a Java EE environment -->
	<dependency>
		<groupId>org.hibernate</groupId>
		<artifactId>hibernate-search-ejb</artifactId>
	</dependency>

# Our Entities

Now, let's take a look at what standard Hibernate Search annotated entities would look like:

First our Game Entity:

	@Indexed
	@Entity
	@Table(name = "Game")
	public class Game {

		private Long id;
		private String title;
		private List<Vendor> vendors;
		
		public Game() {
			
		}

		public Game(String title) {
			this.title = title;
		}

		@Id
		@GeneratedValue
		public Long getId() {
			return id;
		}

		public void setId(Long id) {
			this.id = id;
		}

		@Field(store = Store.YES, index = Index.YES, analyze = Analyze.NO)
		@Column
		public String getTitle() {
			return title;
		}

		public void setTitle(String title) {
			this.title = title;
		}
		
		@IndexedEmbedded(includeEmbeddedObjectId = true, targetElement = Vendor.class)
		@OneToMany
		public List<Vendor> getVendors() {
			return vendors;
		}

		public void setVendors(List<Vendor> vendors) {
			this.vendors = vendors;
		}

	}

And the Vendor Entity:

	@Entity
	@Table(name = "Vendor")
	public class Vendor {
	 
		private Long id;
		private String name;
		private List<Game> games;
	 
		@Id
		@GeneratedValue
		public Long getId() {
			return id;
		}
	 
		public void setId(Long id) {
			this.id = id;
		}
	 
		@Column
		@Field(store = Store.YES, index = Index.YES, analyze = Analyze.NO)
		public String getName() {
			return name;
		}
	 
		public void setName(String name) {
			this.name = name;
		}
	 
		@ManyToOne(targetEntity = Game.class)
		@ContainedIn
		public List<Game> getGames() {
			return games;
		}
	 
		public void setGames(List<Game> games) {
			this.games = games;
		}
	 
	}

To get this to work properly in the current state of my Generic JPA version an additional @InIndex is needed at the class-level:

	@InIndex
	@Entity
	@Table(name = "Vendor")
	public class Vendor {
	//...
	}

	@InIndex
	@Indexed
	@Entity
	@Table(name = "Game")
	public class Game {
	//...
	}

This is a requirement when working with the general JPA specification as some implementors create subclasses for each Entity and Hibernate-Search needs to know which class in the hierarchy was the original one that was supposed to be in the Index.

# Updates classes

Next come the Updates classes. As of now the user has to create these on his own. These are needed so that the index is updated when the database changes. If you want to index everything manually these, are not needed.

	@Entity
	@Table(name = "GameUpdates")
	@Updates(tableName = "GameUpdates", originalTableName = "Game")
	public class GameUpdates {
	 
		@Id
		private Long id;
	 
		@IdFor(entityClass = Game.class, columns = "gameId", columnsInOriginal = "id")
		@Column
		private Long gameId;
	 
		@Event(column = "eventType")
		@Column
		private Integer eventType;
	 
		public Long getId() {
			return id;
		}
	 
		public void setId(Long id) {
			this.id = id;
		}
	 
		public Long getGameId() {
			return gameId;
		}
	 
		public void setGameId(Long gameId) {
			this.gameId = gameId;
		}
	 
		public Integer getEventType() {
			return eventType;
		}
	 
		public void setEventType(Integer eventType) {
			this.eventType = eventType;
		}
	 
	}

.

	@Entity
	@Table(name = "VendorUpdates")
	@Updates(tableName = "VendorUpdates", originalTableName = "Vendor")
	public class VendorUpdates {
	 
		@Id
		private Long id;
	 
		@IdFor(entityClass = Vendor.class, columns = "vendorId", columnsInOriginal = "id")
		@Column
		private Long vendorId;
	 
		@Event(column = "eventType")
		@Column
		private Integer eventType;
	 
		public Long getId() {
			return id;
		}
	 
		public void setId(Long id) {
			this.id = id;
		}
	 
		public Long getVendorId() {
			return vendorId;
		}
	 
		public void setVendorId(Long vendorId) {
			this.vendorId = vendorId;
		}
	 
		public Integer getEventType() {
			return eventType;
		}
	 
		public void setEventType(Integer eventType) {
			this.eventType = eventType;
		}
	 
	}

.

	@Entity
	@Table(name = "Game_VendorUpdates")
	@Updates(tableName = "Game_VendorUpdates", originalTableName = "Game_Vendor")
	public class GameVendorUpdates {
	 
		@Id
		private Long id;
	 
		@IdFor(entityClass = Game.class, columns = "gameId", columnsInOriginal = "game_ID")
		@Column
		private Long gameId;
		
		@IdFor(entityClass = Vendor.class, columns = "vendorId", columnsInOriginal = "vendors_ID")
		@Column
		private Long vendorId;
	 
		@Event(column = "eventType")
		@Column
		private Integer eventType;
	 
		public Long getId() {
			return id;
		}
	 
		public void setId(Long id) {
			this.id = id;
		}
	 
		public Long getGameId() {
			return gameId;
		}
	 
		public void setGameId(Long gameId) {
			this.gameId = gameId;
		}
	 
		public Integer getEventType() {
			return eventType;
		}
	 
		public void setEventType(Integer eventType) {
			this.eventType = eventType;
		}
	 
	}

Note that the user not only has to create a table for each Entity, but also one for each mapping table as well.

# Further setup:

## Java EE / EJB environment

If you are in an EE / EJB environment, additionally to the dependencies you only need a /META-INF/hsearch.properties file containing this:

	org.hibernate.search.genericjpa.searchfactory.triggerSource=org.hibernate.search.genericjpa.db.events.MySQLTriggerSQLStringSource
	org.hibernate.search.genericjpa.searchfactory.type=sql
	org.hibernate.search.genericjpa.searchfactory.batchSizeForUpdates=2
	org.hibernate.search.genericjpa.searchfactory.updateDelay=100
        #default is false
	org.hibernate.search.genericjpa.searchfactory.useJTATransactions=false
	org.hibernate.search.genericjpa.searchfactory.name=default

For *.useJTATransactions=true the JTA transaction manager (by default) is looked up via JNDI.

        #Wildfly
        org.hibernate.serach.genericjpa.searchfactory.transactionManagerProvider.jndi=java:jboss/TransactionManager
        #TomEE
        org.hibernate.serach.genericjpa.searchfactory.transactionManagerProvider.jndi=java:comp/TransactionManager
        #GlassFish
        org.hibernate.serach.genericjpa.searchfactory.transactionManagerProvider.jndi=java:appserver/TransactionManager

Current Limitations of the current Java EE module are:

- only one EntityManagerFactory is allowed. if you need more, please handle them yourself in a @Singleton & @Startup Bean.

## Java SE environment

	//this is just the process of starting the app up
	Properties properties = new Properties();
	properties.setProperty( "org.hibernate.search.genericjpa.searchfactory.triggerSource", MySQLTriggerSQLStringSource.class.getName() );
	properties.setProperty( "org.hibernate.search.genericjpa.searchfactory.type", "sql");
	
	//for normal usage this class is useless, this step is just needed to register
	//a Hibernate Search GenericJPA instance in system
	JPASearchFactory searchFactory = Setup.createUnmanagedSearchFactory( emf, properties, null );
	
	//in Java SE the user has to close this!
	searchFactory.close();

#Usage "samples"

For an existing database the user will have to index a manually for now (However: All data that is persisted AFTER the setup was done will be updated automatically):

	FullTextEntityManager fem = Search.getFullTextEntityManager( this.em );
	fem.beginSearchTransaction();
	Game newGame = new Game( "Legend of Zelda" );
	fem.index( newGame );
	fem.commitSearchTransaction();

Now that we have set all this up correctly, we can search just like with normal Hibernate Search ORM:

	FullTextEntityManager fem = Search.getFullTextEntityManager( this.em );
	FullTextQuery fullTextQuery = fem.createFullTextQuery( new TermQuery( new Term( "title", "Legend of Zelda" ) ), Game.class );
	List<Game> result = fullTextQuery.getResultList();