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

---

## 7. Conclusion

Phase III focused on creating and preparing a dedicated Oracle Pluggable Database environment. Phase IV focused on designing the relational database, creating and populating tables, implementing constraints, establishing relationships, creating indexes and views, and validating the loaded data.

The resulting database provides a structured foundation for the next stages of HarvestGuard development, including PL/SQL procedures, functions, packages, and post-harvest loss analysis.


## 8. Academic Integrity

This repository contains the database design, SQL scripts, documentation, and implementation evidence developed for the HarvestGuard academic project.

All documented database objects, implementation details, and results should correspond to the actual work and evidence included in the repository.


**Project:** HarvestGuard  
**Student:** Umwali Deborah  
**Student ID:** 20252SEN361  
**Course:** INSY 8311 – Database Development with PL/SQL
