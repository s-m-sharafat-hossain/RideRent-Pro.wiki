# Coding Standards: (PHP)

# MySQL Guidelines
 *  SQL keywords in UPPERCASE (SELECT, FROM, WHERE, JOIN). 
*   Plural snake_case for tables (rented_rides); singular for columns (registration_number). 
*   Primary key = id, Foreign key = singular_table_name_id (user_id). 

`-- Table Schema (DDL) 
   CREATE TABLE rented_rides ( 
   id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
   user_id BIGINT UNSIGNED NOT NULL,
   registration_number VARCHAR(20) NOT NULL, 
   total_amount DECIMAL(10,2) NOT NULL,  
   is_active TINYINT(1) DEFAULT 1,  
   created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ) ENGINE=InnoDB; 
 -- Query Example (DML)
 SELECT user_id, SUM(total_amount) AS total_spent 
 FROM rented_rides 
 WHERE is_active = 1 
 GROUP BY user_id;`
