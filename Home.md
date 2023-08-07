> # Database - Database Management System(DBMS)
= The collections of programs that enable the users to access the database and manipulate, retrieve data to the users.




> # Types of Database

1. **Relational Databases (RDBMS)**: Relational databases are based on the relational model and use tables to store data. They organize data into rows and columns, and relationships between tables are established using primary and foreign keys. Examples of relational database management systems (RDBMS) include Oracle, Microsoft SQL Server, MySQL, and PostgreSQL.

2. **Object-Oriented Databases (OODBMS)**: Object-oriented databases store data in the form of objects, which consist of attributes and methods. They are designed to work well with object-oriented programming languages and provide support for encapsulation, inheritance, and polymorphism. Some examples of object-oriented databases include MongoDB, Apache Cassandra, and db4o.

3. **Hierarchical Databases**: Hierarchical databases organize data in a tree-like structure with parent-child relationships. Each parent can have multiple children, but a child can have only one parent. IBM's Information Management System (IMS) is an example of a hierarchical database.

4. **Network Databases**: Network databases are similar to hierarchical databases but allow more flexible relationships between records. In a network database, records can have multiple parent and child records, forming a network-like structure. Integrated Data Store (IDS) is an example of a network database.

5. **NoSQL Databases**: NoSQL (Not Only SQL) databases provide a flexible and scalable approach to data storage and retrieval. They are designed to handle large volumes of unstructured, semi-structured, and rapidly changing data. NoSQL databases are often used in modern web applications, big data, and real-time analytics. Examples include MongoDB, Cassandra, Redis, and Couchbase.

6. **Columnar Databases**: Columnar databases store data in a column-oriented manner rather than the traditional row-based approach. This structure allows for faster query performance, compression benefits, and efficient handling of large datasets. Examples of columnar databases include Apache HBase, Vertica, and Google Bigtable.

7. **Time Series Databases**: Time series databases are optimized for storing and analyzing time-stamped or time-series data, such as sensor data, financial market data, or log files. They provide efficient storage and retrieval of time-based data and often include features for data aggregation, downsampling, and complex querying. Popular time series databases include InfluxDB, Prometheus, and TimescaleDB.

> # Relational Databases (RDBMS)

**Oracle**: Oracle Database is a robust and feature-rich RDBMS that has been widely used in enterprise environments for many years. It offers a comprehensive set of tools, high scalability, and advanced features for data security, availability, and performance. Oracle has its own programming language called PL/SQL and supports various operating systems. It is known for its reliability, but it can be more expensive compared to other options.

**Microsoft SQL Server**: SQL Server is Microsoft's relational database management system designed to run on the Windows operating system. It offers a range of editions, including the free Express edition and the more advanced Enterprise edition. SQL Server integrates well with other Microsoft products and technologies, making it a popular choice for organizations already using Microsoft infrastructure. It provides features like high availability, robust security, and easy integration with development tools like .NET.

**MySQL**: MySQL is an open-source RDBMS known for its simplicity, ease of use, and scalability. It is widely used in web applications and is often the default choice for small to medium-sized projects due to its lightweight nature. MySQL is compatible with various operating systems and supports multiple programming languages. It offers good performance and can handle a large number of concurrent connections. However, some advanced features found in enterprise-grade databases may be lacking in MySQL.

**PostgreSQL**: PostgreSQL, often referred to as Postgres, is an open-source RDBMS known for its reliability, stability, and extensibility. It provides advanced features, such as support for complex data types, full-text search, and geospatial data processing. PostgreSQL is highly customizable and has a strong focus on standards compliance. It has a vibrant community and offers a wide range of extensions and add-ons. PostgreSQL is suitable for both small and large-scale applications and is often chosen for its robustness and flexibility.

> # Software for Oracle


1. **Oracle Database Enterprise Edition (EE)**: This edition provides the most comprehensive set of features and capabilities. It includes advanced features like partitioning, real application clusters (RAC), data guard, advanced security, and more. Oracle Database Enterprise Edition is suitable for large-scale, mission-critical applications.

2. **Oracle Database Standard Edition (SE)**: This edition offers a subset of the features available in the Enterprise Edition. It provides core database functionality for smaller-scale applications and is typically less expensive than the Enterprise Edition.

3. **Oracle Database Express Edition (XE)**: Oracle XE is a free and lightweight edition designed for small-scale applications, development, and learning purposes. It has some limitations in terms of CPU usage, memory, and database size, but it still provides a reliable and functional Oracle Database environment.

4. **Oracle Database Cloud Service**: Oracle also offers cloud-based database services, such as Oracle Autonomous Database, which provides automated administration and self-patching capabilities. The cloud service options include Oracle Database as a Service (DBaaS) and Oracle Database on Oracle Cloud Infrastructure (OCI).

To access and use Oracle Database, you will typically need to download and install the Oracle Database software from the Oracle website. During installation, you will configure settings such as the installation directory, administrative credentials, and network connectivity. After installation, you can connect to the Oracle Database using SQL*Plus, SQL Developer, or other client tools provided by Oracle.


> # Database

* **What is Data?**
= Data means the information that we store somewhere to use later.
EG - If you type something in a notebook, it is data, or if you store something in a text file, or into an Excel spreadsheet, or into some other places like databases, they are all called `data`. Whatever information you store somewhere is called `Data`. 


For example, you are using your phones and using lots of applications. All your actions produce some data in some databases.
