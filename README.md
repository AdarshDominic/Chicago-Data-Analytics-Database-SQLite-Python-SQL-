# Chicago-Data-Analytics-Database-SQLite-Python-SQL-
Built a SQLite analytics database using Python (Pandas) to ingest Chicago public datasets and ran SQL analysis across census, crime, and schools data. Created reporting views and procedure logic to update school leadership rating categories and support insight-driven querying.


Built a local analytical database (SQLite) by ingesting multiple Chicago public datasets (Census, Crime, Public Schools, Socioeconomic).

Used Python + Pandas to load raw CSVs and create database tables using to_sql().

Designed and executed SQL queries to answer real analytical questions (income-based filtering, crime pattern search, community area ranking, school safety scoring).

Performed joins across datasets (Schools ↔ Census/Socioeconomic) to connect community hardship levels with school attendance metrics.

Created a SQL View (SCHOOL_RATING_VIEW) to expose standardized school rating indicators (safety, environment, instruction, leadership, teachers) for reporting.

Implemented stored procedure logic to update leadership score → convert score into leadership category/label (Very strong → Very weak) and write back to the schools table.

Managed database lifecycle: inspected schemas, validated tables, and dropped/recreated tables when needed.


kills & Tools Used (Add these in LinkedIn Skills)

Programming & Data

Python

Pandas

SQL

Databases

SQLite

Database table design

Views (CREATE VIEW)

Stored procedures (procedural SQL concepts)

Analytics

Data cleaning & ingestion

Exploratory analysis with SQL

Joins, filtering, grouping, aggregation

Pattern matching (LIKE, DISTINCT)

KPI calculations (AVG safety score, attendance)
