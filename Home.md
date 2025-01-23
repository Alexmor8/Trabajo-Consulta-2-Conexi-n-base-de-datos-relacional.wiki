### Trabajo de consulta Conexión base de datos
<html>
<body>
<!--StartFragment-->
<h2><strong> 1. ¿Qué es JDBC y cuáles son sus componentes?</strong></h2>
<p><strong>JDBC (Java Database Connectivity)</strong> es una API de Java que permite a las aplicaciones Java conectarse y comunicarse con bases de datos relacionales de forma estándar. JDBC proporciona un conjunto de interfaces y clases que abstraen el acceso a diferentes sistemas de gestión de bases de datos (DBMS).</p>
<h3><strong>Componentes de JDBC</strong></h3><ol><li><strong>Driver Manager</strong>: Gestiona los controladores de base de datos y establece la conexión entre la aplicación y la base de datos.</li><li><strong>Driver</strong>: Un controlador específico que implementa la interfaz JDBC y permite la comunicación con una base de datos específica.</li><li><strong>Connection</strong>: Representa una conexión activa con la base de datos.</li><li><strong>Statement</strong>: Permite ejecutar consultas SQL (incluyendo <code>Statement</code>, <code>PreparedStatement</code> y <code>CallableStatement</code>).</li><li><strong>ResultSet</strong>: Representa los resultados de una consulta SQL y permite iterar sobre los datos obtenidos.</li><li><strong>SQLException</strong>: Clase utilizada para manejar errores relacionados con bases de datos.</li></ol><hr>
<h2><strong>2. Dos librerías de Scala para conectarse a bases de datos relacionales</strong></h2>
<h3><strong>Librerías</strong></h3><ol><li><strong>Slick</strong></li><li><strong>Doobie</strong></li></ol>
<h3><strong>Tabla de diferencias</strong>

![image](https://github.com/user-attachments/assets/85206478-1cbc-4f92-9efb-92c7521fd1c8)

<h2><strong>3. Cómo establecer una conexión a una base de datos relacional (MySQL)</strong></h2>
<h3><strong>Pasos</strong>
<h3><strong>Paso 1: Generar una base de datos en MySQL</strong>
<p>1. Ingresa a MySQL desde tu terminal o herramienta gráfica como MySQL Workbench.</p>
<p>2. Crea una base de datos y una tabla de prueba con datos iniciales:</p>

```sql
CREATE DATABASE test_db;
USE test_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    email VARCHAR(100)
);

INSERT INTO users (name, email) VALUES
('Alice', 'alice@example.com'),
('Bob', 'bob@example.com'),
('Charlie', 'charlie@example.com');

```

<h3><strong>Paso 2: Establecer conexión desde Scala
</strong>
<p>1. Agregar dependencias: Incluye las dependencias necesarias en tu archivo build.sbt.</p>

```scala
libraryDependencies ++= Seq(
  "mysql" % "mysql-connector-java" % "8.0.33", // Conector JDBC para MySQL
  "org.scalikejdbc" %% "scalikejdbc" % "4.0.0"  // Librería para conexión
)
```
<p>2. Código para conexión: Este ejemplo usa ScalikeJDBC, una librería sencilla y eficiente..</p>

```scala
import scalikejdbc._

object MySQLConnection {
  def main(args: Array[String]): Unit = {
    // Configuración de conexión
    Class.forName("com.mysql.cj.jdbc.Driver")
    ConnectionPool.singleton("jdbc:mysql://localhost:3306/test_db", "root", "password")

    // Inicializar la conexión
    implicit val session: DBSession = AutoSession

    // Consulta de prueba
    val users = sql"SELECT id, name, email FROM users".map(rs => (
      rs.int("id"),
      rs.string("name"),
      rs.string("email")
    )).list.apply()

    // Imprimir resultados
    users.foreach { case (id, name, email) =>
      println(s"ID: $id, Name: $name, Email: $email")
    }
  }
}
```
<p> - jdbc:mysql://localhost:3306/test_db: URL de conexión a la base de datos.</p>
<p> - root y password: Usuario y contraseña de MySQL. Sustitúyelos por los tuyos.</p>

</body>
</html>