Steps:

**Pre-requisite**

1. mysql -u root -p

2. CREATE USER 'vtc3plcom'@'localhost' IDENTIFIED BY 'password';

3. GRANT ALL PRIVILEGES ON *.* TO 'vtc3plcom'@'localhost';

4. FLUSH PRIVILEGES;

5. CREATE DATABASE vtc3plcom_vtcdb;

6. exit

==========

**Restoring the DB**

1. gunzip vtc3plcom_vtcdb.sql.gz

2. mysql -u root -p vtc3plcom_vtcdb < vtc3plcom_vtcdb.sql

