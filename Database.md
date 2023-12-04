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

## Others

* MySQL and MS SQL are: Licensing and Pricing: MySQL is an open-source database, generally free to use, while MS SQL Server is a commercial product with a variety of licensing options.

* Oracle SQL is designed to be large-scale and can support large quantities of data. MySQL does not support data partitioning and only works with static systems. Oracle SQL, however, supports data partitioning. It can also work with both static and dynamic systems.

* MySQL and Oracle SQL are both RDBMSs (relational database management systems) owned by Oracle Corporation. MySQL is built to be primarily free and open-source, while Oracle is primarily built to be commercial and paid. MySQL is also more customizable than Oracle which is because Oracle is a finished product.

> # What are the 5 database names?
MySQL, Oracle, PostgreSQL, Microsoft SQL Server, MongoDB, Redis, Elasticsearch, Cassandra, MariaDB, IBM Db2.

![image](https://github.com/DhrupalCS/Database/assets/138115821/05763fef-8482-4ecf-9ed9-9146d12003d0)

> # Relational or SQL databases
* A relational database management system (RDBMS) is an information repository that organizes data into tables consisting of rows (records) and columns (attributes that contain the properties of these records). Each table represents a relation, and the rows (also called tuples) hold individual records within that relation. RDBMSs have a predefined schema with a strict structure and clear dependencies between different data points.

* So tables in relational databases are connected to other tables through primary key or foreign key relationships. A primary key is a unique identifier for each record in a table, ensuring that no two records have the same value for that specific column or set of columns. On the other hand, a foreign key is a column or a set of columns in one table that refers to the primary key in another table, establishing a link between them.

* Despite these connections between tables, the term relational in relational database systems comes from the mathematical concept of relations. [Dr. Edgar F. Codd](https://en.wikipedia.org/wiki/Edgar_F._Codd) proposed this idea as a new way to organize and manage data using principles from mathematics in his seminal paper ["A Relational Model of Data for Large Shared Data Banks,"](https://www.seas.upenn.edu/~zives/03f/cis550/codd.pdf) published in 1970.

* The second name of such systems is SQL databases. This is because Structured Query Language (SQL) is used to communicate with and manage these databases.

* **Scalability**. Relational databases usually scale vertically, meaning data lives on a single server, and scaling is done by adding more computer (CPU, GPU, and RAM) power to that one server. However, switching from smaller to bigger machines often involves downtime. Scaling an SQL database between multiple servers (horizontal scaling) can be challenging as it requires data structure changes and additional engineering efforts.

* **Performance**. Relational databases perform well with intensive read/write operations on small to medium datasets. They also offer improved speed of data retrieval by adding indexes to data fields to query and join tables. However, the performance may suffer when the amount of data and user requests grows.

* **Security**. Due to the integrated structure and data storage system, SQL databases don’t require much engineering effort to render them well-protected. They are a good choice for building and supporting complex software solutions, where any interaction has a range of consequences. One of the SQL fundamentals is ACID compliance (Atomicity, Consistency, Isolation, Durability). ACID-compliance is a preferred option if you build, for instance, eCommerce or financial applications, where database integrity is critical.

> # Non-relational or NoSQL databases
* A non-relational or non-tabular database uses different data models for storing, managing, and accessing data. The most common data models are

* **document-oriented** — to store, retrieve, and manage data such as JSON documents;
* **key-value** — to represent data as a collection of key-value pairs, where keys are unique strings having corresponding data values;
* **graph** — to store data in the node-edge-node structure where nodes are data points and edges are their relationships; and
* **wide-column** — to store data in the tabular format with flexible columns, meaning they can vary from row to row in the same table.
* As these databases aren’t limited to a table structure, they are called NoSQL. They allow for storing [unstructured data](https://www.altexsoft.com/blog/unstructured-data/) such as texts, photos, videos, PDF files, and a bunch of other formats. Data is simple to query but isn’t always classified into rows and columns as in a relational database.

* **Scalability**. When the number of data and requests increases, non-relational or NoSQL databases are usually scaled horizontally by adding more servers to the pool. They share data between various servers where each contains only a part of the data, decreasing the request-per-second rate in each server.

* **Performance**. Non-relational databases are known for their high performance: They have a distributed design, which lowers the performance load on the system and provides a large number of users with simultaneous access. Such databases can store unlimited data sets that come in all types and shapes. They are also quite flexible when it comes to changing data types.

* **Security**. Unlike relational systems, NoSQL databases have weak security, making them a major concern for many infrastructures. While they may provide ACID guarantees, they are typically available within the scope of one database partition. However, some DBMSs offer advanced security features that meet strict security and compliance standards.

* Since NoSQL databases allow for reserving various data types together and scaling across multiple servers, their never-decreasing popularity is understandable Also, NoSQL databases can be highly advantageous when it comes to [building an MVP](https://www.altexsoft.com/blog/business/minimum-viable-product-types-methods-and-building-stages/). They don’t require pre-deployment preparations, making quick, time-lag-free updates to the data structure easier.

* So what are the most commonly used database systems in SQL and NoSQL? What are their main advantages and disadvantages, and how should businesses use them? Let’s take a deeper look.

* Below, we’ll discuss the following list of SQL databases:

1. MySQL
2. MariaDB
3. Oracle
4. PostgreSQL
5. MSSQL
6. SQLite

* and will complement it with such NoSQL databases as:

1. MongoDB
2. Redis
3. Cassandra
4. Elasticsearch
5. Firebase
6. Amazon DynamoDB

* The screenshot below reflects the popularity of these and a few other databases.

![image](https://github.com/DhrupalCS/Database/assets/138115821/32321b49-2f13-4e83-8ae2-e2bacc8d2c9b)

* While more detailed descriptions of the aforementioned databases await you further in the post, the table here provides a quick-look comparison against key criteria.

![image](https://github.com/DhrupalCS/Database/assets/138115821/507a1340-c97b-41ef-836f-28fe2054bcc8)

## MySQL

* [MySQL](https://www.mysql.com/) is one of the most popular relational database systems. Originally an open-source solution, MySQL is now owned by Oracle Corporation. Today, MySQL is a pillar of LAMP application software. That means it’s a part of Linux, Apache, MySQL, and Perl/PHP/[Python](https://www.altexsoft.com/blog/python-pros-and-cons/) stack. Having C and C++ under the hood, MySQL works well with such system platforms as Windows, Linux, MacOS, IRIX, and others.

### **Pros of MySQL**

**Free installation.** The community edition of MySQL is free to download. With a basic set of tools for individual use, [MySQL community edition](https://dev.mysql.com/downloads/) is a good option, to begin with. Of course, there are other, prepaid versions for [Enterprise](https://www.mysql.com/products/enterprise/) or [Cluster](https://www.mysql.com/downloads/clustercge/) purposes with richer functionality. Nevertheless, if your company is too small to pay for one of them, the free-to-download model is the most suitable for a fresh start.

**Simple syntax and mild complexity.** MySQL’s structure and style are very plain. Developers even consider MySQL a database with a human-like language. MySQL is often used in tandem with the PHP programming language. Because they share a gentle learning curve, it’s much easier to form a team to manage your database. Also, MySQL is easy to use. For instance, most of the tasks can be executed right in the command line, reducing development steps.

**Cloud compatibility.** Business-oriented by nature and originally developed for the web, MySQL is supported by the most popular cloud providers. It’s available on leading platforms like Amazon, Microsoft, and others. This makes MySQL even more attractive and gives businesses room for growth.




