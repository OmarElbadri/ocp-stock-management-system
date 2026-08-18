# OCP Stock Management System

A desktop inventory and stock management application built in Java (Swing) during a technical internship at OCP Group's stock management department, Khouribga, Morocco.

## What it does

The application digitizes stock management for a warehouse/inventory operation, covering:

- **Product management (Produits)** track products, quantities, and stock levels
- **Supplier management (Fournisseurs)** maintain supplier records
- A desktop GUI (Swing) for day-to-day use by warehouse/stock staff, backed by a relational MySQL database

## Tech stack

- **Language:** Java 21
- **UI:** Java Swing (desktop GUI)
- **Database:** MySQL, accessed via JDBC
- **Build tool:** Maven
- **Architecture:** DAO pattern (`dao/`) separating data access from GUI (`gui/`) and models (`model/`)

## Project structure

```
├── pom.xml
├── stockdb.sql                        # Database schema + sample data
└── src/main/
    ├── java/org/example/
    │   ├── Main.java                    # Application entry point
    │   ├── db/
    │   │   └── DBConnection.java          # MySQL connection (config-driven)
    │   ├── dao/
    │   │   ├── ProduitDAO.java
    │   │   └── FournisseurDAO.java
    │   ├── model/
    │   │   ├── Produit.java
    │   │   └── Fournisseur.java
    │   └── gui/
    │       ├── ProduitFrame.java
    │       └── FournisseurFrame.java
    └── resources/
        └── config.properties.example    # Template for DB config
```

## Setup

1. Clone the repository
2. Create a MySQL database and import the schema:
   ```
   mysql -u your_user -p < stockdb.sql
   ```
   This creates the `stockdb` database with sample (fake) data included.
3. Copy `src/main/resources/config.properties.example` to `src/main/resources/config.properties` and fill in your database credentials:
   ```properties
   db.host=127.0.0.1
   db.port=3306
   db.name=stockdb
   db.user=your_mysql_user
   db.password=your_mysql_password
   ```
4. Open the project in VS Code with the Java Extension Pack installed (it will automatically detect `pom.xml` and resolve dependencies via Maven). Open `src/main/java/org/example/Main.java` and click the **Run** button above the `main` method to launch the app.

   (If you prefer the command line and have Maven installed, `mvn clean compile` followed by `mvn exec:java -Dexec.mainClass="org.example.Main"` also works, provided the exec plugin is configured.)

## Author

Omar El Badri Computer Engineering student.