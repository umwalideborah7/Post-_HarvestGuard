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


## Phase II – Data Sourcing, Normalization and Logical Design

This section describes the raw data, its quality, and how it was normalized into Third Normal Form (3NF). Full details are in the files listed at the end of the section.

### 1. Dataset

| Item | Detail |
|---|---|
| Source | National Institute of Statistics of Rwanda (NISR), Ministry of Finance and Economic Planning |
| Survey | Rwanda Seasonal Agricultural Survey 2024 (Survey ID: RWA-NISR-SAS-2024-v01) |
| Source link | https://microdata.statistics.gov.rw/index.php/catalog/113 |
| File used | Rwa_raw_SeasonA2024_Production (page: https://microdata.statistics.gov.rw/index.php/catalog/113/datafile/F3) |
| Version | Version 0.1, edited anonymized dataset for public use (as described in the NISR catalog) |
| Licence | **** |
| Format | Plain text, tab-separated, values in quotes, file extension .csv (same data also available as .dta and .sav) |
| Size | 39,330 records, 95 columns; file size 19.2 MB (.csv) |
| Date collected | **. Survey interviews for this file were done between 14 January 2024 and 23 March 2024 |
| Coverage | All 30 districts and 5 provinces of Rwanda; 1,545 distinct survey segments; 79 crop names |

### 2. Data quality report (counts only; nothing fixed in Phase II)

**Duplicates and missing values**

| Check | Count |
|---|---|
| Exact duplicate rows | 0 |
| Duplicate rows on the key (segment, farmer, plot, crop) | 0 |
| Harvest and all loss columns blank | 4,981 rows |
| Gender blank | 794 rows |
| Age blank | 794 rows |
| Storage facility (`s2q37`) blank | 37,732 rows (only 1,598 filled) |

**Spelling and format problems**

| Check | Count |
|---|---|
| "Coperative" (should be "Cooperative") in the farmer-type labels | 794 rows |
| Farmer-type labels with a double space or a trailing comma | 794 rows |
| Stratum label "Agricultural land on hillside " with a trailing space | 32,374 rows |
| Crop names with leading or trailing spaces | 88 rows |
| "Other (specify)" crop labels written 7 different ways | 95 rows (free text filled in `s2q4_o` for 94) |
| Storage facility holding a number (12, 13 or 14) instead of a label | 3 rows |
| Crop name "Brocolli" (Broccoli) | 1 row |
| Crop name "Artemesia" (Artemisia) | 1 row |
| Crop name "Sun flower" (Sunflower) | 92 rows |
| Crop name "Water melon" (Watermelon) | 2 rows |
| Crop name "Jack Fruits" (Jackfruit) | 1 row |
| Crop name "Levendine" (spelling to be checked) | 1 row |
| Interview date `s5q12` stored as text (dd/mm/yyyy) | 39,330 rows |
| Values in `s5q12` that are not a valid dd/mm/yyyy date | 2 rows |

**Impossible, suspicious or conflicting values**

| Check | Count |
|---|---|
| Age under 15 | 8 rows |
| Age over 90 (maximum 104) | 139 rows |
| Negative storage loss (`s2q47`) | 142 rows |
| Plot area maximum 11,813,231 m² (median about 1,030 m²) | outlier to check |
| Same farmer with different gender | 18 farmers |
| Same farmer with different age | 68 farmers |
| Same farmer with different answer to "did the farmer respond him/herself" | 54 farmers |
| Same farmer and plot number with different plot area | 333 plots |
| Total lost (`s2q39`) different from the sum of the 10 stage columns | 8,069 rows |
| Sum of the 10 stage losses larger than harvest `s2q21` | 1,311 rows |
| Sum of the 10 stage losses larger than harvest `s2q22` | 223 rows |
| `s2q22` larger than `s2q21` (never smaller) | 21,447 of 34,349 answered rows |
| Loss values that differ across plot rows of the same farmer and crop | 0 of 1,928 farmer-crop groups with more than one plot |

### 3. Entities

| Entity | Comes from | What one row represents |
|---|---|---|
| PROVINCE | `s1q1` | One province |
| DISTRICT | `s1q2` | One district |
| SEGMENT | `Segment_ID` | One survey area |
| FARMER_TYPE | `s1q7` | One type of farmer |
| STRATUM | `s1q3` | One land stratum |
| FARMER | segment + `s1q4` + `s1q6` | One farmer (or large-scale farm) |
| PLOT | farmer + `s2q1` | One plot of one farmer |
| CROP_CATEGORY | `CropCategory` | One crop category |
| CROP | `s2q4` | One crop |
| PLOT_CROP | plot + crop | One crop grown on one plot (junction table) |
| FARMER_CROP | farmer + crop | One crop of one farmer for the season (the harvest batch) |
| STORAGE_FACILITY | `s2q37` | One type of storage facility |
| LOSS_STAGE | the ten loss columns `s2q41` to `s2q50` | One loss cause or stage |
| LOSS_RECORD | farmer-crop + loss stage | Kg lost for one farmer's crop at one loss stage |

### 4. Normalization steps

| Form | What changed | Dependency removed |
|---|---|---|
| UNF | One wide row per crop on a plot, with ten loss columns side by side | None yet. Problems: repeating group of loss columns, repeated farmer and location facts |
| 1NF | The ten loss columns became ten rows (one per loss type); one value per cell | **Repeating group** |
| 2NF | Farmer facts, plot facts, crop facts, plot harvest, farmer-crop totals, losses and loss descriptions moved to their own tables | **Partial dependencies** (columns that depended on only part of the key) |
| 3NF | Segment, district, province, crop category, farmer type, stratum, storage facility and loss stage became separate tables | **Transitive dependencies** (for example district to province, crop to category) |

### 5. Final 3NF tables

| Table | Primary key | Foreign keys | Other columns |
|---|---|---|---|
| PROVINCE | province_id | | province_name |
| DISTRICT | district_id | province_id | district_name |
| SEGMENT | segment_id (the survey `Segment_ID`) | district_id | |
| FARMER_TYPE | farmer_type_id | | label |
| STRATUM | stratum_id | | label |
| FARMER | farmer_id | segment_id, farmer_type_id, stratum_id | segment_farmer_no (`s1q4`), farmer_no (`s1q6`), gender, age |
| PLOT | plot_id | farmer_id | plot_no, area_sqm, interview_date |
| CROP_CATEGORY | category_id | | category_name |
| CROP | crop_id | category_id | crop_name |
| PLOT_CROP | plot_id + crop_id | plot_id, crop_id | harvest_kg |
| FARMER_CROP | farmer_crop_id (or farmer_id + crop_id) | farmer_id, crop_id, storage_facility_id | total_harvest_kg, reported_total_lost_kg |
| STORAGE_FACILITY | storage_facility_id | | label |
| LOSS_STAGE | loss_stage_id | | loss_code, description |
| LOSS_RECORD | farmer_crop_id + loss_stage_id | farmer_crop_id, loss_stage_id | lost_kg |

### 6. Relationships

| Parent (one side) | Child (many side) | Cardinality | Optionality (plain words) |
|---|---|---|---|
| PROVINCE | DISTRICT | 1 to many | A province has one or more districts; a district belongs to exactly one province |
| DISTRICT | SEGMENT | 1 to many | A district has one or more segments; a segment is in exactly one district |
| SEGMENT | FARMER | 1 to many | A segment has one or more farmers; a farmer belongs to exactly one segment |
| FARMER_TYPE | FARMER | 1 to many | A type can have zero or more farmers; a farmer has exactly one type |
| STRATUM | FARMER | 1 to many | A stratum can have zero or more farmers; a farmer has exactly one stratum |
| FARMER | PLOT | 1 to many | A farmer has one or more plots; a plot belongs to exactly one farmer |
| FARMER | FARMER_CROP | 1 to many | A farmer has one or more crop records; a crop record belongs to exactly one farmer |
| CROP_CATEGORY | CROP | 1 to many | A category has one or more crops; a crop is in exactly one category |
| CROP | FARMER_CROP | 1 to many | A crop can have zero or more farmer records; a record is for exactly one crop |
| STORAGE_FACILITY | FARMER_CROP | 1 to many | A facility type can have zero or more crop records; a crop record has zero or one facility type |
| PLOT | PLOT_CROP | 1 to many | A plot holds one or more crops; each row belongs to exactly one plot |
| CROP | PLOT_CROP | 1 to many | A crop can be on zero or more plots; each row is for exactly one crop |
| FARMER_CROP | LOSS_RECORD | 1 to many | A crop record has zero or more loss records (up to 10); a loss record belongs to exactly one crop record |
| LOSS_STAGE | LOSS_RECORD | 1 to many | A loss stage can have zero or more loss records; a loss record has exactly one stage |

**Many-to-many:** PLOT and CROP are linked through PLOT_CROP.

### 7. Logical ERD

<img width="4246" height="1438" alt="erd png" src="https://github.com/user-attachments/assets/65f13516-fe7b-495c-8e8e-3f68d8e197dc" />


### 8. Field mapping summary

All 95 raw columns of the Production file were checked: **29 are mapped to the target tables and 66 are dropped** with a reason (see `docs/design/field_mapping.md`). The mapped columns are:

| # | Raw column | Meaning | Target (table.column) | Conversion or cleaning |
|---|---|---|---|---|
| 1 | `Segment_ID` | IDQUEST | SEGMENT.segment_id | Number to NUMBER. Also the key of the survey segment. |
| 2 | `s1q1` | 1.1 Province | PROVINCE.province_name | Short labels (East, South, West, North, Kigali). Decide whether to keep or map to official names. |
| 3 | `s1q2` | 1.2 District name & code | DISTRICT.district_name | Text; trim spaces. 30 districts, each in one province. |
| 4 | `s1q3` | 1.3 Stratum | STRATUM.label | Trim the trailing space ("Agricultural land on hillside ", 32,374 rows). |
| 5 | `s1q4` | Q1.4.Segment/LSF Number | FARMER.segment_farmer_no | Number to NUMBER. Part of the farmer key. |
| 6 | `s1q6` | 1.6 Farmer ID/LSF ID | FARMER.farmer_no | Number to NUMBER. Part of the farmer key (survey number 1 to 77, not a national ID). |
| 7 | `s1q7` | 1.7 Farmer/LSF type | FARMER_TYPE.label | Fix "Coperative", double space and trailing comma (794 rows). |
| 8 | `s1q8` | 1.8 Gender | FARMER.gender | Text. 794 blanks stay NULL; 18 farmers have conflicting values to resolve. |
| 9 | `s1q9` | 1.9 Age | FARMER.age | Decimal to whole NUMBER. 794 blanks; check 8 values under 15 and 139 over 90; 68 farmers have conflicting values. |
| 11 | `s2q1` | 2.1 Plot No | PLOT.plot_no | Number to NUMBER. |
| 12 | `s2q2` | 2.2 Plot area(sqm) | PLOT.area_sqm | NUMBER. 333 plots have conflicting areas; check the 11,813,231 m2 outlier. |
| 14 | `s2q4` | Q.2.4 Crop name | CROP.crop_name | Trim 88 rows with spaces; fix spellings (Brocolli, Artemesia, Sun flower, Water melon, Jack Fruits, Levendine); for "Other (specify)" labels use `s2q4_o`. |
| 15 | `s2q4_o` | Q.2.4 Crop name(specify) | CROP.crop_name | Free text that replaces the "Other (specify)" label (95 rows, 94 filled). |
| 16 | `CropCategory` | Q.2.4 Crop name | CROP_CATEGORY.category_name | Text; 21 values. |
| 39 | `s2q21` | Q.2.21 Total quantity of harvest for this season (in Kg) | PLOT_CROP.harvest_kg | Decimal to NUMBER. 4,981 blanks stay NULL. |
| 40 | `s2q22` | Q.2.22 Total quantity of harvest for this crop during the current season (Kg) | FARMER_CROP.total_harvest_kg | Decimal to NUMBER. Repeats across a farmer's plot rows, so load it once per farmer and crop. |
| 60 | `s2q37` | Q.2.37 What is the storage facility used during this agricultural season? | STORAGE_FACILITY.label (via FARMER_CROP.storage_facility_id) | 37,732 blanks stay NULL. 3 rows hold the numeric codes 12, 13 and 14 instead of a label: check them. |
| 62 | `s2q39` | Q.2.39 Qty of this crop what is the quantity that has been lost? | FARMER_CROP.reported_total_lost_kg | Decimal to NUMBER. Does not equal the sum of the stage losses in 8,069 rows; stored as reported. |
| 64 | `s2q41` | Q.2.41 Qty of crop stollen at farm level? (kg) | LOSS_RECORD.lost_kg + LOSS_STAGE (s2q41) | Decimal to NUMBER. Unpivoted: this column becomes one row per farmer and crop in LOSS_RECORD (lost_kg); loss_code and description go to LOSS_STAGE. Load once per farmer and crop (values repeat across plots). |
| 65 | `s2q42` | Q.2.42 Qty of crop damaged by insects or pests at farm level? (kg) | LOSS_RECORD.lost_kg + LOSS_STAGE (s2q42) | Decimal to NUMBER. Unpivoted: this column becomes one row per farmer and crop in LOSS_RECORD (lost_kg); loss_code and description go to LOSS_STAGE. Load once per farmer and crop (values repeat across plots). |
| 66 | `s2q43` | Q.2.43 Qty of crop lost due to birds or other animals? (kg) | LOSS_RECORD.lost_kg + LOSS_STAGE (s2q43) | Decimal to NUMBER. Unpivoted: this column becomes one row per farmer and crop in LOSS_RECORD (lost_kg); loss_code and description go to LOSS_STAGE. Load once per farmer and crop (values repeat across plots). |
| 67 | `s2q44` | Q.2.44 Qty of crops stalks fallen to the ground? (kg) | LOSS_RECORD.lost_kg + LOSS_STAGE (s2q44) | Decimal to NUMBER. Unpivoted: this column becomes one row per farmer and crop in LOSS_RECORD (lost_kg); loss_code and description go to LOSS_STAGE. Load once per farmer and crop (values repeat across plots). |
| 68 | `s2q45` | Q.2.45 Qty of crop lost during harvesting procedures? (kg) | LOSS_RECORD.lost_kg + LOSS_STAGE (s2q45) | Decimal to NUMBER. Unpivoted: this column becomes one row per farmer and crop in LOSS_RECORD (lost_kg); loss_code and description go to LOSS_STAGE. Load once per farmer and crop (values repeat across plots). |
| 69 | `s2q46` | Q.2.46 Qty of crop production lost in the transport of produce?(kg) | LOSS_RECORD.lost_kg + LOSS_STAGE (s2q46) | Decimal to NUMBER. Unpivoted: this column becomes one row per farmer and crop in LOSS_RECORD (lost_kg); loss_code and description go to LOSS_STAGE. Load once per farmer and crop (values repeat across plots). |
| 70 | `s2q47` | Q.2.47 Qty of crop production lost during storage procedures? | LOSS_RECORD.lost_kg + LOSS_STAGE (s2q47) | Decimal to NUMBER. Unpivoted: this column becomes one row per farmer and crop in LOSS_RECORD (lost_kg); loss_code and description go to LOSS_STAGE. Load once per farmer and crop (values repeat across plots). 142 negative values to check. |
| 71 | `s2q48` | Q.2.48 Qty lost during harvest processing? (kg) | LOSS_RECORD.lost_kg + LOSS_STAGE (s2q48) | Decimal to NUMBER. Unpivoted: this column becomes one row per farmer and crop in LOSS_RECORD (lost_kg); loss_code and description go to LOSS_STAGE. Load once per farmer and crop (values repeat across plots). |
| 72 | `s2q49` | Q.2.49 Qty of harvest lost during packaging? (kg) | LOSS_RECORD.lost_kg + LOSS_STAGE (s2q49) | Decimal to NUMBER. Unpivoted: this column becomes one row per farmer and crop in LOSS_RECORD (lost_kg); loss_code and description go to LOSS_STAGE. Load once per farmer and crop (values repeat across plots). |
| 73 | `s2q50` | Q.2.50 Qty of harvest lost at sales? (kg) | LOSS_RECORD.lost_kg + LOSS_STAGE (s2q50) | Decimal to NUMBER. Unpivoted: this column becomes one row per farmer and crop in LOSS_RECORD (lost_kg); loss_code and description go to LOSS_STAGE. Load once per farmer and crop (values repeat across plots). |
| 94 | `s5q12` | Q.5.12.Date of interview | PLOT.interview_date | Text dd/mm/yyyy to DATE. 2 values are not valid dates. The date is constant per plot. |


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
| **Group** | Group I|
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
| Procedures | PR_ | PR_ADD_LOSS_RECORD |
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
<img width="347" height="194" alt="Explicity cursor" src="https://github.com/user-attachments/assets/fd310c3a-3c22-46e5-9aaf-e4c9aa944f88" />
<img width="246" height="101" alt="BULK COLLECT execution" src="https://github.com/user-attachments/assets/31d6a2a7-d621-4196-b12b-ed5be8858f15" />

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
<img width="139" height="111" alt="Transaction control 2" src="https://github.com/user-attachments/assets/e6e38c40-5ded-465a-88fd-d05b4d092b7b" />
<img width="139" height="111" alt="Transaction control 2" src="https://github.com/user-attachments/assets/b18ee857-1fe1-46b3-a238-463e43c9a3ae" />
<img width="344" height="313" alt="UPDATE AND DELECT" src="https://github.com/user-attachments/assets/87b531a3-85e3-4cbc-b9b0-47ffefbf56eb" />
<img width="256" height="307" alt="Package specification and body" src="https://github.com/user-attachments/assets/7d238dea-6d57-4de7-baa0-c76f1054441a" />
<img width="341" height="301" alt="func_proc parameters" src="https://github.com/user-attachments/assets/37384432-04ef-4fe8-905c-1ce59a5fb5d2" />
<img width="310" height="118" alt="func and valid " src="https://github.com/user-attachments/assets/1968e30a-a8d3-4cb2-8d9e-0e6e4039373a" />
<img width="197" height="114" alt="database integrity" src="https://github.com/user-attachments/assets/a3d357e9-9cd7-4c5a-ac62-c5f77cc55c03" />


Phase VI

## 1. Introduction

Phase 6 focuses on advanced PL/SQL programming, database auditing, transaction monitoring, and security in the HarvestGuard database system.

The main objective is to restrict database modification operations according to working days and public holidays, record all modification attempts, analyze SQL transaction performance, and implement database access control.

The restrictions apply to important HarvestGuard tables involved in managing farmers, crops, storage facilities, and post-harvest losses.

## 2. Database Tables

### 2.1 HOLIDAYS Table

The `HOLIDAYS` table stores public holiday information used by the date restriction function.

| Column Name | Data Type | Description |
|---|---|---|
| HOLIDAY_ID | NUMBER | Unique holiday identifier |
| HOLIDAY_NAME | VARCHAR2(100) | Name of the public holiday |
| HOLIDAY_DATE | DATE | Date of the public holiday |

Example registered holiday:

| HOLIDAY_ID | HOLIDAY_NAME | HOLIDAY_DATE |
|---|---|---|
| 1 | New Year's Day | 01-JAN-2027 |

### 2.2 HG_AUDIT_LOG Table

The `HG_AUDIT_LOG` table stores information about database modification attempts.

| Column Name | Description |
|---|---|
| AUDIT_ID | Unique audit record identifier |
| USERNAME | User who performed the operation |
| ACTION_DATE | Date and time of the operation |
| TABLE_NAME | Name of the affected table |
| OPERATION | INSERT, UPDATE, or DELETE |
| RESULT | ALLOWED or DENIED |

## 3. Date Restriction Function

The function `FN_CHECK_HG_RESTRICTION` checks whether a specified date is a weekday, weekend, or registered public holiday.

It returns one of the following classifications:

- `WEEKDAY`
- `WEEKEND`
- `UPCOMING_HOLIDAY`

The function is called by database triggers to determine whether an operation should be allowed or rejected.

### 3.1 Function Testing

| Test Date | Description | Expected Result | Actual Result |
|---|---|---|---|
| 15-DEC-2026 | Tuesday | WEEKDAY | WEEKDAY |
| 01-JAN-2027 | New Year's Day | UPCOMING_HOLIDAY | UPCOMING_HOLIDAY |
| 02-JAN-2027 | Saturday | WEEKEND | WEEKEND |

The results confirmed that the function correctly identifies the tested weekdays, weekends, and registered public holidays.

## 4. Triggers Implementation

Three production triggers were implemented to enforce the date restrictions on important HarvestGuard tables.

### 4.1 Implemented Triggers

| Trigger Name | Table Name | Trigger Type | Purpose |
|---|---|---|---|
| TRG_HG_FARMER_CROP_CHECK | FARMER_CROP | Simple Trigger | Controls INSERT, UPDATE, and DELETE operations |
| TRG_HG_STORAGE_FACILITY_CHECK | STORAGE_FACILITY | Simple Trigger | Controls INSERT, UPDATE, and DELETE operations |
| TRG_HG_LOSS_RECORD_AUDIT | LOSS_RECORD | Compound Trigger | Controls modifications and records audit results |

The triggers call `FN_CHECK_HG_RESTRICTION` before allowing or rejecting modification operations.

Operations on weekdays and registered public holidays are rejected, while weekend operations are permitted.

### 4.2 Compound Trigger

The compound trigger `TRG_HG_LOSS_RECORD_AUDIT` was implemented on the `LOSS_RECORD` table.

It handles INSERT, UPDATE, and DELETE operations and records whether each operation is allowed or denied.

A compound trigger combines related trigger processing in one trigger structure.

## 5. Auditing Implementation

### 5.1 Audit Procedure

The procedure `PR_LOG_HG_ATTEMPT` records every database modification attempt in the `HG_AUDIT_LOG` table.

It uses an autonomous transaction:

PRAGMA AUTONOMOUS_TRANSACTION;


This allows the audit record to be committed independently of the main transaction.

Therefore, even when an operation is rejected and the original transaction fails, the audit record can still be saved.

### 5.2 Audit Testing Results

| Audit ID | Table Name | Operation | Result |
|---|---|---|---|
| 23 | LOSS_RECORD | UPDATE | DENIED |
| 24 | LOSS_RECORD | DELETE | DENIED |
| 25 | HG_RESTRICTION_TEST | INSERT | ALLOWED |
| 26 | HG_RESTRICTION_TEST | INSERT | DENIED |

The audit results demonstrate that both successful and rejected operations were recorded.

## 6. Testing and Validation

### 6.1 Production Trigger Tests

The production triggers were tested on a weekday to confirm that restricted operations were rejected.

| Table Name | Operation | Test Condition | Result |
|---|---|---|---|
| LOSS_RECORD | INSERT | Weekday | DENIED |
| LOSS_RECORD | UPDATE | Weekday | DENIED |
| LOSS_RECORD | DELETE | Weekday | DENIED |
| FARMER_CROP | UPDATE | Weekday | DENIED |
| STORAGE_FACILITY | UPDATE | Weekday | DENIED |

The rejected operations returned the custom error `ORA-20020`, confirming that the restrictions were enforced.

### 6.2 Weekend and Public Holiday Tests

An isolated test table and temporary test trigger were used to test weekend and public holiday behavior without changing the production triggers or the computer's system date.

| Test Date | Condition | Expected Result | Actual Result |
|---|---|---|---|
| 02-JAN-2027 | Weekend | ALLOWED | ALLOWED |
| 01-JAN-2027 | Public Holiday | DENIED | DENIED |

The weekend operation was successful, while the public holiday operation was rejected.

The temporary testing objects were removed after testing. The audit records were retained as evidence.

## 7. SQL Trace and TKPROF Performance Analysis

SQL Trace was enabled to collect performance information for two database transactions. The generated trace files were processed using Oracle TKPROF.

### 7.1 Transaction 1

The first transaction retrieves the number of loss records and total lost quantity for each loss stage.


SELECT LOSS_STAGE_ID,
       COUNT(*) AS TOTAL_RECORDS,
       SUM(LOST_KG) AS TOTAL_LOST_KG
FROM LOSS_RECORD
GROUP BY LOSS_STAGE_ID
ORDER BY LOSS_STAGE_ID;


### 7.2 Transaction 2

The second transaction joins `LOSS_RECORD` and `LOSS_STAGE` to retrieve loss statistics using stage descriptions.


SELECT LS.DESCRIPTION,
       COUNT(*) AS TOTAL_RECORDS,
       SUM(LR.LOST_KG) AS TOTAL_LOST_KG,
       AVG(LR.LOST_KG) AS AVERAGE_LOSS_KG
FROM LOSS_RECORD LR
JOIN LOSS_STAGE LS
    ON LR.LOSS_STAGE_ID = LS.LOSS_STAGE_ID
GROUP BY LS.DESCRIPTION
ORDER BY LS.DESCRIPTION;

### 7.3 TKPROF Results Comparison

| Performance Metric | Transaction 1 | Transaction 2 |
|---|---:|---:|
| Parse Count | 1 | 1 |
| Execute Count | 1 | 1 |
| Fetch Count | 1 | 1 |
| CPU Time | 0.00 | 0.01 |
| Elapsed Time | 0.00 | 0.00 |
| Physical Reads (Disk) | 0 | 0 |
| Consistent Gets | 15 | 21 |
| Rows Returned | 5 | 5 |

### 7.4 Performance Analysis

Transaction 1 required 15 consistent gets, while Transaction 2 required 21 consistent gets.

Transaction 2 also used slightly more CPU time because it performed a join between two tables.

Both transactions returned five rows, and their elapsed times were displayed as 0.00 seconds.

Based on these results, Transaction 1 required fewer consistent reads. However, these measurements represent individual executions and should not be considered a general performance benchmark.

## 8. Security and Access Control

A database role named `HG_EMPLOYEE_ROLE` was created to control employee access to HarvestGuard information.

The role was granted SELECT privileges on approved reporting views instead of direct access to the underlying tables.

### 8.1 Employee Role Privileges

| Role Name | Privilege | Database Object |
|---|---|---|
| HG_EMPLOYEE_ROLE | SELECT | VW_CROP_READ_ONLY |
| HG_EMPLOYEE_ROLE | SELECT | VW_FARMER_PLOT_REPORT |
| HG_EMPLOYEE_ROLE | SELECT | VW_FARMER_PLOT_SUMMARY |

This approach supports controlled, read-only access to selected HarvestGuard information.

### 8.2 Additional Security Evidence

The following evidence must be included before final submission:

- Employee account role assignment.
- Unauthorized user access rejection.
- SQL injection test results.

## 9. Conclusion

Phase 6 introduced advanced programming, auditing, transaction monitoring, and access control into the HarvestGuard database system.

The implementation included the `HOLIDAYS` and `HG_AUDIT_LOG` tables, the date restriction function, simple triggers, a compound trigger, and an autonomous audit procedure.

Testing confirmed that restricted weekday and public holiday operations were rejected, weekend operations were allowed, and both allowed and denied attempts could be recorded.

SQL Trace and TKPROF were also used to compare the performance of two database transactions.

Overall, Phase 6 improved the reliability, monitoring, and security of the HarvestGuard database system.
<img width="268" height="194" alt="Validation of proc_func" src="https://github.com/user-attachments/assets/0b8bc9ce-db91-4db5-9f0c-6864dc9c03a9" />
<img width="344" height="313" alt="UPDATE AND DELECT" src="https://github.com/user-attachments/assets/261bff22-f0d6-432e-b336-32b9bbc0366b" />
<img width="121" height="63" alt="Transaction control 1" src="https://github.com/user-attachments/assets/bb349a9e-433a-4c8c-81eb-e17d7c99259f" />
<img width="139" height="111" alt="Transaction control 2" src="https://github.com/user-attachments/assets/763c9f2f-81ef-427b-83db-65202d6250ff" />
<img width="227" height="191" alt="update and delect in verifying" src="https://github.com/user-attachments/assets/05ab5120-5aaa-4b60-855c-103395682211" />
<img width="329" height="121" alt="injection proction" src="https://github.com/user-attachments/assets/d3bde3a7-0edd-4821-94f6-9dd22ca85af7" />
<img width="165" height="118" alt="Authorized database access" src="https://github.com/user-attachments/assets/b07a5e2d-7d85-47ec-8ffd-c96427fc06df" />
<img width="536" height="344" alt="audit log" src="https://github.com/user-attachments/assets/98c0e70c-ae0e-41b5-8f77-c7a43e64de9a" />




# PHASE VII: DOCUMENTATION, INNOVATION AND FINAL PRESENTATION

## 1. Introduction

Phase VII is the final stage of the HarvestGuard project. It focuses on completing project documentation, implementing and documenting the innovation, presenting the data pipeline, demonstrating database security, evaluating database performance, and preparing the final project presentation.

HarvestGuard is a Post-Harvest Loss Monitoring and Analytics System developed using Oracle Database 21c, PL/SQL, and Microsoft Power BI.

The system monitors agricultural losses across five stages of the agricultural value chain:

1. Transportation
2. Storage
3. Processing
4. Packaging
5. Sales

The objective of this phase is to bring together the database implementation, business logic, security mechanisms, analytics, and documentation into a complete system ready for final demonstration and defense.

---

## 2. GitHub Repository Documentation

The HarvestGuard project is maintained and documented in GitHub.

**GitHub Repository:** https://github.com/umwalideborah7/UMWALI_20252SEN361_HarvestGuard**

The repository contains the documentation and implementation materials developed throughout the project phases, including:

- Project introduction and objectives.
- Research and proposal documentation.
- Business process documentation.
- Database design and normalization.
- Entity Relationship Diagram (ERD).
- Data dictionary.
- Database creation and setup scripts.
- PL/SQL functions, procedures, packages, and triggers.
- Testing and verification scripts.
- SQL performance analysis reports.
- Data pipeline documentation.
- Power BI innovation documentation.
- Final presentation materials.

The repository provides a centralized location for accessing, reviewing, and understanding the HarvestGuard project implementation.

---

## 3. Innovation: Power BI Analytics Dashboard

### 3.1 Description of the Innovation

The innovation developed for HarvestGuard is an interactive agricultural loss analytics dashboard created using Microsoft Power BI and connected to Oracle Database 21c.

The dashboard transforms agricultural loss information stored in Oracle into visual reports that are easier to understand and analyze.

Oracle Database is responsible for storing, organizing, and validating agricultural information, while Power BI provides visual reporting and analytical capabilities.

### 3.2 Oracle Database Integration

The Power BI dashboard obtains information from analytical views created in Oracle Database.

The main analytical views used include:

- `VW_HG_ANALYTICS_DETAIL`
- `VW_HG_LOSS_SUMMARY`

These views provide structured information about:

- Districts.
- Crops.
- Loss stages.
- Harvest quantities.
- Reported loss quantities.
- Individual loss records.

The Power BI connection uses **Import mode**. This means that information is imported from Oracle into Power BI, and the dashboard must be refreshed to obtain subsequent database changes.

### 3.3 Dashboard Features

The dashboard provides the following analytical features:

| Dashboard Component | Description |
|---|---|
| KPI Cards | Summarize important agricultural information. |
| Loss by Value-Chain Stage | Compare losses across transportation, storage, processing, packaging, and sales. |
| Loss by District | Compare recorded agricultural losses across districts. |
| Loss by Crop | Identify crops associated with higher reported loss quantities. |
| Interactive Filters | Filter information by district, crop, and loss stage. |
| Detailed Loss Records | Display individual loss records for further examination. |

### 3.4 Importance of the Innovation

The Power BI dashboard improves the presentation and interpretation of agricultural loss information.

Instead of depending entirely on SQL query results, users can explore visual comparisons and detailed records through an interactive dashboard.

It supports farmers, cooperatives, agricultural officers, and decision-makers by helping them identify recorded loss patterns and areas that may require attention.

The dashboard is a decision-support tool. It does not physically prevent crops from spoiling or independently reduce agricultural losses.

---

## 4. Data Pipeline Documentation

The data pipeline explains how agricultural information moves from the original dataset through data preparation and database implementation to the final analytical dashboard.

The project uses the Rwanda SAS 2024 agricultural survey dataset as its data source.

### 4.1 Data Pipeline Stages

| Stage | Description |
|---|---|
| Data Source | Agricultural information obtained from the Rwanda SAS 2024 dataset. |
| Data Quality Assessment | Examining source data for missing, inconsistent, or incorrectly formatted values. |
| Data Preparation | Cleaning and preparing information before database loading. |
| Database Design | Developing the relational database structure using normalization, an ERD, and a data dictionary. |
| Database Implementation | Creating the required database objects in Oracle Database 21c. |
| Data Loading | Loading prepared agricultural information into the HarvestGuard schema. |
| Business Logic | Implementing validation rules and database operations using PL/SQL. |
| Security and Auditing | Applying triggers, user privileges, restrictions, and audit logging. |
| Analytics | Creating Oracle views for analytical reporting. |
| Innovation | Connecting Oracle analytical views to Microsoft Power BI. |
| Final Output | Presenting agricultural loss information through interactive visual reports. |

### 4.2 Overall Data Flow

The HarvestGuard data pipeline can be summarized as follows:

**Rwanda SAS 2024 Dataset → Data Quality Assessment → Data Preparation → Oracle Database 21c → PL/SQL Business Logic → Security and Auditing → Oracle Analytical Views → Power BI Dashboard**

The pipeline demonstrates how source agricultural information is transformed into structured database records and analytical reports.

The data pipeline diagram is provided in the project documentation.

---

## 5. Database Security Demonstration

Database security was implemented to control database operations, protect information, and maintain records of attempted activities.

### 5.1 Operation Restrictions

A restriction mechanism was implemented using the function `FN_CHECK_HG_RESTRICTION` and the database trigger `TRG_HG_LOSS_RECORD_AUDIT`.

The function checks the date and identifies whether it falls on a weekday, weekend, or an upcoming public holiday.

The trigger applies restrictions to INSERT, UPDATE, and DELETE operations on protected loss records.

When a restricted operation is attempted, the database prevents the operation and returns an error message.

### 5.2 Audit Logging

The `HG_AUDIT_LOG` table records database operation attempts.

The audit table stores the following information:

- Username.
- Action date and time.
- Table name.
- Operation performed.
- Operation result.

The operation results include `ALLOWED` and `DENIED`, making it possible to examine both permitted and rejected database activities.

The procedure `PR_LOG_HG_ATTEMPT` supports the recording of these attempts.

### 5.3 User Privileges

A separate employee test account named `HG_EMPLOYEE_TEST` was used to demonstrate database access control.

The employee account was granted access to selected reporting views instead of unrestricted direct access to protected tables.

This demonstrates how database privileges can restrict users to the information and operations they are authorized to access.

### 5.4 Security Test Results

| Test Scenario | Observed Result |
|---|---|
| Restricted INSERT operation | Rejected and recorded as DENIED in the audit log. |
| Restricted UPDATE operation | Rejected and recorded as DENIED in the audit log. |
| Restricted DELETE operation | Rejected and recorded as DENIED in the audit log. |
| Employee attempts direct access to a protected table | Access denied when the required privilege is not granted. |
| Employee accesses an authorized reporting view | Access permitted when the required privilege is granted. |
| Audit log examination | Shows usernames, dates, tables, operations, and results. |

These tests demonstrate how HarvestGuard controls database operations and records attempted activities.

---

## 6. Testing and Performance Analysis

Testing and verification were conducted to examine the behavior of database objects, business rules, security mechanisms, and analytical components.

### 6.1 Functional Testing

The project included testing of:

- PL/SQL functions and procedures.
- Package specifications and package bodies.
- Loss-record validation.
- Rejection of invalid loss quantities.
- Database triggers.
- Weekday and public holiday restrictions.
- Audit logging of allowed and denied operations.
- Employee user privileges.
- Access to authorized reporting views.
- Oracle analytical views used by Power BI.

These tests helped identify implementation errors and verify the behavior of the main system components.

### 6.2 SQL Performance Analysis Using SQL Trace and TKPROF

SQL Trace and TKPROF were used to examine and compare the performance of two database transactions in HarvestGuard.

The two transactions were analyzed using Oracle SQL Trace, and their trace information was processed using TKPROF to produce performance reports.

The transactions examined were:

**Transaction 1:** Grouping loss records according to their loss stages.

**Transaction 2:** Joining loss records with the loss-stage table.

The generated TKPROF reports were:

- `HG_TXN1_CLEAN.prf`
- `HG_TXN2_CLEAN.prf`

### 6.3 Performance Comparison Results

The following table presents the results obtained from the two TKPROF reports.

| Performance Metric | Transaction 1 | Transaction 2 |
|---|---:|---:|
| Consistent Gets | 15 | 21 |
| CPU Time (seconds) | 0.00 | 0.01 |
| Elapsed Time (seconds) | 0.00 | 0.00 |
| Rows Returned | 5 | 5 |

The results show that Transaction 1 used fewer consistent gets than Transaction 2 in the tested execution.

Both transactions returned five rows, and the reported CPU and elapsed times were very small.

This analysis provided practical experience in examining SQL execution performance and understanding how different database operations use database resources.

**Note:** The comparison represents the two tested transactions and should not be interpreted as proof that one query or the entire HarvestGuard system is always faster.

---

## 7. Challenges Encountered

Several technical challenges were encountered during the development and completion of HarvestGuard.

### 7.1 Data Quality Challenges

Some source data contained missing values, inconsistent formats, and values requiring examination before database loading.

**Approach:** Data quality checks and preparation were performed before loading the information into Oracle.

### 7.2 Database Design and Data Loading

Organizing agricultural survey information into related relational tables required careful mapping of source fields to database entities and relationships.

**Approach:** A relational database structure was developed and supported by normalization, an ERD, and a data dictionary.

### 7.3 PL/SQL Implementation

Implementing procedures, functions, packages, and triggers involved resolving compilation errors, validation problems, and database operation issues.

**Approach:** Database objects were tested and corrected individually before verifying their combined functionality.

### 7.4 Security and Auditing

Implementing operation restrictions while ensuring that rejected attempts were recorded required careful coordination between the restriction function, trigger, and audit logging procedure.

**Approach:** The restriction and auditing mechanisms were implemented and tested together.

### 7.5 Oracle and Power BI Integration

Connecting Oracle Database to Power BI required configuring the database connection and selecting an appropriate data access mode.

**Approach:** Analytical views were created in Oracle and used as the source for the Power BI dashboard. Import mode was used, meaning that dashboard data requires refreshing when database information changes.

### 7.6 Performance Analysis

Understanding SQL Trace output and generating readable performance reports using TKPROF required additional configuration and examination of Oracle trace files.

**Approach:** SQL Trace was enabled for the tested transactions, and TKPROF was used to generate reports for comparison.

---

## 8. Future Improvements

Although HarvestGuard provides a foundation for monitoring and analyzing post-harvest losses, several improvements could be introduced in future versions.

1. **Automated Data Collection:** Integrate mobile data collection tools to simplify agricultural loss reporting.
2. **Advanced Analytics:** Introduce predictive analytics to identify possible loss patterns and areas of concern.
3. **Improved Dashboard Updates:** Improve the integration to allow more frequent updates of analytical information.
4. **Geographical Analysis:** Introduce more detailed geographical visualizations and district-level mapping.
5. **Notifications and Alerts:** Introduce notifications when reported losses exceed defined thresholds.
6. **Dedicated User Interface:** Develop an application interface for farmers, cooperatives, and agricultural officers.
7. **Data Quality Monitoring:** Introduce additional automated checks to improve the consistency and reliability of agricultural information.

These improvements could extend the functionality and accessibility of HarvestGuard.

---

## 9. Final Presentation and System Demonstration

The final presentation summarizes the problem, proposed solution, database design, business process, PL/SQL implementation, security mechanisms, innovation, results, challenges, and future improvements.

The planned live demonstration includes:

1. Opening the GitHub repository and explaining the project documentation.
2. Connecting to the HarvestGuard Oracle database.
3. Demonstrating selected PL/SQL functions and procedures.
4. Demonstrating a restricted database operation.
5. Examining the audit log to show how attempted operations are recorded.
6. Demonstrating employee database privileges.
7. Opening the Power BI dashboard and explaining its visualizations.
8. Explaining the data pipeline and future improvements.

The presentation and demonstration bring together the main components of the HarvestGuard system.

---

## 10. Conclusion

Phase VII completes the documentation, innovation, security demonstration, performance analysis, and final presentation preparation for HarvestGuard.

The project combines Oracle Database 21c and PL/SQL to organize agricultural information, validate loss records, implement business rules, and monitor database activities.

Microsoft Power BI extends the system by transforming stored agricultural loss information into interactive visual reports.

SQL Trace and TKPROF also provided an opportunity to examine and compare the resource usage of two database transactions.

By monitoring losses across transportation, storage, processing, packaging, and sales, HarvestGuard provides structured information that can help farmers, cooperatives, agricultural officers, and other stakeholders identify areas requiring attention.

The project demonstrates how relational database technologies, procedural SQL, database security, and data analytics can be integrated to support agricultural monitoring, reporting, and evidence-based decision-making.



