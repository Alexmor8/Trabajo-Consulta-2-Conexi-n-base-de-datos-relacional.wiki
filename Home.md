### Trabajo de consulta Conexión base de datos
<html>
<body>
<!--StartFragment-->
<h2><strong> 1. ¿Qué es JDBC y cuáles son sus componentes?</strong></h2>
<p><strong>JDBC (Java Database Connectivity)</strong> es una API de Java que permite a las aplicaciones Java conectarse y comunicarse con bases de datos relacionales de forma estándar. JDBC proporciona un conjunto de interfaces y clases que abstraen el acceso a diferentes sistemas de gestión de bases de datos (DBMS).</p>
<h3><strong>Componentes de JDBC</strong></h3><ol><li><strong>Driver Manager</strong>: Gestiona los controladores de base de datos y establece la conexión entre la aplicación y la base de datos.</li><li><strong>Driver</strong>: Un controlador específico que implementa la interfaz JDBC y permite la comunicación con una base de datos específica.</li><li><strong>Connection</strong>: Representa una conexión activa con la base de datos.</li><li><strong>Statement</strong>: Permite ejecutar consultas SQL (incluyendo <code>Statement</code>, <code>PreparedStatement</code> y <code>CallableStatement</code>).</li><li><strong>ResultSet</strong>: Representa los resultados de una consulta SQL y permite iterar sobre los datos obtenidos.</li><li><strong>SQLException</strong>: Clase utilizada para manejar errores relacionados con bases de datos.</li></ol><hr><h2><strong>2. Dos librerías de Scala para conectarse a bases de datos relacionales</strong></h2><h3><strong>Librerías</strong></h3><ol><li><strong>Slick</strong></li><li><strong>Doobie</strong></li></ol><h3><strong>Tabla de diferencias</strong>

![image](https://github.com/user-attachments/assets/85206478-1cbc-4f92-9efb-92c7521fd1c8)



<!--EndFragment-->
</body>
</html>