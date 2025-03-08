# SJDB Wiki

Welcome to the SJDB wiki!

This Wiki will guide you into how to use SJDB.

***Required acknowledgements***:

+ **Basic Java**: You'll need to learn Java to use the **SJDB API**.

+ **Java Reflection**(*Optional*): Learn this if you need to do advanced operations with the **SJDB API**.

If you need help installing SJDB [click here](https://github.com/DEMnetwork/SJDB/issues/1)

## Writting your first Program using SJDB

### Maven/Classpath

**This tutorial applies if you installed SJDB via Classpath or Maven methods**

Creating and accessing a Database:

```java
import io.github.demnetwork.sjdb.*

public class Main {
    public static void main(String[] args) {
        DatabaseManager mgr = new DatabaseManager(); // Creating a new Instance of SJDB
        try {
            mgr.createDatabase("username", "password", "path/to/newDatabase.sdb"); // Creating a new Database
        } catch (IOException e) {
            System.out.println("Unable to create Database: ");
            e.printStackTrace();
        }
        Database db = null;
        try {
            db = mgr.access("path/to/newDatabase.sdb", "username", "password");
        } catch (Throwable t) {
            System.out.println("Unable to access the Database");
            t.printStackTrace();
        }
        if (db != null) {
            System.out.println("\'Database.getRoot().toString()\' output: " + db.getRoot().toString());
        }
    }
}
```
