# Databases

## Enhancement 3: Database Design

### Artifact: Mobile2App(CS-360 Mobile Inventory Management Application)

### In this enhancement I improved the application by expanding the local SQLite Database to support more inventory management functionality

## Key Improvements Include:

- Upgraded the database with a normalized categories table.
- Implemented foreign-key relationships between database tables.
- Implemented inventory transaction logging.
- Added indexes and relational JOIN queries.

## Course Outcomes

This enhancement demonstrates course outcomes 1, 3 and 4 through relational database design, data integrity, and improved record-keeping decision-making.

## Enhanced Artifact

[Databases Enhancement](InventoryAppHectorAlfaro_Enhancement_3.zip)

## Enhancement Narrative

### This artifact is an application for Android mobile platforms designed to track and manage inventory levels. This application was created in 2026 for CS-360: Mobile Architecture and Programming using the Java programming language and Android Studio. Initially, this application allowed users to create accounts, view inventory records, add new items, and adjust item quantities. Previously, I had added role-based permissions and authorization and input validations.
### I chose to enhance this item and include it in my ePortfolio because it allows me to showcase my skills and abilities in software programming and engineering, data structures and algorithms, and in the area focused on in this enhancement which is databases. This enhancement gave me the opportunity to showcase and improve my abilities in indexing, parameterized queries, CRUD operations, joins, and managing database schemas. I was able to improve on this artifact by creating new tables in the local database, connecting the inventory items to their respective categories using foreign keys. I also implemented a history table which stores the different transactions that occur including item quantity adjustments and the new quantities resulting.
### I met course outcomes I planned to meet since the beginning of this term and my outcome-coverage plan remains unchanged. The work I have completed demonstrates competence in the area of database design, implementation, and schema normalization. This enhancement demonstrates my ability to support organizational success by providing users with reliable inventory management solutions based on their roles. I was also able to leverage Java, Android Studio, and SQLite rather than using more complex tools to develop a convenient and practical application. Additionally, the role-based permissions implemented support a consideration for security, as well as logging to track transactions.
### As I was creating and improving this artifact I learned that improving a database isn’t as simple as adding a field or two to an existing table. It is often better to create and implement more than one table and create relationships between them without overcomplicating or duplicating information. Normalized categories have taught me how foreign keys can improve consistency and maintainability while indexes can improve queries of related records.
### The main challenge I faced in this enhancement was ensuring that quantity adjustments and history logging were accomplished in a single operation. I used a SQLite transaction so inventory updates and history log creation would both work, or neither and be rolled back. I used a join query to retrieve readable item name and usernames without storing duplicate names in the history table. Another challenge for me was debugging this feature as I had introduced misspellings in the already large files and had to go searching for them. These errors caused several runtime SQL exceptions however I was able to use Logcat to locate these errors which made me appreciate the importance of consistent and conventional naming practices, incremental development and testing, and interpreting exception messages. Through this enhancement I have gained a deeper understanding and appreciation of relational database design, data integrity and security, database transactions, schema migration and the importance of designing data solutions that are reliable and maintainable as an application grows.
