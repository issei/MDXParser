# QueryMDX: Java MDX-like Query Engine

A simple Java library for executing MDX-like (Multidimensional Expressions) queries against relational databases. It uses a plugin-based architecture to allow for extensibility and support for different database systems and query syntaxes.

## Features

*   **MDX-like Syntax:** Provides an abstraction layer to write data analysis queries.
*   **Plugin Architecture:** Easily extend the engine to support new database systems or custom logic by implementing the `PluginInterface`.
*   **Metadata Extraction:** Retrieve metadata about query columns, parameters, and potential errors.
*   **Database Agnostic:** The core library is database-agnostic. The included `DashboardPlugin` provides an example of how to implement it for specific databases like Oracle or MySQL.

## Usage

### Prerequisites

You need to have a JDBC driver for your target database in the classpath.

### Executing a Query

Here is an example of how to configure the `QueryMDX` engine and execute a query. This example uses the included `DashboardPlugin`.

```java
import java.sql.Date;
import java.text.SimpleDateFormat;
import java.util.LinkedList;
import java.util.List;
import br.com.issei.mdx.QueryMDX;
import br.com.issei.mdx.entity.PluginRecord;
import br.com.issei.mdx.exception.PluginException;
import br.com.issei.mdx.plugin.DashboardPlugin;
import br.com.issei.mdx.plugin.PluginInterface;

public class ExampleQuery {

    public static void main(String[] args) {
        SimpleDateFormat format = new SimpleDateFormat("yyyy/MM/dd");

        // Database connection details
        String DRIVER = "oracle.jdbc.driver.OracleDriver";
        String URL = "jdbc:oracle:thin:@localhost:1521:XE";
        String USER = "dashboard";
        String PASSWORD = "dashboard";
        String SCHEMA = "dashboard";

        // The MDX-like query
        String expression = " SELECT { [assigned_Group as 'GRUPO'].[operational_Tier_1].[assignee].1 as 'QTDE' } ON 0  " +
                            " FROM INCIDENTE " +
                            " WHERE SUBMIT_DATE >= ? and SUBMIT_DATE <= ? and assigned_Group is not null and assignee is not null ";

        // Instantiate the plugin
        PluginInterface plugin = new DashboardPlugin();

        // Set query parameters
        LinkedList<Object> parametersValues = new LinkedList<>();
        try {
            parametersValues.add(new Date(format.parse("2013/01/01").getTime()));
            parametersValues.add(new Date(format.parse("2013/12/31").getTime()));

            // Initialize and execute the query
            QueryMDX util = new QueryMDX(DRIVER, URL, USER, PASSWORD, SCHEMA, plugin, expression, parametersValues);
            List<PluginRecord> resp = util.execute();

            // Process results
            for (PluginRecord rec : resp) {
                rec.printAll();
            }

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

### Retrieving Metadata

You can also use the library to get metadata about the query structure without executing it.

```java
import br.com.issei.mdx.metadata.ColumnMetaData;
import br.com.issei.mdx.metadata.ParameterMetaData;
import br.com.issei.mdx.plugin.DashboardPlugin;
import br.com.issei.mdx.plugin.PluginInterface;
import java.util.Properties;

public class ExampleMetadata {

    public static void main(String[] args) {
        // Plugin and database properties
        PluginInterface plugin = new DashboardPlugin();
        Properties prop = new Properties();
        prop.setProperty("driver", "com.mysql.jdbc.Driver");
        prop.setProperty("URL", "jdbc:mysql://localhost:3307/dashboard");
        prop.setProperty("user", "root");
        prop.setProperty("password", "indra");
        prop.setProperty("schema", "dashboard");

        try {
            plugin.setProperties(prop);
            plugin.setExpression(" SELECT { [assigned_Group as 'GRUPO'].[assignee].1 as 'TEMPO' } ON 0  " +
                                 " FROM INCIDENTE " +
                                 " WHERE SUBMIT_DATE >= ? and SUBMIT_DATE <= ? ");

            // Get Column Metadata
            ColumnMetaData[] cols = plugin.getColumnsMetaData();
            System.out.println("--- Columns ---");
            for (ColumnMetaData col : cols) {
                System.out.println("Code: " + col.getCode() + ", Alias: " + col.getAlias() + ", Type: " + col.getType());
            }

            // Get Parameter Metadata
            ParameterMetaData[] params = plugin.getParametersMetaData();
            System.out.println("\n--- Parameters ---");
            for (ParameterMetaData param : params) {
                System.out.println("Alias: " + param.getAlias() + ", Type: " + param.getType());
            }

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

## Core Concepts

### `QueryMDX`
The main entry point for the library. This class is a facade that simplifies the interaction with the plugin system. You configure it with your database connection, query, and a plugin instance.

### `PluginInterface`
The heart of the library's extensibility. To support a new query language or database, you create a class that implements this interface. The interface defines methods for:
-   Receiving database properties and query expressions.
-   Executing the query.
-   Providing metadata about columns, parameters, and errors.

The `DashboardPlugin` included in this project is the reference implementation.
