# DatabaseManager Class

This class allows the access and creation of databases.

## Class Information

Class declaration: 

```
public final class DatabaseManager
```

Known subclasses: `N/A`(Since the class is final).

Superclass: `java.lang.Object`

Implemented Interfaces: none

### Constructors

+ `public DatabaseManager()`

This constructor instantiates a DatabaseManager instance.

### Instance Methods

+ `public Database access(String path, String user, String password) throws Throwable`

This method allows access for a Specific Database given the credentials(Username and Password)

Throws:

- `Throwable` - When something went wrong

Returns: A `io.github.demnetwork.sjdb.Database` instance that represents the Database.

+ `public void createDatabase(String user, String password, String path) throws IOException`

This method creates a database and saves it into a file.

Throws:

- `IOException` - If the file already exists

Returns: N\A

### Inner Types

No Public Inner Types.





