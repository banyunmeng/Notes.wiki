#insert
INSERT INTO table_name VALUES (value1,value2,value3,...);

INSERT INTO table_name (column1,column2,column3,...) VALUES (value1,value2,value3,...);

#update
UPDATE table_name SET column1=value, column2=value2,... WHERE some_column=some_value 

#delete
DELETE FROM table_name WHERE some_column = some_value

SET SQL_SAFE_UPDATES = 0;
DELETE FROM instructor WHERE salary BETWEEN 13000 AND 15000;
SET SQL_SAFE_UPDATES = 1;