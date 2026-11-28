
# JPA SHARP

La clase SQLConection implementa una capa básica de acceso a datos en C# mediante ADO.NET (System.Data.SqlClient) para gestionar la conexión y ejecutar tanto consultas directas de Transact-SQL como procedimientos almacenados en una base de datos SQL Server.

Sus funciones principales se dividen en tres aspectos:

- Configuración y manejo de parámetros: Administra la cadena de conexión a través de la propiedad ConnectionString (inicializada en el constructor con una cadena fija hacia Azure SQL) y permite asignar parámetros de entrada mediante una lista de SqlParameter en la propiedad Parametros.

- Ejecución de operaciones de escritura: A través de las dos sobrecargas del método ExecuteNonQuery, abre la conexión, ejecuta instrucciones SQL o procedimientos almacenados que modifican datos (como INSERT, UPDATE o DELETE) y devuelve el número entero de filas afectadas.

- Ejecución de consultas de lectura: Incluye el método ExecuteQuery para ejecutar consultas SQL directas y cargar los resultados en un DataTable, además de los métodos ExecuteProcedure y ExecuteStoredProcedure para ejecutar procedimientos almacenados y retornar la información en un DataTable (primera tabla obtenida) o en un DataSet completo, garantizando el cierre de la conexión en el bloque finally de cada operación.


The SQLConnection class implements a basic data access layer in C# using ADO.NET (System.Data.SqlClient) to manage the connection and execute both direct Transact-SQL queries and stored procedures in an SQL Server database.

Its main functions are divided into three areas:

- Configuration and parameter handling: It manages the connection string through the ConnectionString property (initialized in the constructor with a fixed string pointing to Azure SQL) and allows input parameters to be assigned via a list of SqlParameter objects in the Parameters property.

- Execution of write operations: Through the two overloads of the ExecuteNonQuery method, it opens the connection, executes SQL statements or stored procedures that modify data (such as INSERT, UPDATE, or DELETE), and returns the integer number of affected rows.

- Executing read queries: This includes the ExecuteQuery method to execute direct SQL queries and load the results into a DataTable, as well as the ExecuteProcedure and ExecuteStoredProcedure methods to execute stored procedures and return the information in a DataTable (the first table returned) or in a complete DataSet, ensuring that the connection is closed in the finally block of each operation.




[![AGPL License](https://img.shields.io/badge/license-AGPL-blue.svg)](http://www.gnu.org/licenses/agpl-3.0)


## Support

For support, email 7oqtm9nhj@mozmail.com.

