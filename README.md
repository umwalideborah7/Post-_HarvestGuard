# HarvestGuard – Post-Harvest Loss Monitoring System

**Project:** HarvestGuard  
**Student:** Umwali Deborah  
**Student ID:** 20252SEN361  
**Course:** INSY 8311 – Database Development with PL/SQL

## 1. Project Overview

HarvestGuard is a database project designed to support the monitoring and management of post-harvest crop losses. The system focuses on recording and organizing information about agricultural production, farmers, plots, crops, storage facilities, and crop losses across different stages of the agricultural supply chain.

The project considers five major stages where post-harvest losses can occur:

- Transportation
- Storage
- Processing
- Packaging
- Sales

The system uses agricultural production data from Rwanda to establish a structured database that can support the identification, recording, and analysis of crop losses.

### Project Objectives

- Develop a structured relational database for managing agricultural production and post-harvest loss information.
- Organize raw agricultural data into related database tables.
- Reduce data redundancy through database normalization.
- Maintain data accuracy and consistency using database constraints.
- Improve data retrieval through indexes and views.
- Establish a reliable database foundation for further PL/SQL development.

---

## 2. Phase III – Database Creation

### 2.1 Objective

The objective of Phase III was to create and configure a dedicated Oracle Pluggable Database (PDB) for the HarvestGuard project. This provided an independent database environment for developing and managing the project's database objects.

### 2.2 Database Configuration

| Configuration | Details |
|---|---|
| Database Management System | Oracle Database 21c |
| PDB Name | MON_20252SEN361_DEBORAH_HG_DB |
| Project Schema | HG_DEBORAH_ADMIN |
| Project | HarvestGuard |
| Development Tool | Oracle SQL Developer |

### 2.3 Activities Performed

The following activities were carried out during this phase:

1. Created a dedicated Pluggable Database for HarvestGuard.
2. Opened the PDB for database operations.
3. Prepared the project database environment.
4. Prepared the project schema for database development.
5. Established the database environment used in Phase IV.

The PDB provides the foundation for creating tables, defining relationships, loading data, and implementing database objects.

### 2.4 Phase III Evidence

Screenshots and SQL scripts documenting the PDB creation and configuration are organized in the Phase III repository folder.

The evidence should include:

- PDB creation and configuration.
- PDB open status and saved state.
- Project administrator account and privileges.
- Data, index, and temporary tablespace configuration.

---<img width="176" height="133" alt="Deborah as an admin" src="https://github.com/user-attachments/assets/849b4c1a-b30b-4bfb-a295-3b7786c89d0a" />
<img width="406" height="47" alt="Admin and open status" src="https://github.com/user-attachments/assets/93cfb5c7-73d2-48ad-babd-c6a68e47b289" />
<img width="346" height="53" alt="Tablespace-size" src="https://github.com/user-attachments/assets/46d0c701-6bd9-48be-8bd3-8a5ac8c528d4" />
<img width="246" height="88" alt="Tablespace PDB" src="https://github.com/user-attachments/assets/1094cb66-278e-4cde-9e94-e1742f3e7c97" />
<img width="380" height="113" alt="PDB NAME" src="https://github.com/user-attachments/assets/994e14ce-ae5d-486c-934c-aa0d6533b93c" />


## 3. Phase IV – Tables and Data Loading

### 3.1 Objective

The objective of Phase IV was to design, create, populate, and validate the relational database tables required for HarvestGuard.

This phase involved transforming the agricultural production dataset into structured database tables while maintaining data integrity and minimizing redundancy.

### 3.2 Data Source

The project uses the agricultural production dataset 
[Rwa_raw_SeasonA2024_Production_1.csv](https://github.com/user-attachments/files/36324782/Rwa_raw_SeasonA2024_Production_1.csv)

The dataset was inspected and prepared before loading its information into the HarvestGuard database. A staging table was used to hold the imported source records before cleaning and transferring the data into the final relational tables.

### 3.3 Database Design and Normalization

The database was designed using relational database principles and normalization techniques.

The normalization process focused on:

- **First Normal Form (1NF):** Ensuring that attributes contain atomic values and that repeating groups are avoided.
- **Second Normal Form (2NF):** Ensuring that non-key attributes depend on the complete primary key.
- **Third Normal Form (3NF):** Removing transitive dependencies so that non-key attributes depend on the primary key.

Primary keys were used to uniquely identify records, while foreign keys were used to establish relationships between related tables.

### 3.4 Main Database Tables

The following tables form the main structure of the HarvestGuard database.

| No. | Table Name | Purpose |
|---:|---|---|
| 1 | FARMER` | Stores farmer information. |
| 2 | `PLOT` | Stores agricultural plot information. |
| 3 | `CROP` | Stores crop information. |
| 4 | `FARMER_CROP` | Connects farmers to the crops they produce. |
| 5 | `PLOT_CROP` | Connects agricultural plots to crops. |
| 6 | `LOSS_STAGE` | Stores the stages at which crop losses occur. |
| 7 | `LOSS_RECORD` | Stores recorded crop loss information. |
| 8 | `STORAGE_FACILITY` | Stores information about storage facilities. |

Additional lookup and reference tables support the classification of information and the relationships between the main entities.

### 3.5 Data Loading

Data loading was performed using a staging-and-transformation approach.

The main activities included:

1. Importing the raw CSV dataset into the staging table.
2. Inspecting the imported data for missing, inconsistent, or unsuitable values.
3. Cleaning and preparing the source records.
4. Creating and populating the parent tables before their dependent child tables.
5. Establishing relationships between the loaded records.
6. Checking the final table contents using SQL queries.

The following table presents the latest confirmed record counts.

| Table Name | Number of Records |
|---|---:|
| STG_HG_PRODUCTION | 39,330 |
| FARMER | 14,452 |
| PLOT | 17,506 |
| CROP | 79 |
| FARMER_CROP | 36,469 |
| PLOT_CROP | 39,319 |
| LOSS_STAGE | 5 |
| LOSS_RECORD | 3,935 |
| STORAGE_FACILITY | 4 |

### 3.6 Constraints and Data Integrity

Database constraints were implemented to maintain data accuracy, consistency, and reliability.

The following types of constraints were used:

| Constraint Type | Purpose |
|---|---|
| Primary Key (PK) | Uniquely identifies each record in a table. |
| Foreign Key (FK) | Maintains relationships between related tables. |
| Unique (UQ) | Prevents duplicate values where uniqueness is required. |
| Not Null | Ensures that required columns contain values. |
| Check (CK) | Restricts values according to specified conditions. |

Constraints were given meaningful names and validated to help prevent invalid records from being inserted into the database.

### 3.7 Referential Integrity

Foreign key relationships were implemented to maintain consistency between parent and child tables.

Referential integrity checks were performed to identify records that reference non-existing parent records.

The latest confirmed validation returned no orphan records.

### 3.8 Indexes

Indexes were created to improve query performance, especially when retrieving information through frequently searched columns and relationships between tables.

A total of 13 manually created non-unique indexes were included in the indexing work, in addition to indexes associated with primary key and unique constraints.

### 3.9 Database Views

Three database views were created to simplify data retrieval and reporting.

| View Name | Purpose |
|---|---|
| VW_CROP_READ_ONLY | Provides a read-only view of crop information. |
| VW_FARMER_PLOT_REPORT | Presents farmer and plot information for reporting. |
| VW_FARMER_PLOT_SUMMARY | Provides a summarized view of farmer and plot information. |

These views allow users to retrieve related information without repeatedly writing complex queries.

### 3.10 Validation and Testing

Validation was performed to ensure that the database tables, relationships, and database objects were correctly created and populated.

The following activities were carried out:

- Checking the number of records in the database tables.
- Checking foreign key relationships and identifying orphan records.
- Checking for duplicate farmer-crop, plot-crop, and loss-record combinations.
- Verifying that constraints were enabled and validated.
- Checking that indexes were valid.
- Confirming that the database views were created and could be queried.

The latest confirmed validation results are summarized below.

| Validation Activity | Result |
|---|---|
| Table record counts | Verified |
| Foreign key integrity | Passed |
| Orphan record checks | No orphan records found |
| Duplicate relationship checks | No duplicate combinations found |
| Constraint validation | Passed |
| Index validation | Passed |
| View validation | Passed |

---
<img width="184" height="65" alt="Duplicate record validation" src="https://github.com/user-attachments/assets/d2f58c51-3bb0-4f7c-94a8-2db7223d2928" />
<img width="188" height="119" alt="Foreign-key validation" src="https://github.com/user-attachments/assets/a25ff8e3-59e7-4b91-9e5b-7dd939881725" />
<img width="136" height="254" alt="Project tables" src="https://github.com/user-attachments/assets/aa2dca02-e1de-4474-9647-a3c957db70df" />

## 6. Challenges Encountered

Several challenges were encountered during the development of the HarvestGuard database.

- **Dataset understanding:** Understanding the structure of the raw agricultural dataset and identifying the correct meaning of its columns.
- **Data mapping:** Mapping source dataset attributes to the appropriate database tables and columns.
- **Database relationships:** Identifying the correct relationships between farmers, plots, and crops.
- **Data cleaning:** Handling missing and inconsistent values before loading records into the final tables.
- **Referential integrity:** Ensuring that foreign key values correspond to existing records in parent tables.
- **Database validation:** Checking constraints, indexes, views, and loaded records to ensure that the database works correctly.

These challenges were addressed through data inspection, SQL queries, database design improvements, and validation procedures.


## 7. Conclusion

Phase III focused on creating and preparing a dedicated Oracle Pluggable Database environment. Phase IV focused on designing the relational database, creating and populating tables, implementing constraints, establishing relationships, creating indexes and views, and validating the loaded data.

The resulting database provides a structured foundation for the next stages of HarvestGuard development, including PL/SQL procedures, functions, packages, and post-harvest loss analysis.


## 8. Academic Integrity

This repository contains the database design, SQL scripts, documentation, and implementation evidence developed for the HarvestGuard academic project.

All documented database objects, implementation details, and results should correspond to the actual work and evidence included in the repository.


# HarvestGuard – Phase V: PL/SQL Development

## Project Information

| Item | Details |
|---|---|
| **Project Name** | HarvestGuard |
| **Student Name** | Umwali Deborah |
| **Student ID** | 20252SEN361 |
| **Group** | [Insert Group] |
| **Course** | Database Development with PL/SQL |
| **Phase** | Phase V – PL/SQL Development |
| **Database** | Oracle Database 21c |

--- Phase v

## 1. Introduction

HarvestGuard is a database system designed to record, monitor, and analyse post-harvest crop losses. It focuses on losses that occur during different stages, including transportation, storage, processing, packaging, and sales.

Phase V focuses on developing the business logic of HarvestGuard using Oracle PL/SQL. This phase introduces procedures, functions, packages, explicit cursors, window functions, exception handling, and transaction management.

The main purpose is to make the database more reliable by placing important business rules and calculations directly inside Oracle Database.

## 2. Design Questions and Answers

### Question 1: Which business problem does each procedure and function solve, and why should this logic live in the database instead of the application?

HarvestGuard needs procedures and functions to manage crop harvest information and post-harvest loss records.

**Planned procedures**

| Procedure | Business problem it solves |
|---|---|
| PR_ADD_LOSS_RECORD | Records the quantity of crop lost at a particular post-harvest stage. |
| PR_UPDATE_HARVEST | Updates the total harvested quantity recorded for a farmer's crop. |
| PR_UPDATE_LOSS_RECORD | Corrects an existing loss quantity when an incorrect value has been entered. |
| PR_DELETE_LOSS_RECORD | Removes an incorrect loss record when deletion is authorised. |

**Planned functions**

| Function | Business problem it solves |
|---|---|
| FN_TOTAL_CROP_LOSS | Calculates the total quantity of crop lost by combining the recorded loss stages. |
| FN_LOSS_PERCENTAGE | Calculates the percentage of harvested crop that has been lost. |
| FN_CROP_TOTAL_HARVEST | Calculates the total harvested quantity recorded for a particular crop. |
| FN_FARMER_CROP_COUNT | Counts the number of crop records associated with a particular farmer. |

**Why should the logic live in the database?**

The business logic should be implemented in the database because:

- It helps maintain consistent calculations and validation rules.
- It reduces repeated code in different applications.
- It protects data integrity by validating information before changes are saved.
- Different applications can use the same database procedures and functions.
- It makes the system easier to maintain because important business rules are managed centrally.

### Question 2: How will the code keep working if the data type or size of a column changes?

HarvestGuard will use %TYPE and %ROWTYPE declarations instead of unnecessarily repeating data types.

- %TYPE allows a variable or parameter to inherit the data type of an existing table column.
- %ROWTYPE allows a variable to represent the structure of an entire table row.


If the column's data type or size changes, the declaration can automatically follow the column definition when the PL/SQL code is recompiled.

This approach reduces maintenance work and makes the code more flexible.

### Question 3: Which values may change in the future, and how will hardcoding be avoided?

Some values in HarvestGuard may change as the business requirements develop.

| Value that may change | How the system will handle it |
|---|---|
| Loss-stage names and identifiers | Retrieve them from the LOSS_STAGE table instead of assuming fixed identifiers. |
| Crop names | Retrieve crop information from the CROP table. |
| Crop categories | Retrieve category information from the CROP_CATEGORY table. |
| Harvest quantities | Read the values from the relevant harvest records. |
| Recorded loss quantities | Retrieve the values from the LOSS_RECORD table. |
| High-loss warning thresholds | Store configurable thresholds in a configuration table if the project requires them in the future. |

The system will use database tables and queries to retrieve changing values rather than unnecessarily writing fixed values directly into the PL/SQL code.

This makes HarvestGuard easier to update when new crops, loss stages, or business rules are introduced.

### Question 4: Which Oracle errors can each subprogram raise, and how will they be translated into user-friendly messages?

Errors may occur when users enter invalid information, request records that do not exist, or attempt to create duplicate records.

The system will use exception handling to prevent technical error messages from being the only feedback provided to users.

| Oracle error or exception | Possible situation in HarvestGuard | User-friendly message |
|---|---|---|
| NO_DATA_FOUND | A requested farmer, crop, or loss record does not exist. | The requested record could not be found. |
| TOO_MANY_ROWS | A query expected one record but returned more than one. | The requested information is not unique. |
| DUP_VAL_ON_INDEX | A duplicate loss-stage record is inserted for the same farmer-crop relationship. | A loss record for this crop and stage already exists. |
| ORA-02291 | A record references a parent record that does not exist. | The selected farmer, crop, or loss stage is invalid. |
| ORA-02290 | A value violates a database check constraint. | The entered value does not meet the required rules. |
| User-defined exception | A negative or missing loss quantity is submitted. | Please enter a valid loss quantity. |

Each procedure, function, and other PL/SQL subprogram will include appropriate exception handling.

For business-rule violations, the system can use RAISE_APPLICATION_ERROR to return meaningful messages.

### Question 5: Where should COMMIT happen: inside a procedure or in the calling program? Why?

In HarvestGuard, transaction control should generally be managed by the calling program rather than automatically committing inside every procedure.

This allows the calling program to decide whether a group of database operations should be saved or cancelled.

The following transaction commands will be used:

| Command | Purpose |
|---|---|
| COMMIT| Permanently saves the changes made during a transaction. |
| ROLLBACK | Cancels uncommitted changes. |
| SAVEPOINT | Creates a point within a transaction to which the system can roll back. |


The test will demonstrate that an unsuccessful or unwanted operation can be reversed without leaving unintended changes in the database.

This approach gives the application better control over data consistency and prevents procedures from committing changes too early.

### Question 6: What does each window-function result tell the business, and what decision can be made?

Window functions will help HarvestGuard analyse crop losses and identify patterns that may require attention.

The following analyses are planned:

| Window function | Business question | Business decision |
|---|---|---|
| `RANK()` | Which crops have the highest total recorded losses? | Identify crops that require more attention and improved handling. |
| `DENSE_RANK()` | Which farmers have the highest recorded losses? | Identify farmers who may need additional support or training. |
| `LAG()` | How does the loss quantity at one stage compare with the previous stage? | Identify stages where losses increase and investigate possible causes. |
| `SUM() OVER()` | What is the running total of losses across the post-harvest stages? | Understand how recorded losses accumulate throughout the process. |
| `AVG() OVER()` | How does a farmer's recorded loss compare with the average loss for the same crop? | Identify records that are above the crop's average loss level for further investigation. |

These analyses will help managers identify important loss patterns, compare performance, and make better decisions about reducing post-harvest losses.

### Question 7: How will you prove that every database object compiled without errors?

HarvestGuard will use Oracle data dictionary views to check the compilation status of its PL/SQL objects.

The USER_OBJECTS view will show whether procedures, functions, packages, and package bodies are valid.

**Query to check compilation status:**

sql
SELECT
    OBJECT_NAME,
    OBJECT_TYPE,
    STATUS
FROM USER_OBJECTS
WHERE OBJECT_TYPE IN (
    'PROCEDURE',
    'FUNCTION',
    'PACKAGE',
    'PACKAGE BODY'
)
ORDER BY OBJECT_TYPE, OBJECT_NAME;


Objects with a status of `VALID` have compiled successfully.

The `USER_ERRORS` view will be used to identify compilation errors.

**Query to check compilation errors:**

sql
SELECT
    NAME,
    TYPE,
    LINE,
    POSITION,
    TEXT
FROM USER_ERRORS
ORDER BY NAME, SEQUENCE;

If the query returns no rows, there are no compilation errors recorded for the current user's objects.

In addition, each procedure and function will be tested using normal, edge-case, and invalid inputs. Screenshots of the compilation checks and test results will be saved in the project's `screenshots/` folder.

### Question 8: What naming convention will be used for procedures, functions, packages, cursors, exceptions, parameters, and variables? Why?

HarvestGuard will use a consistent naming convention to make the PL/SQL code easier to read, understand, and maintain.

| Database object or identifier | Naming convention | Example |
|---|---|---|
| Procedures | `PR_` | `PR_ADD_LOSS_RECORD` |
| Functions | `FN_` | `FN_TOTAL_CROP_LOSS` |
| Packages | `PKG_` | `PKG_HARVESTGUARD` |
| Cursors | `CUR_` | `CUR_LOSS_RECORDS` |
| Exceptions | `EX_` | `EX_INVALID_QUANTITY` |
| Parameters | `P_` | `P_LOST_KG` |
| Variables | `V_` | `V_TOTAL_LOSS` |
| Constants | `C_` | `C_MAX_LOSS` |

Using these naming conventions will help distinguish different PL/SQL objects and identifiers. It will also improve readability and make future maintenance easier.


## 3. Planned PL/SQL Components

The following table summarises the main components that will be developed in Phase V.

| Component | Minimum planned quantity | Purpose |
|---|---:|---|
| Procedures | 4 | Insert, update, correct, and delete loss or harvest records. |
| Functions | 4 | Calculate losses, percentages, harvest totals, and farmer crop counts. |
| Package | 1 | Group related HarvestGuard procedures and functions. |
| Explicit cursor | 1 | Process multiple loss records and demonstrate cursor-based processing. |
| Window-function analyses | 5 | Analyse rankings, comparisons, averages, and running totals. |
| Exception handling | Every subprogram | Handle errors and provide meaningful messages. |
| Transaction tests | As required | Demonstrate `COMMIT`, `ROLLBACK`, and `SAVEPOINT`. |

The planned procedure parameters will demonstrate the three parameter modes required in PL/SQL:

| Parameter mode | Planned use |
|---|---|
| `IN` | Supplies information to a procedure, such as a farmer-crop ID or loss-stage ID. |
| `OUT` | Returns information from a procedure, such as an updated quantity or operation result. |
| `IN OUT` | Receives a value and returns its updated value, such as a corrected loss quantity. |

The final procedure and function definitions will use the actual column definitions in the Phase IV database.

## 4. Package Design

A package named `PKG_HARVESTGUARD` will be developed to group related procedures and functions.

The package will contain:

- Public procedures for managing harvest and loss records.
- Public functions for calculating and retrieving information.
- A private subprogram for internal validation or supporting calculations.

The private subprogram will only be accessible inside the package body. This helps keep internal operations separate from the functions and procedures that other database users need to call.

## 5. Explicit Cursor and Bulk Processing

An explicit cursor will be used to retrieve and process multiple loss records.

The cursor will help demonstrate how HarvestGuard can examine records individually and perform required processing.

Bulk processing techniques such as `BULK COLLECT` and `FORALL` will also be considered where appropriate.

Bulk processing can be faster than processing records one at a time because it reduces communication between the PL/SQL engine and the SQL engine, especially when handling large numbers of records.

## 6. Testing Strategy

Every procedure and function will be tested to confirm that it behaves correctly.

The tests will cover three main situations:

| Test category | Description | Expected result |
|---|---|---|
| Normal input | Valid values are supplied. | The operation completes successfully and produces the expected result. |
| Edge case | Values such as zero quantities, missing optional values, or boundary values are tested. | The system handles the values according to the defined business rules. |
| Invalid input | Invalid identifiers, negative quantities, or duplicate records are supplied. | The system rejects the invalid operation and displays an appropriate error message. |

The expected results will be compared with the actual results to confirm that the code works correctly.

A transaction rollback test will also be performed to prove that unsuccessful or unwanted changes do not remain in the database.

All tests will use appropriate test records and controlled transactions to avoid unintentionally changing valid project data.


Each SQL script will begin with a comment header containing the student's name, student ID, group, and project name.

## 8. Conclusion

Phase V will transform the HarvestGuard database from a collection of related tables into a system with reusable business logic and analytical capabilities.

Through procedures, functions, packages, cursors, window functions, exception handling, and transaction management, the project will support accurate loss recording, reliable calculations, and meaningful analysis.

The implementation will be tested to ensure that the database objects compile correctly, invalid data is handled appropriately, and transactions protect the integrity of HarvestGuard's records.

This phase will provide a strong foundation for managing and analysing post-harvest crop losses using Oracle PL/SQL.























