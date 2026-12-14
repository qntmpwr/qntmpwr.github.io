# Data Structures and Algorithms

## Enhancement 2

### Artifact: Mobile2App (CS-360 Mobile Inventory Management Application)

### In this enhancement, I improved the inventory management application developed for CS-360 by designing and implementing a priority-scoring algorithm and priority queue to identify items items in need of restocking.

## Key Improvements include:

- Creating a dedicated class representing inventory items.
- Designed an algorithm to calculate restocking priority.
- Implemented a priority queue to organize and prioritize low-stock items.
- Improved modularity by separating and isolating algorithm logic.

## Course Outcomes

This enhancement demonstrates Course Outcomes 3 and 4 through algorithm design, data structure selection and implementation, and implementing a practical solution for data management. 

## Enhanced Artifact

### [Download the Algorithms and Data Structures Project](InventoryAppHectorAlfaro_Enhancement_3.zip)

## Enhancement Narrative

### This artifact is an application for Android mobile platforms designed to track and manage inventory levels. This application was created in 2026 for CS-360: Mobile Architecture and Programming using the Java programming language and Android Studio. Initially, this application allowed users to create accounts, view inventory records, add new items, and adjust item quantities. Previously, I had added role-based permissions and authorization and input validations.
### I chose to enhance this item and include it in my ePortfolio because it allows me to showcase my skills and abilities in software programming and engineering, database administration and design, and in the area focused on in this enhancement which is algorithms and data structures. This artifact is greatly improved with the latest updates in that it can calculate the priority of items that are in need of restocking, which allows users and organizations to keep up with operational demands.
### I met the course outcomes I planned to meet since the beginning of this term and my outcome-coverage plan remains unchanged. The work I have completed demonstrates a competence in the area of data structures and selection, evaluation of technical trade-offs, and algorithm design and implementation.
### As I was creating and improving this artifact I became more aware and considerate of the importance of choosing the best data structure for the requirements of the users and the need to include code and algorithms that are as lightweight and efficient as possible. The main challenge I faced in this enhancement was devising a method for calculating priority scores. To accomplish this I needed to ensure that only low-stock or out-of-stock items were included in the priority queue and that essential items were given a higher score should they be below their minimum-stock threshold. I assigned these essential items with an attribute that would give them bonus priority points so that they would appear higher on the list than non-essential items, even if those have a quantity of 0.
### Implementing the priority algorithm and updating the database to allow for efficient and accurate sorting also proved challenging, as the preexisting code was not optimized for these new functions. I created two new classes (InventoryItem and StockPriorityManager) to implement the new algorithm rather than include it in GridActivity.java to make the app even more modular than it was originally. The database needed to be migrated to allow new fields for each item to be added while keeping records from the previous database intact. Through this I gained a deeper understanding of including compute-efficient algorithms and pairing the code with a well-thought out database.
