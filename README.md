# Hospital Management System (DBMS Project)

This package is based on the Hospital Management System case study in the supplied DBMS Project PDF.

## Requirements
- MySQL 8.0.16+ (recommended: MySQL 8.0 or 8.4)
- MySQL Workbench or MySQL command-line client

## Project contents
- `sql/01_schema.sql` — database and all relational tables, keys and constraints
- `sql/02_sample_data.sql` — sample departments, doctors, patients and related records
- `sql/03_queries.sql` — SELECT queries, joins, subqueries, grouping and reports
- `sql/04_views.sql` — reusable views
- `sql/05_procedures_functions.sql` — stored procedure and function
- `sql/06_triggers.sql` — payment and room-allocation triggers
- `sql/07_cursor.sql` — cursor example for pending invoices
- `sql/08_transactions.sql` — COMMIT and ROLLBACK examples
- `sql/09_indexes.sql` — indexes for common searches

## Run in MySQL Workbench
Run the files in numerical order (01 to 09). Open each file and click the lightning icon.
Alternatively, from a terminal:

```bash
mysql -u root -p < sql/01_schema.sql
mysql -u root -p hospital_management_db < sql/02_sample_data.sql
mysql -u root -p hospital_management_db < sql/03_queries.sql
mysql -u root -p hospital_management_db < sql/04_views.sql
mysql -u root -p hospital_management_db < sql/05_procedures_functions.sql
mysql -u root -p hospital_management_db < sql/06_triggers.sql
mysql -u root -p hospital_management_db < sql/07_cursor.sql
mysql -u root -p hospital_management_db < sql/08_transactions.sql
mysql -u root -p hospital_management_db < sql/09_indexes.sql
```

If MySQL Workbench is used, execute the scripts in order in the same connection. Stored routines use `DELIMITER`, which is supported by the MySQL command-line client and Workbench.

## Notes
- The schema follows the entities and relationships in the PDF: Department, Patient, Doctor, Appointment, Admission, Room, Room_Allocation, Prescription, Medicine, Prescription_Medicine, Laboratory_Test, Test_Record, Invoice and Payment.
- `Room_Allocation` and `Prescription_Medicine` are associative tables.
- The scripts are a complete implementation starter based on the case study, with illustrative sample data. They are not a copy of a live hospital database.
- Run `01_schema.sql` first. It drops and recreates the project database, so do not run it on a database containing data you need.
- Review and understand the SQL before submitting it. Only claim DBMS concepts that you have executed and can explain in your viva.
